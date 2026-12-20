# Changelog

> 🌐 Esta página em: [English](Changelog) · **Português** · [Español](Changelog-es) · [Français](Changelog-fr) · [Deutsch](Changelog-de)

Todos os marcos do eQuanticOS, do mais novo ao mais antigo: o que cada um trouxe e onde ler o resto.
Ainda não há releases numeradas; cada marco é um commit na `main`, e o seu teste é o que o prova. O que
vem a seguir está no [Roadmap](Roadmap-pt-BR).

## Marco 8l: o menu da janela

*20 de dezembro de 2026* · [`f177ae4`](https://github.com/eQuantic/equantic-os/commit/f177ae4)

Pousar o ponteiro no controle de maximizar de uma janela abre o menu da janela, como o macOS faz a
partir do mesmo botão e como o board 20 o desenha: sobre vidro Thick, "Return to previous size"
quando a janela já foi posicionada, as quatro metades, depois preencher, lado a lado, três e quatro,
que posicionam as janelas logo atrás dela na sua ordem de empilhamento, e então "Move to display" e
"Centre". Sobre uma opção, cada janela que ela posiciona aparece contornada onde vai parar, e o
rodapé nomeia as teclas dela, que também funcionam sem o menu: o Super com as setas, o Alt para as
metades de cima e de baixo, o Alt e um dígito para os arranjos, C para centralizar e Z para o menu.
Um clique no controle continua maximizando. O teste do desktop abre o menu, o compara com uma imagem
de referência, encaixa a janela à esquerda a partir dele e a traz de volta, e depois faz o mesmo com
Super ← e Super ↓. Veja [Gráficos](Graphics-pt-BR#o-menu-da-janela).

## Marco 8k: o tom adaptativo do vidro

*20 de dezembro de 2026* · [`6dc5ecc`](https://github.com/eQuantic/equantic-os/commit/6dc5ecc)

O tom das barras acompanha o que está atrás delas, como a Apple adapta o vidro das barras de
ferramentas e como o board 07 o desenha: no máximo quatro vezes por segundo, o compositor lê de volta
o fundo borrado embaixo da barra superior, do dock e do seu rótulo, e a tinta deles fica escura sobre
conteúdo claro e clara sobre conteúdo escuro, com uma histerese de 0,1 para que ela nunca pisque. O
preenchimento embaixo dela é o mínimo que mantém a tinta a 4,5 : 1 no pior pixel, e o símbolo da
barra superior fica colorido sob tinta escura. O teste do desktop arrasta uma janela para baixo do
dock e lê o dock passar para a tinta escura. No caminho, dois defeitos foram corrigidos: o fundo do
vidro cortava as janelas com moldura no lugar errado, e um redimensionamento podia esquecer a sua
âncora quando o cliente dava o ack de um configure com atraso. Veja
[Gráficos](Graphics-pt-BR#tom-adaptativo).

## Marco 8j: o vidro

*20 de dezembro de 2026* · [`819dd8f`](https://github.com/eQuantic/equantic-os/commit/819dd8f)

Os controles do shell ficam sobre vidro: a barra superior, o dock e o seu rótulo, e o cartão do snap
assist borram e saturam o que está atrás deles, sob o seu preenchimento e um friso de 1 px, nos
materiais do design system, Thin para o dock e Regular para a barra superior. O Smithay 0.7 não deixa
nenhum elemento ler o que está atrás dele, então cada fundo é desenhado de novo fora da tela por um
damage tracker só seu, e borrado de novo só quando algo atrás dele mudou: reduzido à metade três
vezes e borrado por uma gaussiana a um oitavo do seu tamanho. Onde os shaders do blur não compilam,
as superfícies continuam no fallback sólido do design. O teste do desktop lê o vidro da barra
superior sobre o desktop na cor do seu modelo, e o dock borrando a borda de uma janela maximizada.
Veja [Gráficos](Graphics-pt-BR#o-vidro).

## Marco 8i: snap assist e bordas compartilhadas

*20 de dezembro de 2026* · [`c572e26`](https://github.com/eQuantic/equantic-os/commit/c572e26)

Depois que uma janela é encaixada em uma metade, o snap assist escurece a metade que ficou livre e
oferece as outras janelas em um cartão de vidro, como desenha o board 10 do canvas de design: um
clique em uma delas preenche essa metade com ela, e "Not now", o Esc ou pressionar o botão fora dele
fecham o cartão. Um lado que duas janelas compartilham redimensiona as duas, e a linha para onde
qualquer uma delas atinge o seu menor tamanho. O probe dma-buf desenha em cada tamanho que o
compositor pede, então o teste do desktop coloca duas janelas lado a lado pelo cartão e arrasta a
borda que elas compartilham. Os passos de teste agora pressionam e soltam teclas em passos separados
(`keys_down`, `keys_up`), e o compositor informa os modificadores do teclado, então o teste espera o
Alt ser visto antes de arrastar. Veja [Gráficos](Graphics-pt-BR#snap-assist-e-bordas-compartilhadas).

## Marco 8h: bordas magnéticas, e o Alt para arrastar livremente

*19 de dezembro de 2026* · [`4e09aa3`](https://github.com/eQuantic/equantic-os/commit/4e09aa3)

Enquanto nenhum alvo de snapping está sob o ponteiro, os lados de uma janela arrastada são puxados
para as linhas próximas deles, como desenha o board 10 do canvas de design: a até 8 px dos lados da
área útil ou dos lados de uma janela no mesmo nível que ela, prevalecendo o lado mais próximo. A
linha que um lado tomou aparece como uma guia, 1 px de accent-300 com um brilho, acima de todas as
janelas. Com o Alt pressionado, a janela arrastada não é puxada nem encaixada. Um passo de teste
pode segurar teclas durante o seu arrasto (`keys`), 600 ms antes dele, para que um compositor que lê
a entrada com atraso ainda as veja primeiro, e o teste do desktop puxa uma janela contra o lado
esquerdo, lê a sua guia e a arrasta para longe com o Alt pressionado. Veja
[Gráficos](Graphics-pt-BR#snapping).

## Marco 8g: snapping nas bordas da tela

*19 de dezembro de 2026* · [`7562d48`](https://github.com/eQuantic/equantic-os/commit/7562d48)

Uma janela arrastada pela sua barra se encaixa nas bordas da tela, como o board 10 do canvas de design
a desenha: a borda de cima a maximiza, um lado faz com que ela preencha essa metade da área útil, e um
lado a até 72 px do topo ou da base da área útil, esse quarto. Quem decide é o ponteiro, e um alvo é
armado depois de 150 ms, quando um contorno de vidro o mostra sob a janela. O cliente recebe o tamanho
do alvo e os estados `tiled` dos lados que ele toca. Arrastada 3 px, uma janela encaixada ou
maximizada sai de volta no seu próprio tamanho sob o ponteiro. Um passo de teste agora pode segurar um
arrasto (`hold`, `release`), e o teste do desktop lê as duas prévias, encaixa a janela na metade
esquerda e no quarto superior direito, e a arrasta de volta para fora. Veja
[Gráficos](Graphics-pt-BR#snapping).

## Marco 8f: o dock

*16 de dezembro de 2026* · [`ea9e729`](https://github.com/eQuantic/equantic-os/commit/ea9e729)

O compositor desenha o dock do board 07 do canvas de design ao longo da parte de baixo da tela, acima
de todas as janelas: um bloco por app aberto, agrupado por app_id na ordem em que os apps abriram, com
a primeira letra do nome do app até os apps trazerem ícones, e um ponto de execução. O bloco sob o
ponteiro sobe com o seu nome acima dele, e um clique leva para a frente a janela do app que está mais
acima, minimizada ou não. O controle de minimizar da barra de título funciona: uma janela minimizada
sai da tela e o seu bloco a traz de volta, e o teclado vai para a janela que fica então no topo. A
área útil termina 14 px acima do dock, como o board 09 desenha uma janela maximizada. O teste do
desktop lê o dock, alterna entre dois apps por ele, e minimiza uma janela e a traz de volta. Veja
[Gráficos](Graphics-pt-BR#o-dock).

## Marco 8e: redimensionamento pelas bordas

*16 de dezembro de 2026* · [`e03da10`](https://github.com/eQuantic/equantic-os/commit/e03da10)

Uma janela com moldura é redimensionada pelas suas alças, como o board 10 do canvas de design as
desenha: uma faixa de 8 px em cada lado, 6 px por fora da moldura e 2 px por dentro, e um L de 16 px
em cada canto, que prevalece onde os lados se encontram e abrange o canto cortado. A alça sob o
ponteiro se acende em accent-300 ao longo da moldura, e o ponteiro vira a seta de duas pontas da sua
direção. Um arrasto configura o cliente com o estado `resizing` do xdg-shell uma vez por lote de
entrada, dentro dos seus limites e de um piso de 160x80, e mantém no lugar os lados não arrastados à
medida que o cliente faz o commit de cada tamanho; um cliente que desenha a sua própria moldura pode
iniciar o mesmo arrasto. O teste do desktop acende um lado, arrasta-o para fora e de volta, arrasta
um canto para fora e de volta, e não encontra alças em uma janela maximizada. Veja
[Gráficos](Graphics-pt-BR#redimensionamento).

## Marco 8d: cantos e sombras

*15 de dezembro de 2026* · [`bda602c`](https://github.com/eQuantic/equantic-os/commit/bda602c)

Uma janela com moldura tem cantos de 12 px em toda a volta, o raio da barra compacta: o compositor
corta as superfícies do cliente na curva com um shader de textura no lugar do shader padrão do
Smithay, trabalhando nos próprios pixels da moldura, e desenha a borda como um anel que acompanha a
curva. Cada janela projeta a sombra do design, e2 quando está ativa e e1 quando não está, que só
aparece do lado de fora da sua forma; uma janela maximizada tem cantos retos e nenhuma sombra. O
ponteiro só alcança uma janela sobre a sua forma. O shader da sombra é exato ao longo das bordas e só
amostra o que os cantos cortam, e o eqos-chrome roda o mesmo modelo na CPU, mantido fiel à matemática
pelos seus testes; o teste do desktop lê os cantos e a sombra na tela nos valores desse modelo, e um
clique em um canto cortado precisa chegar ao desktop. Veja [Gráficos](Graphics-pt-BR#cantos-e-sombras).

## Marco 8c: a barra superior

*15 de dezembro de 2026* · [`9b7a950`](https://github.com/eQuantic/equantic-os/commit/9b7a950)

O compositor desenha a barra superior do design eQuantic Glass no topo da tela: o símbolo do
eQuantic, o nome do app ativo, tirado da sua desktop entry ou, na falta dela, do título da janela, e o
relógio no fuso horário do sistema, acordado a cada virada de minuto e quando o relógio é ajustado. As
janelas são posicionadas, maximizadas e arrastadas na área abaixo dela. A barra é desenhada no
compositor, como o GNOME Shell desenha a sua, e é sólida até o vidro chegar. O eqos-chrome aprendeu a
preencher paths vetoriais, e desenha o símbolo a partir do próprio SVG do canvas de design. O teste do
desktop compara a parte esquerda da barra com uma imagem de referência e exige que o relógio mostre a
hora do sistema. Este é o primeiro design que abriu com uma seção Prior art, como o projeto agora
pede. Veja [Gráficos](Graphics-pt-BR#a-barra-superior).

## Marco 8b: sessões pelo logind

*15 de dezembro de 2026* · [`b934e04`](https://github.com/eQuantic/equantic-os/commit/b934e04)

Toda imagem com systemd tem um barramento de sistema D-Bus, rodado pelo dbus-broker, e o logind nele;
o relatório do boot nomeia os dois, e um boot sem eles falha. O compositor roda em uma sessão do
logind do tipo `wayland` no seat0 e no VT 1: a sua unit abre a sessão por um serviço PAM próprio, o
`pam_systemd` do Linux-PAM a registra, e o libseat, agora construído só com o backend do logind, pega
os dispositivos de vídeo e de entrada do logind. O teste do desktop lê a sessão de volta a partir do
logind e exige que o barramento de usuário da sessão responda. O Linux-PAM é construído sem o
`pam_unix`, já que ninguém faz login com senha ainda, e o seu build precisa da libcrypt, que o
libxcrypt fornece agora que a glibc não a traz mais; o expat vem com o barramento. Os boots da imagem
de disco são abençoados pela verificação de saúde do próprio systemd,
`systemd-boot-check-no-failures`, que precisava do barramento, no lugar do script que fazia as vezes
dela. Veja [Gráficos](Graphics-pt-BR#o-compositor) e [Atualizações](Updates-pt-BR#contagem-de-boots).

## Marco 8a: molduras das janelas

*14 de dezembro de 2026* · [`cfd2bb3`](https://github.com/eQuantic/equantic-os/commit/cfd2bb3)

As janelas ganham a moldura do sistema: a barra de título compacta do design eQuantic Glass, desenhada
pelo compositor para todo cliente que a pede pelo xdg-decoration. O título fica em Inter, centralizado
na janela, e fechar, minimizar e maximizar ficam à esquerda, coloridos na janela ativa e neutros nas
outras. Arrastar a barra move a janela, fechar pede ao cliente que feche, e maximizar ou um clique
duplo preenche a tela e restaura a janela; minimizar espera pelo dock. A moldura é desenhada por um
crate novo, o `eqos-chrome`, cujos testes rodam na máquina de build. O teste do desktop compara uma
barra ativa e uma inativa com imagens de referência, arrasta, fecha, maximiza e restaura janelas, e
exige que cada cliente diga o que recebeu; os passos de tela do forge aprenderam a arrastar e a dar
clique duplo. O primeiro clique duplo achou que o libinput fazia debounce dos botões do tablet virtual
do QEMU e perdia o segundo clique sempre que o compositor lia a entrada com atraso; o tablet agora é
marcado como virtual, como o do spice. Veja [Gráficos](Graphics-pt-BR#molduras-das-janelas).

## Marco 7b: llvmpipe

*14 de dezembro de 2026* · [`e0300be`](https://github.com/eQuantic/equantic-os/commit/e0300be)

O Mesa desenha com llvmpipe no lugar do softpipe: os shaders são compilados para código x86_64 com o
LLVM 23, construído a partir do código-fonte como uma biblioteca compartilhada só com o alvo X86, e o
desenho é distribuído por todos os núcleos. O compositor informa `renderer=gles:llvmpipe` no QEMU e o
cliente GL desenha com ele também. O build cruzado do LLVM precisa de ferramentas que rodam na máquina
de build, então uma nova receita `llvm-native` as constrói, com um `llvm-config` que descreve o LLVM
x86_64 para o build do Mesa; o forge agora dá aos projetos CMake um arquivo de toolchain, e se recusa a
montar uma imagem que contenha código de outra máquina. O primeiro boot com llvmpipe achou um defeito
no compositor: ele enfileirava quadros sem esperar que fossem desenhados quando o KMS não consegue
esperar por si mesmo, o que o desenho síncrono do softpipe escondia; agora ele espera. Veja
[Gráficos](Graphics-pt-BR#o-compositor).

## Marco 7a: texto no desktop

*13 de dezembro de 2026* · [`bb5a8ef`](https://github.com/eQuantic/equantic-os/commit/bb5a8ef)

O compositor desenha texto, com cosmic-text em Rust, a partir das fontes em `/usr/share/fonts`, e a
imagem do desktop traz a Inter, a fonte que o design system nomeia para a interface. O seu primeiro
texto é um rótulo, "eQuanticOS" em Inter SemiBold, no canto inferior esquerdo do desktop, atrás de
todas as janelas. O teste do desktop exige que o sistema de fontes tenha escolhido a Inter e compara a
região do rótulo com uma imagem de referência, então outra string, tamanho, peso ou fonte o faz
falhar; um passo de tela agora pode nomear um `golden`. Um sistema sem nenhuma fonte não derruba mais o
compositor. Em um git worktree, o `./eqos` constrói no `out/` do checkout principal. Veja
[Gráficos](Graphics-pt-BR#texto).

## Marco 6b: clientes no caminho da GPU

*13 de dezembro de 2026* · [`017873b`](https://github.com/eQuantic/equantic-os/commit/017873b)

Os clientes podem desenhar com EGL e OpenGL ES nas suas próprias janelas, pela plataforma Wayland do
Mesa sobre o libwayland 1.26, e entregar dma-bufs, que o compositor importa para o OpenGL ES pelo
linux-dmabuf. O teste `desktop` agora empilha três janelas: uma wl_shm, uma dma-buf de um cliente que
aloca o seu próprio buffer no dispositivo de vídeo, e uma desenhada com OpenGL ES, e lê as três de
volta a partir da tela antes de o clique ir para o cliente GL. O compositor informa o tipo de buffer
que cada janela enviou. Receitas novas: libffi, wayland, wayland-protocols e `eqos-probes`; o toolbox
constrói o seu próprio `wayland-scanner`. O forge agora verifica os scripts de shell dos overlays com
`sh -n`, depois que um `boot-check` quebrado custou a um teste o timeout inteiro. Veja
[Gráficos](Graphics-pt-BR#clientes).

## Marco 6a: desenhando com OpenGL ES

*13 de dezembro de 2026* · [`ae50e3d`](https://github.com/eQuantic/equantic-os/commit/ae50e3d)

O compositor desenha com OpenGL ES pelo Mesa 26.3.2: o GBM aloca os buffers que o vídeo exibe, o EGL
e o `GlesRenderer` do Smithay desenham neles, e o `DrmCompositor` do Smithay os exibe por flip. O
Mesa é construído só com softpipe, então no virtio-gpu do QEMU o GBM recorre ao `kms_swrast` e o mesmo
caminho roda em todos os testes. O compositor informa o seu renderer, e o teste `desktop` exige
`renderer=gles:` antes de ler de volta a janela, o ponteiro e o clique como antes; as cores saem
exatas. O `gcc-runtime` agora também traz o `libstdc++`, e o pixman saiu junto com o renderer por
software. Veja [Gráficos](Graphics-pt-BR).

## Marco 5b: o nosso compositor

*13 de dezembro de 2026* · [`07341ba`](https://github.com/eQuantic/equantic-os/commit/07341ba)

O `eqos-compositor`, o compositor Wayland próprio do eQuanticOS, em Rust sobre o Smithay, controla o
vídeo por KMS e desenha por software (pixman em dumb buffers, ainda sem Mesa), com entrada pelo
libinput, mapas de teclado pelo xkbcommon e dispositivos pelo libseat. Ele mostra as janelas
centralizadas, acompanha o ponteiro e dá o teclado à janela clicada. O teste `desktop` o conduz como
uma pessoa: um cliente Wayland mostra uma janela, o forge a lê de volta a partir da tela, move o
ponteiro pelo tablet do QEMU e lê a seta de volta, depois clica, e o clique precisa chegar ao cliente.
Receitas novas: pixman, libevdev, mtdev, libinput, libxkbcommon, xkeyboard-config, seatd e
`eqos-desktop`, a primeira construída a partir deste repositório (`local`) e a primeira em Rust. O
`kms-probe` deu lugar ao compositor. Veja [Gráficos](Graphics-pt-BR) e
[Testes](Testing-pt-BR#verificando-a-tela).

## Marco 5a: pixels na tela

*13 de dezembro de 2026* · [`3a22b3a`](https://github.com/eQuantic/equantic-os/commit/3a22b3a)

O kernel controla o vídeo por modesetting, com DRM e virtio-gpu, e a libdrm 2.4.134 é construída. O
`kms-probe` define o modo preferido do vídeo e pinta quatro quadrantes, e o teste da nova imagem
`desktop` lê a tela de volta do QEMU por QMP e falha a menos que cada quadrante mostre a sua cor. A
primeira execução dele flagrou a captura lendo o VGA padrão do q35 em vez do virtio-gpu. Veja
[Gráficos](Graphics-pt-BR) e [Testes](Testing-pt-BR#verificando-a-tela).

## Marco 4: atualizações assinadas por HTTPS

*13 de dezembro de 2026* · [`810c577`](https://github.com/eQuantic/equantic-os/commit/810c577)

O systemd-sysupdate baixa releases por HTTPS e não instala nada a menos que o manifesto `SHA256SUMS`
traga uma assinatura válida da chave de release e todos os arquivos conferam com ele. O sistema ganha
networkd com DHCP, resolved sem DNS de fallback embutido, GnuPG 2.5.24 e as suas cinco bibliotecas, e o
conjunto de CAs da Mozilla em `/usr`. O forge cria as chaves de desenvolvimento e a CA de teste, assina
manifestos e executa os cenários contra um servidor HTTPS real, entregando ao guest a sua URL e a CA
como credenciais do systemd por SMBIOS. Novos cenários: `untrusted-signature` e `corrupt-download`.
Veja [Atualizações e rollback](Updates-pt-BR) e [Rede e confiança](NetworkAndTrust-pt-BR).

## Marco 3b: atualizações A/B atômicas com rollback automático

*13 de dezembro de 2026* · [`555e892`](https://github.com/eQuantic/equantic-os/commit/555e892)

O systemd-sysupdate instala uma nova versão no slot `/usr` livre e a sua UKI com três tentativas. Uma
versão que dá boot limpo é abençoada e mantida; uma que falha três vezes é abandonada, e o
systemd-boot volta para a versão anterior. O `equanticos-health-check` decide o que significa limpo sem
D-Bus, e um preset `disable *` final impede o systemd de habilitar units que ninguém escolheu. Os
primeiros cenários: `update` e `rollback`. Veja [Atualizações e rollback](Updates-pt-BR#contagem-de-boots).

## Marco 3a: um disco GPT por UEFI

*13 de dezembro de 2026* · [`082b311`](https://github.com/eQuantic/equantic-os/commit/082b311)

A imagem `disk`: um disco GPT feito pelo systemd-repart, com uma ESP, dois slots `/usr` (erofs,
somente leitura) e uma raiz ext4. Ela dá boot por OVMF, systemd-boot e uma UKI construída pelo `ukify`
do nosso systemd, com um initrd do systemd que monta `/usr` a partir do slot que a UKI nomeia. Veja
[Processo de boot](BootProcess-pt-BR) e [Layout de disco](DiskLayout-pt-BR).

## Marco 2: systemd como PID 1

*13 de dezembro de 2026* · [`8425336`](https://github.com/eQuantic/equantic-os/commit/8425336)

O systemd 262 dá boot limpo na imagem `base`, com as bibliotecas do util-linux por baixo. O
`boot-check` espera por `systemctl is-system-running --wait` e informa `running` ou cada unit que
falhou com o seu journal. Veja [Testes](Testing-pt-BR#boot-check).

## Marco 1: uma base inicializável construída a partir do código-fonte

*11 de dezembro de 2026* · [`2f5d8df`](https://github.com/eQuantic/equantic-os/commit/2f5d8df)

O forge, a toolbox e as primeiras receitas: Linux 7.3.8, glibc 2.44 e busybox, compilados de forma
cruzada de um host arm64 para x86_64 e com boot no QEMU pela imagem `minimal`, cujo teste passa no
marcador que o seu `/init` imprime. Toda fonte fixada por sha256, `/usr` mesclado imposto. Veja
[Primeiros passos](GettingStarted-pt-BR) e [Receitas](Recipes-pt-BR).
