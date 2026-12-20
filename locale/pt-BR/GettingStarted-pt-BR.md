# Primeiros passos

> 🌐 Esta página em: [English](GettingStarted) · **Português** · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

## Do que você precisa

- **Docker.** Todo o resto (os compiladores cruzados, o Rust, o meson, o QEMU, o firmware UEFI)
  roda dentro do contêiner de build, a [toolbox](Toolbox-pt-BR).
- Cerca de **20 GB** livres para downloads, pacotes e imagens, e uma máquina com pelo menos 16 GB de
  memória: os builds rodam em um tmpfs de 12 GB dentro do contêiner.

O host pode ser um Mac com Apple Silicon. A toolbox roda nativamente na arquitetura do host e
compila de forma cruzada para x86_64, o que é muito mais rápido do que emular x86_64.

## Obtenha o código-fonte

```bash
git clone git@github.com:eQuantic/equantic-os.git
```

```bash
cd equantic-os
```

## O primeiro build

```bash
./eqos test minimal
```

A primeira execução constrói a imagem da toolbox e depois todos os componentes de que a imagem
`minimal` precisa: o kernel Linux, a glibc e o busybox. Isso demora na primeira vez (o kernel e a
glibc são a maior parte). Em seguida, o forge os empacota em um initramfs, dá boot nele no QEMU e
observa o console serial:

```
  test    equanticos.test=1
          | EQUANTICOS_BOOT_OK ...
  step 1/1  EQUANTICOS_BOOT_OK ...
  PASS
```

`PASS` significa que a imagem imprimiu o seu marcador de sucesso e depois se desligou sozinha. Qualquer
outra coisa (um kernel panic, um marcador de falha, um timeout) faz o comando falhar com a linha que
causou a falha.

Uma segunda execução leva segundos: um componente só é reconstruído quando a sua receita ou algo de
que ele depende muda ([como isso é decidido](Recipes-pt-BR#a-chave-de-build)).

## As outras imagens

| Imagem | O que dá boot | Primeira execução |
|---|---|---|
| `minimal` | um shell script do busybox como PID 1, a partir de um initramfs | kernel, glibc, busybox |
| `base` | systemd como PID 1, a partir de um initramfs | adiciona util-linux, systemd e dbus-broker |
| `disk` | um disco GPT por UEFI, com slots A/B de `/usr`, e depois os cenários de atualização | adiciona TLS, curl, GnuPG; cerca de 5 minutos de boots |
| `desktop` | `base` mais o compositor e um cliente Wayland, conduzidos com o ponteiro e verificados na tela | adiciona Mesa, libinput, xkbcommon, seatd e o compositor (Rust) |

```bash
./eqos test base
```

```bash
./eqos test disk
```

[Imagens](Images-pt-BR) descreve cada uma, e [Testes](Testing-pt-BR) o que cada teste verifica.

## Dê boot você mesmo

```bash
./eqos run base
```

O console serial vem para o seu terminal. Fora de um boot de teste, há um shell root nele. `Ctrl-A
X` encerra o QEMU.

`./eqos run disk` dá boot de verdade na imagem de disco: ao contrário de um boot de teste, o que muda
no disco permanece.

### Experimente o desktop

```bash
./eqos run desktop --display
```

Antes do boot, o comando imprime o endereço da tela e uma senha criada para este boot. Em um Mac,
execute a linha `open` que ele imprime: o Compartilhamento de Tela abre a tela. Em outros sistemas,
qualquer visualizador VNC serve. Quando o log do boot já tiver feito essas linhas rolarem para fora de
vista, `./eqos screen` em outro terminal abre a tela de novo.

O desktop mostra a sua barra superior, o seu dock e duas janelas para experimentar: arraste uma pela
sua barra, encaixe-a em um lado ou em um canto, redimensione-a por uma borda, minimize-a para o dock e
traga-a de volta. Fechar uma janela encerra o seu app até o próximo boot. O console continua no
terminal, com o seu shell root, e `Ctrl-A X` encerra o QEMU.

## Onde as coisas ficam

Tudo o que o forge produz vai para `out/`, que nunca é commitado:

| Caminho | O quê |
|---|---|
| `out/sources/` | tarballs de código-fonte baixados, mantidos após o primeiro download |
| `out/pkgs/` | pacotes construídos, `<name>-<key>.tar.zst` |
| `out/logs/` | a saída completa do último build de cada receita |
| `out/images/<image>/` | o kernel, o initramfs ou o disco, os logs de boot e as capturas de tela |
| `out/keys/` | chaves de assinatura de desenvolvimento e a CA de teste ([Atualizações](Updates-pt-BR#chaves)) |

Quando uma receita falha, o forge imprime as últimas linhas do log, e o log inteiro está em
`out/logs/<recipe>.log`.

## Próximo passo

O [Tutorial](Tutorial-pt-BR) adiciona um componente ao sistema e o prova com um boot.
