# Gráficos

> 🌐 Esta página em: [English](Graphics) · **Português** · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

O desktop está sendo construído de baixo para cima, e cada camada é provada pelo que chega à tela.
Hoje o eQuanticOS tem o seu próprio compositor Wayland: ele mostra a janela de um cliente, acompanha o
ponteiro e repassa cliques e teclas para a janela que está embaixo dele. Por enquanto ele desenha por
software; a renderização por GPU é a próxima etapa ([Roadmap](Roadmap-pt-BR)).

## A pilha

| Camada | Componente | Papel |
|---|---|---|
| Vídeo | o KMS do kernel, `virtio-gpu` no QEMU | modos, conectores, os buffers na tela |
| Desenho | pixman, em dumb buffers | renderização por software, até o Mesa |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, mouses, touchpads e tablets |
| Mapas de teclado | libxkbcommon, xkeyboard-config | códigos de tecla em símbolos, em todos os layouts |
| Seat | libseat (o backend embutido do seatd) | acesso aos dispositivos de vídeo e de entrada |
| Compositor | `eqos-compositor`, em Rust sobre o [Smithay](https://github.com/Smithay/smithay) | janelas, ponteiro, foco, o protocolo Wayland |

O kernel é construído com `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` e
`CONFIG_VIRTIO_INPUT`. Os drivers das GPUs reais, o amdgpu primeiro, vêm com o marco de hardware,
junto com o seu firmware.

## O compositor

O `eqos-compositor` é do próprio eQuanticOS, em `desktop/compositor`: a tela, as janelas, a entrada e
a animação são onde se sente a qualidade do sistema, e ser dono deles é o que permite que o design
system eQuantic Glass seja mais do que um tema. Ele é construído pela receita `eqos-desktop`, que
compila para x86_64 o workspace Cargo `desktop/` deste repositório.

O que ele faz hoje:

- **Tela.** Pega o primeiro vídeo conectado pelo libseat, define o seu modo preferido e desenha cada
  quadro com pixman em um de um pequeno swapchain de dumb buffers, exibido por um commit atômico e
  depois por page flips. Um quadro espera o vblank do anterior, e os clientes recebem os seus
  callbacks de quadro quando ele chega. O rastreamento de dano redesenha só o que mudou.
- **Janelas.** wl_compositor, wl_shm, xdg-shell, wl_seat, wl_data_device e wl_output. Uma janela nova
  é centralizada na tela, levada para a frente e recebe o teclado. Um clique leva para a frente a
  janela que está sob o ponteiro e dá o foco a ela.
- **Entrada.** O libinput pelo seat: movimento relativo e absoluto do ponteiro, botões, rolagem e
  teclas, com um mapa de teclado do xkeyboard-config. O ponteiro é uma seta que o próprio compositor
  desenha.

Ele roda como `eqos-compositor.service`, uma unit `Type=notify`: o systemd considera que ela
iniciou quando o seu primeiro quadro está na tela, então um boot que chega a `running` tem um
desktop. Os clientes o encontram em `/run/equanticos-desktop/wayland-0`.

Sem o Mesa não há GBM, então o `DrmCompositor` do Smithay (que precisa dele) ainda não é usado: o
`screen.rs` do compositor controla por conta própria a superfície KMS e o swapchain. Esse módulo é o
que o caminho por GPU substitui.

## A prova

O teste da imagem `desktop` conduz o compositor do jeito que uma pessoa faria, e lê cada resultado de
volta a partir da tela ([Testes](Testing-pt-BR#verificando-a-tela)):

1. O `boot-check` inicia o `probe-client`, um cliente Wayland que mostra uma janela de 640x400 em
   verde eQuantic (`#80b85c`) e espera por um clique.
2. Quando o compositor informa a janela na tela, o forge tira uma captura e verifica o desktop
   (`#0f2540`) e a janela, centralizada. Depois move o ponteiro para o meio da tela pelo tablet
   virtio do QEMU.
3. Quando o compositor informa que o ponteiro se moveu, o forge verifica a seta branca nesse ponto e
   a janela ao lado dela, e clica.
4. O clique precisa chegar ao cliente, que imprime onde ele caiu na sua janela, e o `boot-check`
   informa que o boot terminou limpo.

```bash
./eqos test desktop
```

```
  screen 1/3  1280x800, 4 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 2/3  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_CLIENT_CLICK button=272 x=320 y=200
  screen 3/3  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

A verificação falha de forma explícita: se pedirmos que ache preto sob a seta, o mesmo teste para no
passo 2 com `(642,406) is #ffffff, expected #000000`. A sua primeira versão, no marco 5a, flagrou a
captura lendo o VGA padrão do q35 em vez do virtio-gpu; desde então, os boots de teste com vídeo não
têm VGA padrão.

## Os marcadores do compositor

Em um boot de teste (`equanticos.test=1`), o compositor imprime uma linha por fato que o teste
verifica; fora dos testes, não imprime nada:

| Linha | Quando |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0` | o seu primeiro quadro está na tela |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h>` | um quadro que mostra uma janela nova está na tela |
| `EQUANTICOS_POINTER x=<x> y=<y>` | um quadro que mostra o ponteiro onde a entrada o moveu está na tela |

Cada uma é impressa no vblank do quadro que a mostra, não quando o quadro é desenhado, então uma
captura tirada na linha mostra o que ela diz.
