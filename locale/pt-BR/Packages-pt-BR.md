# Pacotes

> 🌐 Esta página em: [English](Packages) · **Português** · [Español](Packages-es) · [Français](Packages-fr) · [Deutsch](Packages-de)

Toda receita do repositório, para que serve e como a sua fonte foi verificada. O comentário acima do
`[source]` de cada receita é a autoridade; esta página os reúne.

## Sistema base

| Receita | Versão | Para | Fonte verificada por |
|---|---|---|---|
| `filesystem` | 0.1 | o layout da raiz e os symlinks do `/usr` mesclado | construído a partir da pasta da receita |
| `linux-headers` | 7.3.8 | headers do kernel para a glibc e tudo acima dela | `sha256sums.asc` assinado do kernel.org |
| `linux` | 7.3.8 | o kernel: defconfig x86_64, `kvm_guest.config` e `equanticos.config` | `sha256sums.asc` assinado do kernel.org |
| `glibc` | 2.44 | a biblioteca C e o loader dinâmico | o mesmo sha256 em dois mirrors do GNU |
| `gcc-runtime` | toolbox | `libgcc_s` e `libstdc++`, copiados do compilador da toolbox ([estágio 0](Toolbox-pt-BR#estágio-0)) | não é baixado |
| `busybox` | 1.38.0 | o shell e pequenas ferramentas, até que cada uma seja substituída | sha256 publicado pelo busybox.net |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (só bibliotecas, por enquanto) | `sha256sums.asc` assinado do kernel.org |
| `systemd` | 262.2 | init, udev, networkd, resolved, logind, sysupdate, systemd-boot, ukify; sessões PAM, carregando a libpam para uma unit que nomeia `PAMName=` | arquivo de tag do GitHub; sem checksum publicado, o mesmo em dois downloads |
| `expat` | 2.11.0 | um parser de XML, para a configuração do lançador do barramento | assinatura de Sebastian Pipping, o mantenedor do expat; o sha256 confere com o digest do GitHub para o asset da release |
| `dbus-broker` | 37 | o barramento de sistema D-Bus e o de cada usuário, com a configuração do barramento, as units `dbus.socket` e o usuário `dbus` | assinatura de David Rheinsberg, o mantenedor do dbus-broker; o sha256 confere com o digest do GitHub e com o `.sha256sum` da própria release |
| `libxcrypt` | 4.5.2 | libcrypt, o hash de senhas, que a glibc não traz mais e de que o build do Linux-PAM precisa | assinatura de Björn Esser, o mantenedor do libxcrypt, com a chave dele tirada da release e da sua conta no GitHub; o sha256 confere com o digest do GitHub e com o `.sha256sum` da própria release |
| `linux-pam` | 1.7.4 | o Linux-PAM, que abre a sessão do logind do compositor; sem o `pam_unix` até as senhas chegarem | assinatura de Dmitry V. Levin, um mantenedor do Linux-PAM; o sha256 confere com o digest do GitHub para o asset da release |

## Compressão, TLS e confiança

| Receita | Versão | Para | Fonte verificada por |
|---|---|---|---|
| `zlib` | 1.4 | compressão | sha256 publicado pelo zlib.net |
| `xz` | 5.8.5 | compressão | o mesmo sha256 na release do GitHub e no SourceForge |
| `openssl` | 3.5.10 | TLS, a linha 3.5 de suporte de longo prazo | sha256 publicado pelo OpenSSL |
| `curl` | 8.24.0 | downloads HTTPS para o systemd-sysupdate | o mesmo sha256 no curl.se e na release do GitHub |
| `ca-certificates` | 2026-12-03 | o conjunto de CAs da Mozilla, como extraído pelo curl | sha256 publicado pelo curl.se |

## Assinaturas de atualização (GnuPG)

| Receita | Versão | Para | Fonte verificada por |
|---|---|---|---|
| `libgpg-error` | 1.62 | a biblioteca de erros do GnuPG | SHA1 publicado pelo gnupg.org |
| `libgcrypt` | 1.12.5 | a criptografia do GnuPG | SHA1 publicado pelo gnupg.org |
| `libassuan` | 3.0.2 | o IPC do GnuPG | SHA1 publicado pelo gnupg.org |
| `libksba` | 1.9.2 | X.509 e CMS para o GnuPG | SHA1 publicado pelo gnupg.org |
| `npth` | 1.8 | as threads do GnuPG | SHA1 publicado pelo gnupg.org |
| `gnupg` | 2.5.24 | `gpg`, que verifica os manifestos de atualização | SHA1 publicado pelo gnupg.org |

## Gráficos e entrada

| Receita | Versão | Para | Fonte verificada por |
|---|---|---|---|
| `libdrm` | 2.4.134 | kernel modesetting, para o Mesa (apenas a biblioteca principal) | assinatura de Simon Ser, o mantenedor |
| `libffi` | 3.8.3 | chamadas cuja assinatura só é conhecida em tempo de execução, para o libwayland | nenhum checksum publicado; todo arquivo que ela compartilha com a cópia do Debian da árvore marcada é idêntico, exceto os gerados |
| `wayland` | 1.26.0 | libwayland-client, -server, -egl, -cursor: a base dos clientes em C e do EGL do Mesa | sha256 publicado e assinatura de Simon Ser |
| `wayland-protocols` | 1.50 | os protocolos além do núcleo (xdg-shell, linux-dmabuf...), como XML | sha256 publicado e assinatura de Daniel Stone |
| `llvm-native` | 23.1.7 | as ferramentas do LLVM para a máquina de build, nunca em uma imagem: `llvm-tblgen` e `llvm-min-tblgen` para o build cruzado do próprio LLVM, e um `llvm-config` que descreve o LLVM x86_64, que é como o build do Mesa o encontra | assinatura de Douglas Yung, um release manager do LLVM, contra as chaves em releases.llvm.org; o sha256 confere com o digest do GitHub para o asset da release |
| `llvm` | 23.1.7 | o LLVM para x86_64, como uma única biblioteca compartilhada (`libLLVM`) só com o alvo X86, para o llvmpipe | o mesmo tarball do `llvm-native` |
| `mesa` | 26.3.2 | GBM, EGL e OpenGL ES, com llvmpipe (e `kms_swrast` em vídeos que nenhum driver de GPU reivindica), e a plataforma Wayland do EGL para os clientes | assinatura de Dylan Baker, o release manager do Mesa |
| `libevdev` | 1.14.0 | dispositivos evdev para o libinput | assinatura de Peter Hutterer |
| `mtdev` | 1.1.7 | dispositivos multitouch do protocolo A para o libinput | nenhum checksum publicado; o mesmo sha256 em bitmath.org e na cópia do Debian |
| `libinput` | 1.32.0 | teclados, mouses, touchpads, tablets | tag git assinada por Peter Hutterer; o arquivo contém a árvore da tag |
| `libxkbcommon` | 1.13.1 | mapas de teclado | tag sem assinatura; a árvore do arquivo conferiu com o tarball `orig` do Debian |
| `xkeyboard-config` | 2.48 | os layouts de teclado que o libxkbcommon lê | assinatura de Sergey Udaltsov |
| `seatd` | 0.9.3 | libseat, só pelo logind | tag sem assinatura; o mesmo commit no sr.ht e no espelho do GitHub, e o arquivo contém a sua árvore |
| `eqos-desktop` | 0.1.0 | `eqos-compositor`, a sua unit e o seu serviço PAM, e `probe-client` ([Gráficos](Graphics-pt-BR)) | construído a partir de `desktop/` neste repositório; crates fixados pelo `Cargo.lock` |
| `font-inter` | 4.1 | a Inter, a fonte da interface: o seu TrueType estático Regular, Medium, SemiBold e Bold | sem checksum publicado; o sha256 que o cask `font-inter` do Homebrew e o pacote `inter-font` do Arch Linux registram para a mesma URL |
| `eqos-probes` | 1 | `probe-gl` e `probe-dmabuf`, os clientes em C do teste do desktop ([Gráficos](Graphics-pt-BR#a-prova)) | construído a partir da pasta da receita |

## Configuração do kernel

`recipes/linux/equanticos.config` é mesclado sobre o `x86_64_defconfig` e o `kvm_guest.config`. A
receita falha se o Kconfig descartar qualquer uma das suas opções:

| Grupo | Opções |
|---|---|
| boot por initramfs em um console serial | `BLK_DEV_INITRD`, `RD_GZIP`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `TMPFS`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` |
| máquinas virtuais | `VIRTIO_PCI`, `VIRTIO_BLK`, `VIRTIO_NET`, `VIRTIO_CONSOLE` |
| UEFI | `EFI`, `EFI_STUB` |
| o que o systemd precisa | `CGROUPS`, `MEMCG`, `FHANDLE`, `AUTOFS_FS`, `INOTIFY_USER`, `SIGNALFD`, `TIMERFD`, `EPOLL`, `UNIX`, `PROC_FS`, `SYSFS`, `TMPFS_POSIX_ACL`, `TMPFS_XATTR`, `SECCOMP`, `SECCOMP_FILTER` |
| boot por disco | `EFI_PARTITION`, `EFIVAR_FS`, `VFAT_FS`, `NLS_CODEPAGE_437`, `NLS_ISO8859_1`, `EXT4_FS`, `EROFS_FS`, `BLK_DEV_NVME`, `SATA_AHCI` |
| credenciais do systemd por SMBIOS | `DMI_SYSFS` |
| gráficos | `DRM`, `DRM_VIRTIO_GPU` |
| entrada | `INPUT_EVDEV`, `VIRTIO_INPUT` |

## Como um checksum é escolhido

Em ordem de preferência:

1. Um checksum que o projeto publica e assina (o `sha256sums.asc` do kernel.org, para o kernel e o
   util-linux).
2. Um checksum que o projeto publica no seu site (busybox, zlib, OpenSSL, a lista de SHA1 do
   gnupg.org): o tarball precisa conferir com ele, e o seu sha256 é fixado.
3. Uma assinatura destacada de um mantenedor, verificada com a chave dele.
4. Uma tag git assinada, com a árvore do arquivo comparada à árvore da tag.
5. Sem nenhuma das anteriores, duas cópias independentes que concordam (dois mirrors, ou o arquivo do
   projeto e a cópia do Debian), e o comentário diz isso.
