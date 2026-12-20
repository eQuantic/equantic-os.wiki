# Imagens

> 🌐 Esta página em: [English](Images) · **Português** · [Español](Images-es) · [Français](Images-fr) · [Deutsch](Images-de)

Uma **imagem** é um sistema inicializável feito de pacotes: `images/<name>/image.toml` diz quais
receitas entram, em que ordem, com quais arquivos por cima e qual linha de comando do kernel, e como
o seu boot é testado.

## As imagens

| Imagem | PID 1 | Dá boot a partir de | O teste passa quando |
|---|---|---|---|
| `minimal` | um shell script do busybox | initramfs | o `/init` executa a glibc em si |
| `base` | systemd | initramfs | `systemctl is-system-running --wait` diz `running`: nenhuma unit falhou, e o barramento do sistema e o logind estão ativos |
| `disk` | systemd | um disco GPT, por UEFI | como `base`, mais `/usr` é erofs a partir de um slot usr, a raiz é ext4, o systemd-boot deu boot nela e o DHCP deu um endereço; depois os seus [cenários de atualização](Updates-pt-BR#os-cenários) |
| `desktop` | systemd | initramfs | como `base`, mais [o compositor](Graphics-pt-BR) em uma sessão do logind no seat0 e no VT 1, desenhando com OpenGL ES, a sua barra superior e o seu dock sobre vidro, com o tom deles acompanhando o que está atrás deles, as janelas de três clientes (wl_shm, linux-dmabuf, EGL) nas suas molduras, o ponteiro e o clique, apps alternados pelo dock, duas janelas lado a lado pelo snap assist, redimensionadas juntas pelo lado que compartilham, e uma janela arrastada, fechada, encaixada em uma metade e em um quarto e arrastada de volta para fora, puxada contra um lado com a sua guia e arrastada para longe dele com o Alt pressionado, minimizada para o dock e de volta, maximizada e restaurada, posicionada pelo menu da janela no seu controle de maximizar e com as teclas do Super, cada um verificado na tela |

Cada uma se apoia na de cima, e cada uma existe porque prova algo que as outras não provam.

## image.toml

```toml
name = "base"
kernel = "linux"
# busybox before systemd: where both ship a tool (init, poweroff, halt...)
# systemd's must win.
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Campo | Significado |
|---|---|
| `name` | deve ser o nome da pasta |
| `kernel` | a receita que instala `/boot/vmlinuz` |
| `packages` | receitas descompactadas no sistema de arquivos raiz, **nesta ordem**: um pacote posterior sobrescreve os arquivos de um anterior |
| `cmdline` | a linha de comando do kernel; em uma imagem de disco, `@VERSION@` vira a versão da imagem |
| `overlays` | pastas, relativas a `images/`, copiadas por cima do sistema de arquivos raiz em ordem; o padrão é o `overlay/` da própria imagem |
| `strip_dev` | descarta headers, bibliotecas estáticas e arquivos objeto, páginas man e info, e documentação |
| `[disk]` | presente em uma [imagem de disco GPT](DiskLayout-pt-BR); ausente em um kernel com initramfs |
| `[test]` | o teste de boot único ([Testes](Testing-pt-BR)) |
| `[[scenario]]` | testes de múltiplos boots de uma imagem de disco ([Atualizações](Updates-pt-BR#os-cenários)) |

Toda dependência de um pacote listado é construída, mas só os pacotes listados entram na imagem. Uma
biblioteca de que algum pacote precisa em tempo de execução também precisa ser listada: a imagem
`disk` lista zlib, xz, OpenSSL e curl porque o systemd-sysupdate os carrega.

## Overlays

Um overlay é uma árvore de arquivos copiada por cima do sistema de arquivos raiz depois dos pacotes:
units, presets, scripts, configuração. As imagens os compartilham: `disk` e `desktop` partem ambos de
`base/overlay` e adicionam os seus.

O forge verifica cada script de shell de um overlay com `sh -n` antes de copiá-lo: um script que não
faz parse derruba o build, em vez de falhar no boot e deixar um teste esperando o seu timeout.

Uma imagem contém só código x86_64. Depois que os seus pacotes e overlays estão no lugar, o forge lê o
cabeçalho de cada arquivo do sistema de arquivos raiz e falha quando um arquivo ELF é construído para
outra máquina, nomeando-o: uma ferramenta construída para a máquina de build (`llvm-native`) ou uma
biblioteca da toolbox chegaria à imagem e só falharia quando algo a executasse. O firmware dos
dispositivos, em `/usr/lib/firmware`, fica de fora: é código para os processadores dos próprios dispositivos.

O que `base/overlay` contém:

| Arquivo | Por quê |
|---|---|
| `/init` | um link para o systemd, para dar boot a partir de um initramfs |
| `etc/systemd/system/default.target` | `multi-user.target` |
| `getty.target`, `systemd-firstboot.service` | mascarados: ainda não há `agetty`, e as perguntas do primeiro boot serão o onboarding do eQuanticOS |
| `equanticos-console.service` | um shell root no console serial, fora dos boots de teste |
| `equanticos-boot-check.service` e `usr/lib/equanticos/boot-check` | informa o estado do boot no console ([Testes](Testing-pt-BR#boot-check)) |
| `usr/lib/systemd/system-preset/` | quais units são habilitadas ([abaixo](#presets)) |
| `usr/lib/systemd/network/89-equanticos-ethernet.network` | DHCP em redes cabeadas ([Rede e confiança](NetworkAndTrust-pt-BR)) |
| `etc/nsswitch.conf` | consultas de nomes pelo systemd-resolved |

O que `desktop/overlay` adiciona:

| Arquivo | Por quê |
|---|---|
| `etc/equanticos/expect-desktop` | os fatos de desktop do `boot-check`, em um boot de teste ([Testes](Testing-pt-BR#boot-check)) |
| `multi-user.target.wants/eqos-compositor.service` | o compositor inicia em todo boot |
| `equanticos-session.service` | fora de um boot de teste, assim que o compositor está pronto, entrega o socket Wayland dele ao gerenciador de usuário da sessão e inicia ali o `equanticos-session.target` |
| `etc/systemd/user/equanticos-session.target` | o target próprio da sessão: ele se vincula ao `graphical-session.target` e quer o `xdg-desktop-autostart.target` |
| `etc/xdg/autostart/eqos-probe-client.desktop`, `eqos-probe-dmabuf.desktop` | as janelas que um boot interativo abre, transformadas em units de usuário pelo gerador de autostart XDG do systemd: a do probe de software e depois a do probe dma-buf |
| `etc/systemd/user/app-eqos\x2dprobe\x2ddmabuf@autostart.service.d/` | abre a janela dma-buf depois que a de software é desenhada, para que ela fique por cima da maior |

Assim, `./eqos run desktop --display` ([Comandos](Commands-pt-BR#run)) mostra a barra superior, o dock
com dois apps e as suas duas janelas. Um boot de teste não inicia nenhum deles: os seus próprios
clientes, iniciados pelo `boot-check`, são as únicas janelas, na ordem em que o teste os conduz.

### Presets

O systemd habilita units no primeiro boot a partir de presets, e não traz um `disable *` final: sem
ele, o primeiro boot habilitaria toda unit que tenha uma seção `[Install]`, inclusive os timers de
atualização e reboot automáticos. O `99-equanticos-default.preset` é esse `disable *`, de modo que
uma unit só roda quando um preset ou um overlay a habilita. O `10-equanticos.preset` desabilita o
`systemd-networkd-wait-online`, para que o boot nunca espere pela rede.

## Como uma imagem é montada

`./eqos image <name>` constrói todos os pacotes de que ela precisa e depois:

- **Kernel e initramfs** (`minimal`, `base`, `desktop`): os pacotes e overlays são descompactados em
  uma árvore, que vira `out/images/<name>/initramfs.cpio.gz` ao lado do `vmlinuz`.
- **Disco** (`disk`): a mesma árvore é dividida em `/usr` e o resto, o `/usr` vira uma imagem erofs,
  um initrd do systemd e uma UKI são construídos, e o systemd-repart grava um disco GPT,
  `out/images/disk/disk.raw`. [Layout de disco](DiskLayout-pt-BR) conta tudo.

As ferramentas que gravam sistemas de arquivos (systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat,
systemd-sysusers) vêm da toolbox. Elas só gravam arquivos; nenhuma delas vai na imagem.
