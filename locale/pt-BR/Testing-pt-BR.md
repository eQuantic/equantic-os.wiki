# Testes

> 🌐 Esta página em: [English](Testing) · **Português** · [Español](Testing-es) · [Français](Testing-fr) · [Deutsch](Testing-de)

**A prova é um boot.** Uma mudança em uma receita, em uma imagem ou no forge está concluída quando
`./eqos test <image>` passa, não quando compila. Um teste dá boot na imagem no QEMU, sem interface
gráfica, e lê o seu console serial linha por linha. Ele só passa quando a própria imagem imprime o
seu marcador de sucesso e depois se desliga.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` executa um teste de uma imagem: `boot` para o teste de boot único, ou o nome de um cenário.

## O teste de boot único

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Campo | Significado |
|---|---|
| `pass` | o boot só passa quando este texto chega ao console |
| `fail` | qualquer um destes no console faz o boot falhar na hora |
| `timeout_secs` | quanto esperar por `pass` |
| `cmdline` | acrescentado à linha de comando do kernel nos boots de teste |
| `[[test.display]]` | passos que verificam a tela da imagem e conduzem o seu ponteiro ([abaixo](#verificando-a-tela)) |

Depois de `pass`, o QEMU precisa sair de forma limpa: a imagem se desliga sozinha. Um teste que
atinge o seu marcador mas deixa o QEMU rodando, ou sai com um erro, falha. Toda linha do console é
gravada em `out/images/<image>/boot.log`.

Uma imagem de disco dá boot com `-snapshot`, para que o disco continue como foi construído, e recebe
a linha de comando extra por SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), porque a sua linha de
comando está selada dentro da UKI.

## boot-check

`equanticos.test=1` na linha de comando é o que transforma um boot em um boot de teste. Nas imagens
com systemd, o `equanticos-boot-check.service` executa `/usr/lib/equanticos/boot-check` quando o
boot termina. Ele espera por `systemctl is-system-running --wait`, coleta fatos, imprime uma linha e,
em um boot de teste, desliga a máquina:

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot bus=active logind=active activatable=yes net=10.0.2.15/24
```

ou, quando o estado não é `running` ou algum fato está errado:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

precedida de cada unit que falhou e das últimas linhas do seu journal, para que uma falha possa ser
corrigida sem rodar de novo: um teste para de ler o console na linha do veredito, e o que viesse
depois dela não chegaria ao log do teste.

Toda imagem com systemd informa o seu barramento do sistema e o logind (`bus=active logind=active`),
e se o barramento conhece os serviços que pode iniciar sob demanda (`activatable=yes`); um boot em que
falta qualquer um dos três falha. O que mais ele verifica depende de arquivos que
o overlay da imagem coloca em `/etc/equanticos/`:

| Arquivo | Verifica |
|---|---|
| `expect-disk` | `/usr` é erofs, montado a partir de um slot usr; `/` é ext4; o systemd-boot deu boot nele (a sua variável EFI `LoaderInfo`) |
| `expect-network` | o DHCP deu um endereço IPv4 em até 30 segundos |
| `expect-desktop` | em um boot de teste, o compositor roda em uma sessão do logind no seat0 e no VT 1, do tipo `wayland` e ativa, cujo barramento de usuário responde; três clientes de teste mostraram as suas janelas, o cliente GL recebeu o clique do teste, o relógio da barra superior mostrou a hora do sistema, o cliente dma-buf recebeu o pedido de fechar que a sua moldura enviou, e o de software foi maximizado e restaurado, os dois últimos esperados por até três minutos cada enquanto os passos de tela rodam ([Gráficos](Graphics-pt-BR#a-prova)) |

Um novo tipo de fato segue o mesmo caminho: um arquivo que diz que a imagem o espera, uma verificação
no `boot-check` e uma palavra em `problems` quando falha.

## Verificando a tela

Uma linha de console dizendo "eu desenhei" não prova nada sobre a tela. Os passos `[[test.display]]`
leem a tela de volta a partir do dispositivo de vídeo do QEMU, verificam os seus pixels e conduzem o
ponteiro do guest:

```toml
[[test.display]]
wait = "EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client"
pixels = [
    { at = [0.05, 0.05], rgb = "#0f2540" },  # the desktop
    { at = [0.30, 0.30], rgb = "#80b85c" },  # the window
]
pointer = [0.5, 0.5]

[[test.display]]
wait = "EQUANTICOS_POINTER"
pixels = [{ at = [0.5, 0.5], offset = [2, 6], rgb = "#ffffff" }]  # inside the arrow
click = "left"

[[test.display]]
wait = "EQUANTICOS_CLIENT_CLICK button=272"
```

| Campo | Significado |
|---|---|
| `wait` | o passo roda quando este texto chega ao console |
| `pixels` | cada pixel precisa estar dentro de `tolerance` da sua cor em todos os canais |
| `at`, `offset` | onde: frações da tela, mais um número fixo de pixels para algo de tamanho fixo desenhado ali |
| `tolerance` | por canal, 8 por padrão |
| `golden` | `{ at = [x, y], size = [w, h], file = "<path>" }`: a região nesse pixel, com esse tamanho, precisa coincidir com o arquivo PPM (relativo à raiz do repositório) dentro de `tolerance`; com `FORGE_UPDATE_GOLDENS=1` a região é escrita no arquivo em vez disso |
| `pointer` | depois da verificação, move o ponteiro para cá, como frações da tela |
| `click` | depois da verificação e do movimento, pressiona e solta `left`, `right` ou `middle` |
| `clicks` | quantas vezes clicar, 1 por padrão: 2 é um clique duplo |
| `drag_to` | depois do movimento, pressiona o botão esquerdo, move o ponteiro até este ponto (frações da tela) em dez passos e o solta; o arrasto começa em `pointer` |
| `hold` | com `drag_to`, mantém o botão pressionado no fim do arrasto, para que os passos seguintes leiam a tela enquanto ele está pressionado |
| `release` | depois da verificação e do movimento do passo, solta o botão que um `hold` manteve pressionado; um passo recusa um arrasto ou um clique enquanto ele está pressionado |
| `keys_up` | depois da verificação, do movimento e de soltar o botão, solta estas teclas, pelos nomes do QEMU (`alt`, `shift`, `ctrl`, `esc`), que um passo anterior pressionou; recusado para uma tecla que não está pressionada |
| `keys_down` | em seguida, pressiona estas teclas, antes do arrasto ou do clique do passo, e as mantém pressionadas até o `keys_up` de um passo posterior; recusado para uma tecla já pressionada. O passo seguinte pode esperar que o guest as informe antes de arrastar: um compositor que lê a entrada com atraso pode pegar os eventos do teclado depois dos do tablet |

Com passos, o QEMU dá boot com um vídeo virtio-gpu (e sem o VGA padrão, que de outro modo seria a
tela lida), um teclado e um tablet virtio e um socket QMP. Os passos rodam em ordem, cada um na sua
própria linha do console: o forge tira um `screendump` e verifica os pixels, tentando de novo por
alguns segundos, já que o host pode mostrar um quadro atrasado, depois envia o ponteiro e o botão pelo
`input-send-event` do QMP. Um clique é mantido por 50 ms, e os dois cliques de um clique duplo ficam a
150 ms um do outro, como uma mão os enviaria. O teste falha se um pixel estiver errado, nomeando o
pixel e o que foi encontrado, ou se a linha de um passo nunca chegou. Quando a primeira captura e a
última discordam sobre o que está errado, as duas são nomeadas: o guest pode terminar o boot e
desligar enquanto um passo espera, e a última captura então é preta, ou nem pode ser tirada. A última
captura de tela fica em `out/images/<image>/screen.ppm`.

Cada passo de tela também deixa a sua própria imagem, em `out/images/<image>/screens/`, numeradas em
ordem: a tela como o passo a encontrou, antes de o ponteiro se mover, com cada pixel lido circulado e a
região de cada imagem de referência emoldurada, em verde onde a verificação passou e em vermelho onde
não passou. Um passo que falha guarda a captura em que a sua verificação falhou primeiro.
`screens/index.html` percorre os passos: o marcador de cada um, o que fez ou por que falhou, o que cada
verificação esperava e encontrou, e a sua imagem. Ele é reescrito depois de cada passo, então um teste
que para no meio o deixa completo até ali, e o forge diz onde ele está no fim do teste
(`screens out/images/desktop/screens/index.html`). As imagens são PNG, de algumas dezenas de kilobytes
cada.

O passo do teste do desktop que deixa o ponteiro na lateral de uma janela, com a lateral acesa, o
ponteiro ↔ e os três pixels que ele lê:

![O passo de tela 16 do teste do desktop, com as três verificações circuladas em verde](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-passed.png)

O quinto passo do mesmo teste com a cor do desktop esperada errada de propósito: o pixel lido em 64,40
está circulado em vermelho e os outros em verde, e a imagem de referência da barra inativa, à qual o
passo nunca chegou, não é marcada:

![O passo de tela 5 do teste do desktop falhando, com o pixel errado circulado em vermelho](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-failed.png)

Uma imagem de referência (`golden`) guarda o que uma verificação de pixels não consegue: que a tela
mostra um dado texto, em uma dada fonte e tamanho. Ela é a saída do próprio compositor, escrita uma
vez com `FORGE_UPDATE_GOLDENS=1 ./eqos test <image>`, olhada e commitada ao lado da imagem
(`images/desktop/golden/`). Uma falha nomeia quantos pixels diferem e o primeiro deles. Reescreva o
arquivo só quando a mudança o pede: a referência é a prova de que mais nada se moveu.

Quem diz quando olhar é o guest. O compositor imprime os seus marcadores no vblank do quadro que mostra
o que eles dizem ([Gráficos](Graphics-pt-BR#os-marcadores-do-compositor)), então a captura tirada na
linha o mostra.

## Experimentando o desktop por VNC

`./eqos run desktop --display` ([Comandos](Commands-pt-BR#run)) é como uma pessoa experimenta o
desktop, e `scripts/check-desktop-over-vnc.py` dá boot nele do mesmo jeito e o verifica a partir do
host. Ele executa esse comando em um terminal próprio e lê o endereço e a senha que o forge imprime;
depois, como um cliente VNC no host:

1. exige que o servidor recuse uma senha errada e não ofereça nenhuma outra autenticação, que a porta
   esteja fechada no endereço externo do host, e que `./eqos screen --url` dê o endereço e a senha que
   o forge imprimiu;
2. espera até que a tela mostre a sessão como ela começa fora de um boot de teste: o vidro da barra
   superior, a janela do probe de software, a janela do probe dma-buf por cima dela e um ponto de
   execução sob cada um dos dois blocos do dock;
3. arrasta a janela dma-buf pela sua barra até a borda esquerda e a mantém ali até aparecer a prévia
   da metade esquerda, como uma pessoa espera por ela, e então a solta: a janela preenche a metade
   esquerda e o snap assist escurece a direita;
4. pressiona Esc: a metade direita deixa de estar escurecida.

Depois, ele digita `systemctl poweroff` no console e exige que o `./eqos` saia com status 0. Uma
verificação que nunca é satisfeita falha com a cor que leu em cada ponto errado e com a captura de
tela. Todas as capturas de tela e o log do console ficam em `out/images/desktop/vnc/`.

```bash
scripts/check-desktop-over-vnc.py
```

Ele precisa de Docker, Python 3 e `openssl`: a autenticação por senha do VNC cifra o desafio do
servidor com DES, que o Python não tem. O CI roda só o seu `--self-test`, que verifica essa cifragem
contra o exemplo da FIPS 81; rodar o boot cabe ao autor quando `run`, `./eqos` ou a sessão do desktop
mudam.

## Cenários

Uma imagem de disco também pode ter `[[scenario]]`s: vários boots em uma execução do QEMU, com o guest
reiniciando a si mesmo, cada cenário com `steps` ordenados que precisam todos chegar ao console em
ordem. Eles testam atualizações e rollbacks, e [Atualizações e rollback](Updates-pt-BR#os-cenários) os descreve.

## Quando um teste falha

O forge imprime a linha que o fez falhar, ou o passo que esperava quando deu timeout, e o caminho do
log. Ler o log de baixo para cima costuma bastar: o `boot-check` imprime as units que falharam com as
suas próprias palavras.
