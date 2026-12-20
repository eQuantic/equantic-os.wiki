# Gráficos

> 🌐 Esta página em: [English](Graphics) · **Português** · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

O desktop está sendo construído de baixo para cima, e cada camada é provada pelo que chega à tela.
Hoje o eQuanticOS tem o seu próprio compositor Wayland: ele mostra as janelas dos clientes em molduras
próprias, cujas barras de título as movem, fecham, maximizam e restauram, acompanha o ponteiro e repassa
cliques e teclas para a janela que está embaixo dele, desenha com OpenGL ES pelo Mesa (llvmpipe onde
nenhum driver de GPU reivindica o vídeo), desenha texto na fonte da interface, e desenha a barra
superior com o app ativo e o relógio. O resto do shell vem a seguir ([Roadmap](Roadmap-pt-BR)).

## A pilha

| Camada | Componente | Papel |
|---|---|---|
| Vídeo | o KMS do kernel, `virtio-gpu` no QEMU | modos, conectores, os buffers na tela |
| Desenho | Mesa: GBM, EGL, OpenGL ES, e llvmpipe sobre o LLVM | buffers que o vídeo exibe, e o desenho neles; llvmpipe onde nenhum driver de GPU reivindica o vídeo |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, mouses, touchpads e tablets |
| Mapas de teclado | libxkbcommon, xkeyboard-config | códigos de tecla em símbolos, em todos os layouts |
| Seat | logind, pelo libseat; o barramento do sistema do dbus-broker; Linux-PAM | a sessão do compositor no seat0, e o acesso aos dispositivos de vídeo e de entrada |
| Compositor | `eqos-compositor`, em Rust sobre o [Smithay](https://github.com/Smithay/smithay) | janelas e as suas molduras, ponteiro, foco, o protocolo Wayland |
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
- **Janelas.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, xdg-decoration, wl_seat, wl_data_device e
  wl_output. Uma janela nova é centralizada na tela com a sua barra de título, levada para a frente e
  recebe o teclado, e o seu cliente é avisado de que ela está ativa. Um clique leva para a frente a
  janela que está sob o ponteiro e dá o foco a ela; quando a janela com o foco fecha, a janela do topo
  fica com o teclado.
- **Entrada.** O libinput pelo seat: movimento relativo e absoluto do ponteiro, botões, rolagem e
  teclas, com um mapa de teclado do xkeyboard-config. O ponteiro é uma seta que o próprio compositor
  desenha.
- **Sessão.** Ele roda em uma sessão do logind do tipo `wayland` no seat0 e no VT 1. A sua unit nomeia
  um serviço PAM, `PAMName=eqos-compositor`, então o systemd roda essa pilha do PAM antes de iniciá-lo,
  e o `pam_systemd` do Linux-PAM registra a sessão; depois o libseat pega os dispositivos de vídeo e de
  entrada do logind, pelo barramento do sistema que o dbus-broker roda. O libseat é construído só com
  o backend do logind, então um compositor que não recebe uma sessão falha ao iniciar em vez de abrir
  os dispositivos por conta própria.

Ele roda como `eqos-compositor.service`, uma unit `Type=notify`: o systemd considera que ela
iniciou quando o seu primeiro quadro está na tela, então um boot que chega a `running` tem um
desktop. Os clientes o encontram em `/run/user/0/wayland-0`, o diretório de runtime da sua sessão.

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

## Molduras das janelas

Uma janela cujo cliente a pede recebe a moldura do sistema, como o canvas de design a desenha (os boards
02 e 03 do eQuantic Glass). Um cliente a pede pelo protocolo xdg-decoration, e o compositor prefere
desenhar a moldura; um cliente que nunca a pede desenha a sua própria, como o protocolo diz, então um
toolkit que desenha a sua própria barra de título nunca fica com duas.

A moldura é a barra de título compacta:

- 32 px de altura acima do conteúdo da janela, com os cantos de cima arredondados em 12, e uma borda
  de 1 px em volta da janela, branca a 16 %, que acompanha os cantos de baixo arredondados da janela;
- o título em Inter 13/600, centralizado na janela e cortado com reticências quando não cabe;
- à esquerda, fechar, minimizar e maximizar: quadrados de 14 px com r 4, a 24 px um do outro, cada um
  com uma área de clique de 24 × 24. Eles são vermelho, âmbar e verde na janela ativa, e neutros nas
  outras, onde o título esmaece para a metade e a barra para 70 %. Os seus glifos aparecem enquanto o
  ponteiro está sobre eles.

O que a barra faz:

- arrastá-la move a janela, cuja barra nunca sai pelo topo da tela;
- um clique duplo maximiza a janela ou a restaura;
- fechar pede ao cliente que feche (`xdg_toplevel.close`);
- maximizar pede ao cliente que preencha a área útil, entre a barra superior e o dock, e um segundo
  clique restaura o tamanho e o lugar que a janela tinha. A janela só se move quando o cliente adota o
  novo estado, então a tela nunca a mostra no meio do caminho;
- minimizar tira a janela da tela, para o bloco do seu app no [dock](#o-dock), onde um clique a traz
  de volta;
- pressionar um controle o escurece, e ele age quando o botão é solto sobre ele; sair dele antes de
  soltar cancela o clique.

A barra é uma imagem desenhada na CPU pelo `desktop/chrome` (o crate `eqos-chrome`): formas pintadas
por cobertura, então os contornos saem com antialiasing, e o título pelo mesmo código de texto do
rótulo. Ela só é redesenhada quando o que mostra muda, e os testes do crate leem os seus pixels na
máquina de build.

### Cantos e sombras

Uma janela com moldura tem uma forma só: a sua barra, o seu conteúdo e a sua borda juntos, com cantos
de 12 px em toda a volta, o raio da barra compacta. O compositor desenha o resto dessa forma com
shaders, pelo que o Smithay oferece para quem desenha por conta própria
(`desktop/compositor/src/shape.rs`):

- **os cantos de baixo**: as superfícies do cliente são desenhadas por um shader de textura posto no
  lugar do shader padrão do Smithay, que as corta na forma que fica por dentro da borda, com 11 px,
  para que o conteúdo, a borda e o lado de fora compartilhem os centros dos seus cantos. O corte é
  calculado nos próprios pixels da moldura, então ele corta todas as superfícies da janela do mesmo
  jeito; os popups de uma janela nunca são cortados;
- **a borda** abaixo da barra é um anel entre a forma e a forma recuada em 1 px, então ela acompanha a
  curva;
- **a sombra** é a elevação do design: e2, `0 40 90` preto a 55 %, na janela ativa, e e1, `0 18 40`
  preto a 35 %, nas outras. Ela é a forma da janela borrada por uma gaussiana de metade do raio de
  blur, como o CSS lê um box-shadow, e só aparece do lado de fora da forma, então a barra translúcida
  deixa o desktop aparecer através dela.

Uma janela maximizada encosta nas bordas da tela: cantos retos, sem corte, sem sombra. O ponteiro só
alcança uma janela sobre a sua forma ou as suas alças (abaixo); um canto cortado fica dentro da alça
do seu canto.

O shader da sombra calcula o blur do retângulo de cantos retos em forma fechada, um produto de duas
funções de erro, e subtrai o que os cantos cortam em quatro linhas amostradas em cada faixa de cantos.
O mesmo modelo roda na CPU no `eqos-chrome`, cujos testes o mantêm fiel à matemática, e o teste do
desktop lê os pixels do shader nos valores que esse modelo dá.

### Redimensionamento

Uma janela com moldura é redimensionada pelas suas alças, como o board 10 do canvas de design as
desenha:

- cada lado tem uma faixa de 8 px, 6 px por fora da moldura e 2 px por dentro dela, então uma janela
  encostada na borda da tela ainda pode ser redimensionada; cada canto tem um L de 16 px ao longo dos
  dois lados, que prevalece onde os lados se encontram. Uma alça pertence à janela que ela emoldura,
  acima do que estiver embaixo dela, e uma janela maximizada não tem nenhuma;
- sobre uma alça, o ponteiro é uma seta de duas pontas, ↔ ou ↕ em um lado e uma diagonal em um canto,
  e a alça se acende como uma linha accent-300 de 2 px ao longo da moldura, acompanhando os seus
  cantos arredondados;
- um arrasto dá à janela o tamanho que o ponteiro indica: o compositor configura o cliente com o
  estado `resizing` do xdg-shell, uma vez por lote de entrada e não a cada movimento, e mantém os lados
  não arrastados onde estavam à medida que o cliente faz o commit de cada tamanho. Uma janela fica
  dentro do mínimo e do máximo do seu cliente e nunca menor que 160x80, espaço para os controles da
  sua barra, e arrastar o seu topo nunca põe a sua barra sob a barra superior. Um cliente que desenha
  a sua própria moldura pode iniciar o mesmo arrasto (`xdg_toplevel.resize`).

O compositor informa a nova geometria quando o arrasto termina (`EQUANTICOS_WINDOW_RESIZED`).

### Snapping

Uma janela arrastada pela sua barra se encaixa nas bordas da tela (snapping), como o board 10 a
desenha. Quem decide é o ponteiro, não a janela:

- na borda de cima (na barra superior, ou até 2 px abaixo dela), a janela é maximizada;
- na borda esquerda ou direita (até 2 px), ela preenche essa metade da área útil;
- em um lado, a até 72 px do topo ou da base da área útil, ela preenche esse quarto.

Um alvo é armado quando o ponteiro fica 150 ms sobre ele, então um arrasto rápido que passa por uma
borda nunca encaixa a janela por acidente. Um contorno de vidro então o mostra sob a janela arrastada:
o alvo recuado em 6 px, com cantos de 14, accent-300 a 14 % dentro de uma borda de 2 px a 80 %. Soltar
encaixa a janela; sair do alvo antes, ou soltar antes de ele ser armado, não. O encaixe configura o
cliente com o tamanho do alvo e com os estados `tiled` do xdg-shell dos lados da área útil que ele
toca, como o Mutter informa a uma janela encaixada sozinha, e move a janela para lá quando o cliente
faz o commit desse tamanho. As metades e os quartos cobrem a área útil exatamente.

Uma janela encaixada ou maximizada arrastada 3 px pela sua barra retoma o tamanho que tinha antes e,
quando o seu cliente faz o commit dele, vai para baixo do ponteiro, com o ponto da sua barra que o
ponteiro segurava mantido na mesma proporção, como fazem o GNOME, o KWin e o COSMIC. Uma janela
encaixada redimensionada pelas suas alças passa a flutuar no seu novo tamanho.

Enquanto nenhum alvo está sob o ponteiro, os lados da janela arrastada são puxados para as linhas
próximas deles, as bordas magnéticas do board: cada lado da sua moldura a até 8 px de uma linha vai
parar sobre ela. As linhas são os lados da área útil e os lados de todas as outras janelas que não
estão maximizadas e estão no mesmo nível que ela (sobrepostas a ela, ou a até 40 px de distância no
sentido transversal), primeiro na horizontal, depois na vertical, prevalecendo o mais próximo dos
dois lados de uma janela. A linha que um lado tomou aparece como uma guia enquanto o arrasto dura:
1 px de accent-300 com um brilho de 6 px, sobre o próprio pixel mais externo do lado, de ponta a
ponta da área útil, acima de todas as janelas e abaixo da barra superior e do dock. É uma atração,
como as do KWin e do COSMIC, e não uma resistência como a do GNOME, que só detém um lado no momento
em que ele ultrapassa uma borda; e nenhum deles desenha uma guia. Com o Alt pressionado, a janela
arrastada não é puxada nem encaixada.

### Snap assist e bordas compartilhadas

Quando uma janela arrastada até uma metade aparece ali, o snap assist oferece as outras janelas para
a metade que ficou livre, como o board 10 o desenha. A metade livre escurece, #0b1020 a 35 %, e um
cartão de vidro no meio dela lista "Fill the other side", uma pílula por outra janela, a da frente
primeiro, com o nome do seu app e a cor do seu bloco no dock, e "Not now". Soltar o botão sobre uma
pílula encaixa essa janela na metade livre e a traz para a frente. Um nome é cortado depois de
320 px, como o rótulo do dock, e o cartão oferece só as janelas da frente que cabem na metade, 14 na
área útil. "Not now", o Esc, pressionar o botão em qualquer lugar fora do cartão, um novo arrasto ou
redimensionamento, ou a janela encaixada sair da sua metade ou ser fechada: qualquer um deles fecha
o cartão. Sem outra janela, ou com uma janela já encaixada na outra metade ou em um dos seus
quartos, nenhum cartão se abre. O macOS oferece o lado livre da mesma forma no Split View, em tela
cheia, e o Windows e o Tiling Assistant do Ubuntu fazem o mesmo no desktop, este com um seletor de
apps; o GNOME, o KWin e o COSMIC não oferecem nada. Um quarto deixa livre um L de três quartos, não
um único retângulo, então só uma metade abre o cartão.

Um lado que duas janelas compartilham redimensiona as duas, como faz o divisor do Split View do
macOS. Quando um lado de uma janela é arrastado e o lado oposto de outra janela o encontra, a até
2 px (as bordas de 1 px das molduras) ao longo de mais de 40 px, o outro lado acompanha o arrastado,
e a linha para onde qualquer uma das duas janelas atinge o seu menor tamanho, como fazem o tile
match do Mutter e os tiles do KWin. Isso vale para quaisquer duas janelas cujos lados se encontram,
não só para as encaixadas: as bordas magnéticas alinham as janelas, e uma borda compartilhada é a
razão de alinhá-las. Depois, as duas janelas flutuam nos seus novos tamanhos, como faz uma janela
encaixada redimensionada; o Split View, o Mutter, o KWin e o Windows mantêm o par junto na nova
proporção.

### O menu da janela

Pousar o ponteiro por 400 ms no controle de maximizar de uma janela, o verde, abre o menu da janela
embaixo dele, como o macOS oferece a partir do mesmo botão desde o Sequoia, e o Windows 11 a partir
do seu próprio botão de maximizar. O board 20 o desenha: 308 px de vidro Thick, a sua própria cor a
82 %, com a sua sombra. Em ordem:

- **Return to previous size**, primeiro, quando a janela está encaixada ou maximizada.
- **Move & resize**: as metades esquerda, direita, de cima e de baixo.
- **Fill & arrange**: preencher a tela, lado a lado, três e quatro. Um arranjo posiciona a janela e
  as janelas logo atrás dela, na sua ordem de empilhamento, como o macOS posiciona as suas "próximas
  janelas"; um bloco fica esmaecido enquanto não há janelas suficientes atrás.
- **Move to display**, esmaecido enquanto há um só monitor, o que o rodapé informa.
- **Centre**: a janela no meio da área útil, no seu tamanho, ou no tamanho ao qual ela volta.

Sobre uma opção, cada janela que ela posiciona aparece contornada onde vai parar, 4 px para dentro:
a sua própria janela em accent, as outras tracejadas e com o seu nome. O rodapé nomeia a opção e as
suas teclas. Um clique age quando o botão é solto sobre a mesma opção, e a janela mantém o teclado.
Um clique rápido no controle continua maximizando: pressionar o botão interrompe a espera. O menu
fica 300 ms depois que o ponteiro sai dele e do controle, e o Esc, pressionar o botão fora dele, ou
a sua janela ser arrastada, redimensionada, minimizada ou fechada o fecham.

As teclas fazem o mesmo sem o menu, na janela que tem o teclado, e a janela nunca as vê:

| Teclas | O que fazem |
|---|---|
| Super ← / Super → | a metade esquerda / direita |
| Super Alt ↑ / Super Alt ↓ | a metade de cima / de baixo |
| Super ↑ | preencher a tela |
| Super ↓ | voltar ao tamanho anterior |
| Super Alt 2 / 3 / 4 | lado a lado / três / quatro |
| Super C | centralizar |
| Super Z | abrir o menu da janela |

O Super é a tecla que os usuários do Windows e do GNOME já usam para as metades; o macOS usa Fn ou
Globe com Control, e C para centralizar, o que o eQuanticOS mantém. A tela cheia, "Keep above other
windows", navegar pelo menu com o teclado, o toque longo nas telas sensíveis ao toque e o menu para
as janelas que desenham a sua própria moldura vêm depois.

## A barra superior

O compositor desenha a barra superior do canvas de design (board 07), com 28 px de altura ao longo do
topo da tela, acima de todas as janelas. Ela é desenhada no compositor, como o GNOME Shell desenha a
sua, e não por um cliente separado pelo layer-shell, como fazem o KDE Plasma e o COSMIC: o vidro da
barra precisa do que só o compositor vê, o que está embaixo dela.

- **O símbolo do eQuantic**, com 22 px, no canto esquerdo da barra, onde o menu do sistema vai abrir.
  Ele é desenhado a partir do próprio SVG do canvas de design: o `eqos-chrome` lê os dados de path que
  ele usa (`M`, `L`, `C`, `Z` absolutos) e os preenche por cobertura, e um teste mantém a cópia em
  `desktop/chrome/assets/` igual ao arquivo do canvas.
- **O nome do app ativo**, em Inter 13/600: o `Name` da desktop entry do app_id da janela com o foco
  (`/usr/share/applications/<app_id>.desktop`), ou, na falta dela, o título da janela. O GNOME tirou o
  nome do app da sua barra; o eQuanticOS o mantém, como o macOS faz, porque os menus do app vão ficar
  ao lado dele.
- **O relógio**, à direita, `Sun 13 Dec 14:32` no fuso horário do sistema, com os algarismos tabulares
  da Inter para que nunca trema. Um `timerfd` no relógio de parede, armado para o próximo minuto cheio,
  acorda o compositor quando o minuto vira e quando o relógio é ajustado, como faz o relógio de parede
  do GNOME.

A barra reserva a sua altura: as janelas novas são centralizadas na área útil abaixo dela, maximizar
preenche essa área, e a barra de uma janela não pode ser arrastada para debaixo dela. A barra é de
vidro Regular (veja [O vidro](#o-vidro)). Um clique na barra deixa o teclado onde está.

## O dock

O compositor desenha o dock do canvas de design (board 07) ao longo da parte de baixo da tela, acima
de todas as janelas, pelo mesmo motivo por que desenha a barra superior: nenhum protocolo upstream
permite que um cliente liste as janelas e também aja sobre elas, e o vidro precisa do que só o
compositor vê.

- **A barra**: 72 px de altura com cantos de 24, centralizada 14 px acima da borda inferior, de vidro
  Thin dentro de uma borda de 1 px branca a 18 %, como o seu rótulo. Sem nenhum app aberto, ela não é
  desenhada.
- **Os blocos**: um por app aberto, com as janelas agrupadas por app_id, na ordem em que os apps
  abriram, então um bloco nunca se move sob uma mão que vai alcançá-lo. Um bloco tem 52 px com cantos
  de 14, a 10 px das pontas do dock e do bloco seguinte. Nenhum app traz um ícone ainda, então um bloco
  mostra a primeira letra do nome do app (o `Name` da sua desktop entry, ou o título da sua janela,
  como a barra superior o nomeia) sobre uma das cores de bloco do board, escolhida pelo app_id. Uma
  janela que não nomeia nenhum app ganha um bloco só seu, e um app sai quando a sua última janela
  fecha.
- **O ponto de execução**: 4 px, 8 px abaixo do bloco, um por app, quantas janelas ele tiver.
- **O ponteiro**: o bloco sob ele sobe 6 px e o seu nome aparece acima dele em um rótulo. Pressionar
  comprime o bloco; soltar sobre ele leva para a frente a janela da frente do app e lhe dá o teclado:
  a sua janela mais alta na pilha ou, quando todas estão minimizadas, a última minimizada, trazida de
  volta primeiro. Um clique nunca minimiza, assim como a dash do GNOME não minimiza: minimizar tem o
  seu próprio controle.

Uma janela minimizada sai da tela e mantém o seu lugar. O teclado vai para a janela que fica então no
topo, e a janela minimizada não recebe callbacks de quadro até voltar, e é por eles que o xdg-shell
pede a um cliente que regule o seu ritmo. Um cliente pode minimizar a sua própria janela
(`xdg_toplevel.set_minimized`), e o compositor agora anuncia o que faz, maximizar e minimizar, em
`wm_capabilities`.

O dock reserva o seu espaço: 14 px abaixo dele, os seus 72 px, e 14 px acima dele, onde uma janela
maximizada para (board 09). A área útil é a tela menos a barra superior e essa reserva, e ela vale
tenha o dock blocos ou não, então nenhuma janela se move quando o primeiro app abre. As janelas ainda
podem ser arrastadas por cima da faixa do dock, e o dock fica acima delas.

## O vidro

Os controles do shell ficam sobre vidro, como a Apple põe o Liquid Glass nos controles e na navegação
e nunca no conteúdo: a barra superior, o dock e o seu rótulo, e o cartão do snap assist. O que está
atrás de cada um é borrado e saturado, e a imagem da superfície vai por cima com o seu
preenchimento, a sua borda de 1 px onde ela tem uma, e o seu friso, um realce de 1 px ao longo do
topo por dentro da borda e um sombreado ao longo da base. A Apple não dá números para os seus
materiais, então são usados os do design system (Foundations, "Glass materials"):

| Material | Onde | Blur | Saturação | Preenchimento | Friso |
|---|---|---|---|---|---|
| Thin | o dock e o seu rótulo | 20 | 160 % | branco a 8 % | branco a 28 % em cima |
| Regular | a barra superior | 28 | 180 % | branco a 12 % | branco a 32 % em cima, ink a 18 % embaixo |

O cartão do snap assist mantém o desenho do próprio board 10: o blur, a saturação e o friso do
Regular sob a cor do cartão a 85 %.

Como ele é desenhado:

- **O fundo, desenhado de novo fora da tela.** O Smithay 0.7 não dá a um elemento nenhum jeito de ler
  o que foi desenhado atrás dele, e uma cópia do quadro leria pixels que o damage tracker não
  redesenhou, entre eles os do próprio vidro. Então, antes de cada quadro, os elementos atrás de uma
  superfície são desenhados em uma textura da sua região (a superfície e três desvios-padrão do seu
  blur em volta dela) por um damage tracker só dela.
- **Borrado só quando algo mudou.** Esse tracker diz quando qualquer coisa atrás da superfície mudou;
  só então o fundo é borrado de novo e o vidro da superfície é redesenhado.
- **Uma gaussiana, como é o `blur()` do CSS.** O fundo é reduzido à metade três vezes, cada redução
  uma média 2x2, borrado a um oitavo do seu tamanho por uma gaussiana em duas passadas, e desenhado
  de volta no tamanho inteiro. A gaussiana acrescenta só a variância que as reduções e o desenho de
  volta não acrescentam, como o `ClutterBlur` do GNOME reduz antes de borrar. O KWin, o Hyprland e o
  COSMIC usam dual Kawase no lugar dela.
- **Saturado, depois cortado.** O desenho de volta satura como faz o `saturate()` do CSS e corta na
  forma arredondada da superfície; o preenchimento e o friso estão na imagem da superfície, desenhada
  pelo `eqos-chrome`.

Onde os shaders do vidro não compilam, as superfícies ficam no fallback sólido do design, `#232838`,
com a mesma borda e o mesmo friso, e `EQUANTICOS_COMPOSITOR_READY` termina com `glass=solid` no
lugar de `glass=blur`.

### Tom adaptativo

O tom das barras acompanha o que está atrás delas, como a Apple adapta o vidro de elementos pequenos
como as barras de ferramentas: o seu texto e os seus símbolos ficam mais escuros sobre conteúdo claro
e mais claros sobre conteúdo escuro. Para a barra superior, o dock e o seu rótulo:

- **A leitura.** Depois que o fundo de uma barra mudou, e no máximo quatro vezes por segundo (os 4 Hz
  do board 07), o compositor lê de volta da GPU o fundo borrado embaixo dela, a um oitavo do seu
  tamanho, e o mede como o vidro o mostra, saturado: a sua luminância relativa média, e o seu pixel
  mais escuro e o seu pixel mais claro.
- **A tinta.** Clara (`#EEF1F8`) ou escura (`#0E1324`): escura onde a luminância média passa de
  0,178, onde as duas tintas contrastam igualmente com o que está atrás delas, com uma histerese de
  0,1 em volta desse valor para que a tinta nunca pisque.
- **Só o tom necessário.** O preenchimento é o mínimo que mantém a tinta a 4,5 : 1 no pior pixel: sob
  tinta escura, branco, no mínimo o das barras claras do board 07 (45 % na barra superior, 40 % no
  dock); sob tinta clara, o próprio branco do material, ou ink-950 onde o que está atrás é claro
  demais para o branco.
- **O que acompanha a tinta.** O texto da barra superior e o seu símbolo do eQuantic, colorido sob
  tinta escura (a versão da marca do canvas para fundos claros), os pontos de execução do dock, o
  texto do rótulo e, sob tinta escura, a borda (branco a 70 %) e o sombreado (ink a 6 %) da barra
  clara do board 07.

O cartão do snap assist mantém a tinta clara: a sua própria cor a 85 % a mantém a 8,7 : 1 mesmo sobre
branco. A luz que acompanha o ponteiro, a refração nas bordas e o ajuste Reduce transparency vêm
depois.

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
   sobre a anterior, e cada um pede a moldura do compositor:
   - `probe-client`, em Rust, uma janela de 640x400 em verde eQuantic (`#80b85c`) em um buffer wl_shm;
   - `probe-dmabuf`, em C, uma janela de 480x300 em lima eQuantic (`#acf27f`) em um dumb buffer que ele
     aloca no dispositivo de vídeo e entrega pelo linux-dmabuf, então o caminho dma-buf também é provado
     no QEMU. Ele desenha um novo buffer em cada tamanho que o compositor pede
     (`EQUANTICOS_DMABUF_RESIZED size=<w>x<h>`);
   - `probe-gl`, em C, uma janela de 320x200 limpa com azul eQuantic (`#1f6fd1`) com OpenGL ES pelo
     EGL, que espera por um clique.
3. O compositor informa cada janela com o tipo de buffer que recebeu e `decoration=server`, e o teste
   exige `buffer=shm` para a primeira e `buffer=dmabuf` para a segunda. O cliente GL informa o renderer
   com que desenhou, a sua config EGL (`alpha`, e `visual`, o formato dos buffers que o compositor
   recebe) e o pixel que leu de volta do que desenhou (`drawn`): quando a tela discorda, essa linha diz
   qual dos lados está errado.
4. Quando a janela GL está na tela, o forge tira uma captura e verifica o desktop (`#0f2540`), o vidro
   da barra superior sobre ele (`#1f416c`: o azul do desktop saturado a 180 % sob branco a 12 %) e as
   três janelas, aninhadas, e compara três barras com imagens de referência: a da janela de software,
   inativa (`bar-inactive.ppm`), a da janela GL, ativa (`bar-active.ppm`), e a parte esquerda da
   barra superior, que nomeia o cliente GL como `GL Probe` a partir da desktop
   entry que o `probe-gl` traz (`top-bar.ppm`). Ao lado da janela de software, que não está ativa, ele
   lê o desktop escurecido pela sombra de e1, no valor que o modelo da sombra do `eqos-chrome` dá.
5. O dock tem os três apps, `Software Probe, DMA-BUF Probe, GL Probe`, nomeados pelas desktop entries
   que os probes trazem. O teste o compara com uma imagem de referência (`dock.ppm`), lê o seu vidro
   sobre o desktop (`#183860`) e o ponto de execução sob cada bloco. Ele pousa o ponteiro no bloco do
   meio, que sobe com o seu rótulo (`dock-hover.ppm`), e clica: a janela dma-buf vem para a frente da
   GL e a barra superior a nomeia. Um clique no bloco do app GL traz a janela GL de volta.
6. Ele arrasta a janela GL pela sua barra através do tablet virtio do QEMU e, quando o compositor
   informa o movimento, encontra a janela GL no seu novo lugar e a janela de baixo onde ela estava.
7. Ele move o ponteiro para cima da janela GL, verifica a seta branca ali, e clica. O clique precisa
   chegar ao cliente GL, que imprime onde ele caiu na sua janela e sai.
8. Ele arrasta a janela dma-buf até a borda esquerda, lê a prévia e solta: a janela preenche a metade
   esquerda, a metade direita escurece, e o cartão do snap assist oferece `Software Probe`, comparado
   com uma imagem de referência (`snap-assist.ppm`). O Esc fecha o cartão. Encaixada de novo, a
   janela o abre de novo, e um clique na pílula preenche a metade direita com a janela de software.
   Arrastada para fora e de volta até a borda direita, a janela de software se encaixa ali de novo sem
   cartão, já que a metade esquerda está ocupada. O teste arrasta o lado esquerdo da janela de
   software, que o lado direito da janela dma-buf encontra em x=640, 100 px para a direita: a janela
   dma-buf cresce com ele até 740 de largura, o que o teste lê depois de x=640, sob a sombra da janela
   de software. Depois o lado volta.
9. Ele clica no controle de fechar da janela dma-buf. O cliente recebe o pedido de fechar e sai. A
   janela de software é trazida de volta a 640x400 em `320,180` pelo seu lado inferior e pela sua
   barra.
10. Ele pousa o ponteiro logo fora do lado direito da janela de software: o lado se acende em
    accent-300 e o ponteiro é ↔. Ele arrasta o lado 100 px para fora, e a janela fica com 740x400
    com o seu lado esquerdo onde estava, e depois de volta; depois o canto superior esquerdo por
    (-50, -30), e a janela fica com 690x430 em 270,150, com os seus lados direito e inferior onde
    estavam, e depois de volta.
11. Ele arrasta a janela de software pela sua barra até a borda esquerda e mantém o botão pressionado
    ali: depois de 150 ms aparece a prévia da metade esquerda, e o teste lê a sua borda, o seu
    preenchimento e a outra metade lisa. Ao soltar, a janela preenche a metade esquerda em
    `0,60,640x640`. Quando ele a arrasta para fora da metade até a borda direita perto do topo e segura
    ali, aparece a prévia do quarto superior direito; ao soltar, a janela preenche o quarto em
    `640,60,640x304`. Arrastada para fora a partir do meio da sua barra até (640, 164), ela volta no
    seu próprio tamanho com o meio da sua barra sob o ponteiro, em `320,180`, onde estava.
12. Ele arrasta a janela até 5 px do lado esquerdo da área útil e a segura ali: o seu lado é puxado
    para o da área útil, e a guia aparece ao longo do lado, onde o teste a lê abaixo da janela e
    abaixo da barra superior. Ao soltar, a janela fica em `1,180`, encostada no lado. O Alt é
    pressionado e, quando o compositor o informa (`EQUANTICOS_MODIFIERS alt=down`), a janela é
    arrastada 4 px de volta para a direita: ela fica em `5,180`, onde o ponteiro a deixou. O Alt é
    solto, e a janela é arrastada de volta para `320,180`. Depois ela é arrastada 500 px para baixo,
    com o seu verde sob o dock: o dock o lê e passa para tinta escura sobre branco a 40 %
    (`EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40`), o que o teste compara com uma
    imagem de referência (`dock-tint.ppm`), e a janela volta para cima.
13. Ele pousa o ponteiro no controle de maximizar da janela de software: o menu da janela se abre
    embaixo dele, o que o teste compara com uma imagem de referência (`window-menu.ppm`). Sobre o
    bloco da metade esquerda, a metade esquerda da área útil aparece contornada em accent, lida nos
    seus dois lados, e um clique encaixa a janela ali. Pousar o ponteiro no controle da janela
    encaixada abre o menu com "Return to previous size" primeiro, e um clique nele traz a janela de
    volta para `320,180`. Depois o Super é pressionado e, quando o compositor o informa
    (`logo=down`), ← encaixa a janela à esquerda e ↓ a traz de volta.
14. Ele clica no controle de minimizar da janela de software: o desktop fica liso onde a janela estava,
    e o dock mantém o bloco do seu app, o único (`dock-minimised.ppm`). Um clique no bloco traz a
    janela de volta para onde estava.
15. Ele clica no controle de maximizar da janela: o cliente redesenha em 1280x640, e a tela fica verde
    de baixo da barra superior e da barra da própria janela até 14 px acima do dock, até os seus cantos
    retos, com a sua borda embaixo. O vidro do dock borra o verde da janela na parte de cima dele, o
    que o teste compara com uma imagem de referência (`dock-glass.ppm`). Na sua borda direita, o
    ponteiro continua sendo a seta: uma janela maximizada não tem alças. Um clique duplo na barra da
    janela a restaura para 640x400 no seu lugar.
16. Restaurada e sozinha, a janela está ativa: o teste lê os seus cantos cortados, em cima e embaixo,
    o conteúdo dentro da curva, a sombra de e2 ao lado e abaixo dela e nenhuma sombra sob a barra,
    tudo nos valores do modelo, e compara o seu canto inferior esquerdo, com a borda e a sombra, com
    uma imagem de referência (`corner.ppm`).
17. O `boot-check` lê a sessão do compositor de volta a partir do logind (`seat=seat0 vt=1 type=wayland
    session-state=active`), verifica que o barramento de usuário da sessão responde e que o relógio da
    barra superior mostra a hora do sistema (`clock=system`), e informa o que os clientes receberam,
    `close=received` e `maximise=restored` (depois que o compositor também mostrou a janela
    restaurada), e que o boot terminou limpo.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1 glass=blur
  screen 1/58  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/58  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps=""
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,180,640x400 buffer=shm decoration=server
  screen 3/58  pointer to 0.05,0.5
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,230,480x300 buffer=dmabuf decoration=server
  screen 4/58  seen
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,280,320x200 buffer=shm decoration=server
  screen 5/58  1280x800, 9 pixels as expected (...), 642x32 at 319,148 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 6/58  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe, GL Probe"
  screen 7/58  1280x800, 4 pixels as expected (...), 196x72 at 542,714 as images/desktop/golden/dock.ppm, pointer to 0.5,0.98
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
  screen 8/58  196x110 at 542,672 as images/desktop/golden/dock-hover.ppm, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
  screen 9/58  1280x800, 1 pixels as expected (...), pointer to 0.5484375,0.9375, left click
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 10/58  1280x800, 1 pixels as expected (...), pointer to 0.05,0.5
  screen 11/58  322x32 at 479,248 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.33, drag to 0.75,0.455
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,380,320x200
  screen 12/58  1280x800, 3 pixels as expected (...), pointer to 0.65,0.5875
  screen 13/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 14/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.2675, drag to 0,0.4, held
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 15/58  1280x800, 1 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
  screen 16/58  1280x800, 2 pixels as expected (...)
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 17/58  1280x800, 1 pixels as expected (...), 200x150 at 860,290 as images/desktop/golden/snap-assist.ppm, esc down
          | EQUANTICOS_SNAP_ASSIST closed
  screen 18/58  1280x800, 1 pixels as expected (...), pointer to 0.25,0.055, esc up, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 19/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 20/58  pointer to 0.7265625,0.44625, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_SNAP_ASSIST closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 21/58  1280x800, 3 pixels as expected (...), pointer to 0.75,0.055, drag to 0.9999,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=right geometry=640,28,640x672
  screen 22/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 23/58  1280x800, 2 pixels as expected (...), pointer to 0.49921875,0.5, drag to 0.57734375,0.5
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=640,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,740x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=740,60,540x640
  screen 24/58  1280x800, 3 pixels as expected (...), pointer to 0.57734375,0.5, drag to 0.49921875,0.5
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x640
  screen 25/58  1280x800, 2 pixels as expected (...), pointer to 0.01484375,0.055, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 26/58  pointer to 0.78125,0.8775, drag to 0.78125,0.5775
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x400
  screen 27/58  pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 28/58  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.475
  screen 29/58  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.475, drag to 0.83125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,740x400
  screen 30/58  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.475, drag to 0.753125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 31/58  pointer to 0.246875,0.18125, drag to 0.2078125,0.14375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,150,690x430
  screen 32/58  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.14375, drag to 0.246875,0.18125
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 33/58  pointer to 0.5,0.205, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 34/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=-320,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 35/58  1280x800, 3 pixels as expected (...), pointer to 0.25,0.055, drag to 0.9999,0.075, held
          | EQUANTICOS_SNAP_PREVIEW target=top-right geometry=640,28,640x336
  screen 36/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,76,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=top-right geometry=640,60,640x304
  screen 37/58  1280x800, 2 pixels as expected (...), pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 38/58  1280x800, 2 pixels as expected (...), pointer to 0.5,0.205, drag to 0.25390625,0.205, held
          | EQUANTICOS_GUIDES x=0 y=none
  screen 39/58  1280x800, 2 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=1,180,640x400
  screen 40/58  1280x800, 1 pixels as expected (...), alt down
          | EQUANTICOS_MODIFIERS alt=down ctrl=up shift=up logo=up
  screen 41/58  pointer to 0.25078125,0.205, drag to 0.25390625,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=5,180,640x400
  screen 42/58  pointer to 0.25390625,0.205, alt up, drag to 0.5,0.205
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 43/58  pointer to 0.5,0.205, drag to 0.5,0.83
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,680,640x400
          | EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40
  screen 44/58  72x72 at 604,714 as images/desktop/golden/dock-tint.ppm, pointer to 0.5,0.83, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 45/58  pointer to 0.3023,0.205
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 46/58  308x260 at 354,177 as images/desktop/golden/window-menu.ppm, pointer to 0.3109375,0.28875
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=left
  screen 47/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 48/58  pointer to 0.05234375,0.055
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 49/58  pointer to 0.146875,0.1, left click
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=restore
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 50/58  meta_l down
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=down
  screen 51/58  left down
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 52/58  left up, down down
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 53/58  pointer to 0.28359375,0.205, down up, meta_l up, left click
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 54/58  1280x800, 2 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-minimised.ppm, pointer to 0.5,0.9375, left click
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_UNMINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 55/58  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.205, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x640
  screen 56/58  1280x800, 6 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-glass.ppm, pointer to 0.9999,0.5
  screen 57/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,180,640x400
  screen 58/58  1280x800, 14 pixels as expected (...), 64x64 at 289,550 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_SHOWN size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=740x640
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_SHOWN size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=540x640
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=690x430
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x304
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=1280x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | ...
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers clock=system desktop=click-received close=received maximise=restored gl=llvmpipe
  PASS
```

A verificação falha de forma explícita: se pedirmos que ache preto sob a seta, o mesmo teste para no
passo do ponteiro com `(642,406) is #ffffff, expected #000000`; com o rótulo desenhado em Bold em vez
de SemiBold, ele para no passo do rótulo com `748 of 8448 pixels differ`; e sem a Inter na imagem, ele
nomeia o passo de tela que nunca chegou, enquanto o compositor informa `font=none`. Sem a espera do compositor por um quadro desenhado, o passo
da janela GL para com `(512,320) is #acf27f, expected #1f6fd1`: o cliente desenhou o seu azul
(`drawn=#1f6fd1ff`), e a tela manteve a janela que estava embaixo dela. Com o título das barras em
Inter Medium em vez de SemiBold, o passo da janela GL para com `636 of 20544 pixels differ from
images/desktop/golden/bar-inactive.ppm`; com o controle de maximizar sem efeito, o boot falha com
`problems: maximise` e `maximise=none`. O primeiro duplo clique falhou do mesmo jeito: o libinput
aplicava debounce aos botões do tablet virtio e descartava o segundo clique sempre que o compositor
lia a entrada com atraso, até o tablet ser marcado como virtual. A sua primeira versão, no marco 5a,
flagrou a captura lendo o VGA padrão do q35 em vez do virtio-gpu; desde então, os boots de teste com
vídeo não têm VGA padrão.

Os cantos e as sombras falham de forma igualmente explícita. Com o conteúdo sem corte e todas as
sombras iguais à de e1, o último passo nomeia os pixels: `(309,380) is #0d2139, expected #0c1d31` ao
lado da janela, e `(320,579) is #80b85c, expected #0c1c31` no canto do conteúdo. Esse passo lê a tela enquanto o `boot-check` encerra o boot, e o forge de início só informava que o socket
do QEMU tinha sumido: agora uma verificação de tela informa o que estava errado na primeira captura e
também na última, que a essa altura é uma tela preta. Um shader que não compila faz o compositor parar
na hora (`shaders: Failed to compile Shader`), como aconteceu com a primeira sombra por causa de uma
palavra que o GLSL reserva, `cast`.

O redimensionamento também. Sem a âncora no commit, o arrasto do canto deixa a janela em `320,180` e
o passo que espera por `geometry=270,150,690x430` nunca roda; com alças em uma janela maximizada, o
passo na sua borda para com `(1273,400) is #ffffff, expected #80b85c`, o ponteiro ↔ onde deveria
estar a seta. De início essa verificação passava dos dois jeitos: o seu ponteiro parava 0,02 px antes
de onde a faixa estaria. O primeiro arrasto travou o compositor de vez: o fim do grab perguntou ao
ponteiro onde ele estava de dentro do próprio grab do ponteiro, e ficou esperando por si mesmo.

O snapping também. Com a prévia recuada em 8 px em vez de 6, o passo que segura o arrasto na borda
esquerda para com `(320,34) is #0f2540, expected #558fc8`, onde deveria estar a borda da prévia. A
sua primeira execução empacou depois do quarto: a janela foi informada como desencaixada enquanto
ainda aparecia no tamanho do quarto, então o passo que a esperava de volta em `320,180,640x400`
nunca rodou.

As bordas magnéticas também. Com a atração em 3 px em vez de 8, nenhuma guia aparece e o teste para
depois do arrasto até 5 px do lado. As primeiras execuções do passo do Alt também pararam: o
compositor via o Alt pressionado e solto depois do arrasto inteiro, embora o forge o tivesse enviado
antes. O teclado e o tablet são dois dispositivos, e um compositor que lê a entrada com atraso
processa os eventos enfileirados de um dispositivo e depois os do outro. Uma antecedência de 600 ms
funcionou por um tempo e voltou a perder a corrida quando o teste cresceu, então agora o teste
espera o próprio compositor informar que o Alt está pressionado antes de arrastar.

O snap assist e a borda compartilhada também. Com o pareamento desligado, o passo depois do arrasto
da borda compartilhada para com `(700,400) is #0d2139, expected #99d771`: o desktop, onde a janela
dma-buf deveria ter crescido. Com o cartão se abrindo sobre uma metade ocupada, o passo que encaixa
de novo a janela de software para com `(320,400) is #29353c, expected #acf27f`: o cartão, sobre a
janela dma-buf. A primeira execução empacou depois do arrasto: cada janela é informada como
desencaixada, na sua metade, antes de ser informada como redimensionada, e o passo esperava a linha
errada. Uma execução posterior parou com a janela dma-buf com 650 de largura: um tamanho pedido
enquanto o probe desenhava o anterior esperava o próximo evento para ser desenhado.

O vidro também. Com o seu blur reduzido a um desvio-padrão de 0,3, o passo que compara o dock e o
seu rótulo para com `711 of 21560 pixels differ from images/desktop/golden/dock-hover.ppm`: o
rótulo mostra nítidos os blocos que estão embaixo dele.

O seu tom também. Com a tinta mantida clara, o dock nunca passa para a tinta escura sobre a janela:
ele mantém a tinta clara e escurece o seu vidro com ink-950 em vez disso (`fill=#0b1020@0.40`), e o
teste para ali. As suas primeiras execuções encontraram dois defeitos. O corte arredondado de uma
janela com moldura era lido pela posição de um pixel no quadro, então no fundo do vidro, desenhado
fora da tela na origem da sua região, a janela embaixo do dock era cortada fora: o corte agora se
move com o lugar onde a janela é desenhada. E o passo da borda compartilhada empacava com a janela
no seu lado antigo: o configure enviado ao pressionar, que tira os estados tiled de uma janela
encaixada, recebia o ack depois do soltar, e o compositor largava ali a âncora do
redimensionamento; agora ele a mantém até o cliente dar o ack de todos os configures.

O dock também. Com o ponto de execução desenhado 1 px mais alto, o passo do dock para com
`48 of 14112 pixels differ from images/desktop/golden/dock.ppm (the first at 576,779: #606572 where the reference has #232838)`.
A sua primeira execução parou na janela maximizada com `(0,700) is #36485f, expected #0f2540`: a
borda de 1 px da janela, que a parte de baixo da tela antes escondia, agora aparece acima da reserva
do dock, e o passo a lê ali.

O menu da janela também. Com os contornos desenhados 8 px para dentro em vez de 4, o passo sobre o
bloco da metade esquerda para com
`(5,500) is #0f2540, expected #66a9ea; (634,650) is #0d2037, expected #66a9ea`: o desktop e a
janela, onde deveriam estar os lados do contorno. As suas primeiras execuções liam o lado direito do
contorno embaixo do próprio menu, depois embaixo da sombra do menu, um pouco mais escura: a
verificação o lê 150 px mais abaixo.

## Os marcadores do compositor

Em um boot de teste (`equanticos.test=1`), o compositor imprime uma linha por fato que o teste
verifica; fora dos testes, não imprime nada:

| Linha | Quando |
|---|---|
| `EQUANTICOS_GLASS surface=<top-bar\|dock\|dock-label> ink=<light\|dark> fill=<#rrggbb>@<alpha>` | um quadro que mostra a barra com outro tom está na tela |
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id> glass=<blur\|solid>` | o seu primeiro quadro está na tela; a sessão é a sessão do logind em que ele roda, e `glass` diz se as superfícies do shell ficam sobre vidro ou sobre o fallback sólido |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | com o seu primeiro quadro: o rótulo, a família que o sistema de fontes escolheu (`none` sem fontes) e onde ele está |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | um quadro que mostra uma janela nova está na tela; a geometria é a do conteúdo, a barra fica acima dele |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | um quadro que mostra a janela em um novo lugar está na tela, depois que um arrasto termina |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | um quadro que mostra a janela maximizada, no tamanho que o seu cliente desenhou, está na tela |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | o mesmo, de volta do estado maximizado |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | um quadro que mostra a janela em outro tamanho, no mesmo estado, está na tela |
| `EQUANTICOS_WINDOW_SNAPPED app_id=<id> target=<target> geometry=...` | um quadro que mostra a janela encaixada em uma metade ou em um quarto (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`), ou em outro, está na tela |
| `EQUANTICOS_WINDOW_UNSNAPPED app_id=<id> geometry=...` | um quadro que mostra a janela flutuando de novo está na tela |
| `EQUANTICOS_GUIDES x=<x\|none> y=<y\|none>` | um quadro que mostra as guias dos lados puxados de uma janela arrastada está na tela; cada valor é a coluna ou a linha em que a guia é desenhada |
| `EQUANTICOS_SNAP_PREVIEW target=<target> geometry=<x>,<y>,<w>x<h>` | um quadro que mostra a prévia de um alvo de snapping está na tela; a geometria é a do alvo, a da janela com moldura, com a sua barra |
| `EQUANTICOS_SNAP_ASSIST side=<left\|right> apps="<name>, <name>, ..."` | um quadro que mostra o cartão do snap assist para essa metade, oferecendo essas janelas, está na tela |
| `EQUANTICOS_SNAP_ASSIST closed` | um quadro sem o cartão está na tela |
| `EQUANTICOS_WINDOW_MENU app_id=<id> shown` | um quadro que mostra o menu da janela sobre essa janela está na tela |
| `EQUANTICOS_WINDOW_MENU app_id=<id> hover=<choice>` | um quadro que mostra essa opção acesa está na tela: `restore`, `left`, `right`, `top`, `bottom`, `fill`, `two`, `three`, `four`, `display` ou `centre` |
| `EQUANTICOS_WINDOW_MENU closed` | um quadro sem o menu está na tela |
| `EQUANTICOS_MODIFIERS alt=<down\|up> ctrl=<down\|up> shift=<down\|up> logo=<down\|up>` | os modificadores do teclado mudaram; é impressa quando o compositor lê a tecla, não em um vblank |
| `EQUANTICOS_WINDOW_MINIMISED app_id=<id> geometry=...` | um quadro sem a janela minimizada está na tela; a geometria é onde ela estava, e para onde volta |
| `EQUANTICOS_WINDOW_UNMINIMISED app_id=<id> geometry=...` | um quadro que mostra a janela de volta do dock está na tela |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | um quadro sem a janela está na tela |
| `EQUANTICOS_POINTER x=<x> y=<y>` | um quadro que mostra o ponteiro onde a entrada o moveu está na tela |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | um quadro que mostra a barra superior com o nome de outro app ou outro minuto está na tela; `app=""` quando nenhuma janela está ativa |
| `EQUANTICOS_DOCK apps="<name>, <name>, ..."` | um quadro que mostra o dock com outros apps está na tela; `apps=""` quando nenhum app está aberto |

Cada uma é impressa no vblank do quadro que a mostra, não quando o quadro é desenhado, então uma
captura tirada na linha mostra o que ela diz. Uma janela é comparada com o que foi impresso dela por
último, então uma linha sempre significa que a tela mudou. As mesmas linhas vão para
`/run/user/0/marks`, onde o `boot-check`, que não lê o console, encontra o que a tela já mostrou.
