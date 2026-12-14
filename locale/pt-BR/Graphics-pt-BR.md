# Gráficos

> 🌐 Esta página em: [English](Graphics) · **Português** · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

O desktop está sendo construído de baixo para cima, e cada camada é provada pelo que chega à tela.
Hoje o eQuanticOS tem o seu próprio compositor Wayland: ele mostra a janela de um cliente, acompanha o
ponteiro e repassa cliques e teclas para a janela que está embaixo dele, desenha com OpenGL ES pelo
Mesa (llvmpipe onde nenhum driver de GPU reivindica o vídeo), e desenha texto na fonte da interface. O shell vem a seguir ([Roadmap](Roadmap-pt-BR)).

## A pilha

| Camada | Componente | Papel |
|---|---|---|
| Vídeo | o KMS do kernel, `virtio-gpu` no QEMU | modos, conectores, os buffers na tela |
| Desenho | Mesa: GBM, EGL, OpenGL ES, e llvmpipe sobre o LLVM | buffers que o vídeo exibe, e o desenho neles; llvmpipe onde nenhum driver de GPU reivindica o vídeo |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, mouses, touchpads e tablets |
| Mapas de teclado | libxkbcommon, xkeyboard-config | códigos de tecla em símbolos, em todos os layouts |
| Seat | libseat (o backend embutido do seatd) | acesso aos dispositivos de vídeo e de entrada |
| Compositor | `eqos-compositor`, em Rust sobre o [Smithay](https://github.com/Smithay/smithay) | janelas, ponteiro, foco, o protocolo Wayland |
| Clientes | libwayland, o EGL do Mesa no Wayland | a base dos clientes em C e do EGL |
| Texto | cosmic-text, e a Inter em `/usr/share/fonts` | modelagem, layout e rasterização, na fonte da interface |

O kernel é construído com `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` e
`CONFIG_VIRTIO_INPUT`. Os drivers das GPUs reais, o amdgpu primeiro, vêm com o marco de hardware,
junto com o seu firmware.

## O compositor

O `eqos-compositor` é do próprio eQuanticOS, em `desktop/compositor`: a tela, as janelas, a entrada e
a animação são onde se sente a qualidade do sistema, e ser dono deles é o que permite que o design
system eQuantic Glass seja mais do que um tema. Ele é construído pela receita `eqos-desktop`, que
compila para x86_64 o workspace Cargo `desktop/` deste repositório.

O que ele faz hoje:

- **Tela.** Pega o primeiro vídeo conectado pelo libseat e define o seu modo preferido. O GBM aloca
  buffers que o vídeo pode exibir, o EGL e o OpenGL ES desenham neles, e o `DrmCompositor` do Smithay
  mantém o swapchain, redesenha só o que mudou e faz o flip. Um quadro espera o vblank do anterior, e
  os clientes recebem os seus callbacks de quadro quando ele chega.
- **Janelas.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, wl_seat, wl_data_device e wl_output. Uma janela nova
  é centralizada na tela, levada para a frente e recebe o teclado. Um clique leva para a frente a
  janela que está sob o ponteiro e dá o foco a ela.
- **Entrada.** O libinput pelo seat: movimento relativo e absoluto do ponteiro, botões, rolagem e
  teclas, com um mapa de teclado do xkeyboard-config. O ponteiro é uma seta que o próprio compositor
  desenha.

Ele roda como `eqos-compositor.service`, uma unit `Type=notify`: o systemd considera que ela
iniciou quando o seu primeiro quadro está na tela, então um boot que chega a `running` tem um
desktop. Os clientes o encontram em `/run/equanticos-desktop/wayland-0`.

O Mesa é construído com llvmpipe, o seu renderer por software: ele compila os shaders para o código da
própria CPU com o LLVM (construído a partir do código-fonte, só o alvo X86, uma única `libLLVM`
compartilhada) e distribui o desenho por todos os núcleos. Em um vídeo que nenhum driver de GPU
reivindica, o virtio-gpu do QEMU por exemplo, o GBM recorre ao `kms_swrast`, que desenha com llvmpipe
em dumb buffers: o compositor roda o mesmo caminho OpenGL ES em todos os testes que rodará em uma GPU.
Os drivers de GPU (radeonsi primeiro) vêm com o hardware de verdade.

Um quadro é desenhado antes de ser mostrado. Quando o vídeo aceita o fence do quadro (`IN_FENCE_FD`), o
kernel espera por ele; quando não aceita, como no virtio-gpu, o compositor espera pelo próprio quadro
antes de entregá-lo ao KMS, como o `needs_sync()` do Smithay pede. O llvmpipe desenha em threads, e sem
essa espera uma janela desenhada por último chegava à tela como o que estava embaixo dela. O
ponteiro é desenhado no próprio quadro, e não em um plano de cursor, porque o screendump do QEMU não
mostra o plano de cursor do virtio-gpu, e um teste que não vê o ponteiro não consegue prová-lo.

## Texto

O compositor desenha texto com o [cosmic-text](https://github.com/pop-os/cosmic-text), em Rust: o
rustybuzz modela uma string, o fontdb acha as fontes em `/usr/share/fonts` e o swash rasteriza os
glifos. O desktop COSMIC desenha o seu texto com ele, sobre a mesma base Smithay. O FreeType, o
HarfBuzz e o fontconfig, que o GTK e o Qt usam, vêm com o primeiro toolkit de clientes.

A imagem do desktop traz a Inter (a receita `font-inter`), a fonte que o design system eQuantic Glass
nomeia para a interface, no seu TrueType estático Regular, Medium, SemiBold e Bold. A JetBrains Mono,
a fonte monoespaçada do design, vem com o primeiro texto monoespaçado.

O primeiro texto do compositor é um rótulo, "eQuanticOS" em Inter SemiBold a 20 px, a 24 px das
bordas esquerda e inferior do desktop, atrás de todas as janelas. Ele é rasterizado uma vez, em uma
imagem que o renderer desenha como o ponteiro. Um sistema sem nenhuma fonte ainda tem o seu desktop:
nada é desenhado onde o rótulo ficaria, e o compositor avisa.

## Clientes

Um cliente Wayland entrega ao compositor o conteúdo da sua janela em um buffer, de duas maneiras, e o
compositor aceita as duas:

- **wl_shm**: pixels em memória compartilhada, desenhados pela CPU. O compositor os envia para o
  OpenGL ES.
- **linux-dmabuf**: um buffer na GPU, entregue como um descritor de arquivo dma-buf, que o compositor
  importa para o OpenGL ES sem copiar. O compositor anuncia os formatos que o seu renderer sabe ler e
  o dispositivo onde alocá-los (o render node).

Os clientes que desenham com OpenGL ES o fazem pelo EGL do Mesa e pela sua plataforma Wayland, sobre o
libwayland. No QEMU, o Mesa não tem driver para o render node do virtio-gpu, então um cliente EGL
recorre ao software e envia buffers wl_shm (o Mesa diz `failed to create dri2 screen` no console,
como de costume). Em uma GPU, ele envia dma-bufs.

## A prova

O teste da imagem `desktop` primeiro exige que o compositor informe que desenha com OpenGL ES
através do llvmpipe (`renderer=gles:llvmpipe` no QEMU): ele não tem outro renderer, e o teste garante
isso. O cliente GL também precisa ter desenhado com llvmpipe: o `boot-check` informa o renderer dele no fim
da última linha do boot (`gl=llvmpipe`), e o teste o exige ali.
Depois conduz o compositor do jeito que uma pessoa faria, e lê cada resultado de volta a partir da tela
([Testes](Testing-pt-BR#verificando-a-tela)):

1. O compositor informa o rótulo e a família que o sistema de fontes escolheu para ele, e o teste exige
   `font=Inter`; depois compara a região do rótulo na tela com uma imagem de referência,
   `images/desktop/golden/label.ppm`, pixel a pixel: outra string, tamanho, peso ou fonte falha.
2. O `boot-check` inicia três clientes Wayland, um depois do outro, então cada janela fica centralizada
   sobre a anterior:
   - `probe-client`, em Rust, uma janela de 640x400 em verde eQuantic (`#80b85c`) em um buffer wl_shm;
   - `probe-dmabuf`, em C, uma janela de 480x300 em lima eQuantic (`#acf27f`) em um dumb buffer que ele
     aloca no dispositivo de vídeo e entrega pelo linux-dmabuf, então o caminho dma-buf também é provado
     no QEMU;
   - `probe-gl`, em C, uma janela de 320x200 limpa com azul eQuantic (`#1f6fd1`) com OpenGL ES pelo
     EGL, que espera por um clique.
3. O compositor informa cada janela com o tipo de buffer que recebeu, e o teste exige `buffer=shm`
   para a primeira e `buffer=dmabuf` para a segunda. O cliente GL informa o renderer com que
   desenhou, a sua config EGL (`alpha`, e `visual`, o formato dos buffers que
   o compositor recebe) e o pixel que leu de volta do que desenhou (`drawn`): quando a tela discorda,
   essa linha diz qual dos lados está errado.
4. Quando a janela GL está na tela, o forge tira uma captura e verifica o desktop (`#0f2540`) e as três
   janelas, aninhadas. Depois move o ponteiro para o meio da tela pelo tablet virtio do QEMU.
5. Quando o compositor informa que o ponteiro se moveu, o forge verifica a seta branca nesse ponto e a
   janela GL ao lado dela, e clica.
6. O clique precisa chegar ao cliente GL, que imprime onde ele caiu na sua janela, e o `boot-check`
   informa que o boot terminou limpo.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe
  screen 1/7  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/7  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 3/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 4/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 5/7  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 6/7  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 7/7  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received gl=llvmpipe
  PASS
```

A verificação falha de forma explícita: se pedirmos que ache preto sob a seta, o mesmo teste para no
passo do ponteiro com `(642,406) is #ffffff, expected #000000`; com o rótulo desenhado em Bold em vez
de SemiBold, ele para no passo do rótulo com `748 of 8448 pixels differ`; e sem a Inter na imagem, ele
nomeia o passo de tela que nunca chegou, enquanto o compositor informa `font=none`. Sem a espera do compositor por um quadro desenhado, o passo
da janela GL para com `(512,320) is #acf27f, expected #1f6fd1`: o cliente desenhou o seu azul
(`drawn=#1f6fd1ff`), e a tela manteve a janela que estava embaixo dela. A sua primeira versão, no marco 5a,
flagrou a captura lendo o VGA padrão do q35 em vez do virtio-gpu; desde então, os boots de teste com
vídeo não têm VGA padrão.

## Os marcadores do compositor

Em um boot de teste (`equanticos.test=1`), o compositor imprime uma linha por fato que o teste
verifica; fora dos testes, não imprime nada:

| Linha | Quando |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | o seu primeiro quadro está na tela |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | com o seu primeiro quadro: o rótulo, a família que o sistema de fontes escolheu (`none` sem fontes) e onde ele está |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | um quadro que mostra uma janela nova está na tela |
| `EQUANTICOS_POINTER x=<x> y=<y>` | um quadro que mostra o ponteiro onde a entrada o moveu está na tela |

Cada uma é impressa no vblank do quadro que a mostra, não quando o quadro é desenhado, então uma
captura tirada na linha mostra o que ela diz.
