# Toolbox

> 🌐 Esta página em: [English](Toolbox) · **Português** · [Español](Toolbox-es) · [Français](Toolbox-fr) · [Deutsch](Toolbox-de)

A **toolbox** é o contêiner em que todo build, imagem e boot roda, definido em
`toolbox/Containerfile`. É o motivo de o host não precisar de nada além do Docker.

## O que ela é

Uma imagem Debian trixie, rodando nativamente na arquitetura do host (arm64 em Apple Silicon), com:

| Grupo | Pacotes |
|---|---|
| Compiladores cruzados para x86_64 | `gcc-x86-64-linux-gnu`, `g++-x86-64-linux-gnu`, `binutils-x86-64-linux-gnu` |
| Sistemas de build e suas ferramentas | `build-essential`, `meson`, `ninja-build`, `cmake`, `pkgconf`, `bison`, `flex`, `gawk`, `perl`, `python3`, `gperf`, `texinfo`, `bc` |
| Build do systemd | `python3-jinja2`, `python3-pyelftools`, `python3-pefile` |
| Build do Mesa | `python3-mako`, `python3-yaml`, `python3-packaging` |
| Geração de código Wayland | `wayland-scanner`, construído no Containerfile a partir do mesmo tarball de `recipes/wayland` (com `libexpat1-dev`) |
| Ferramentas de imagem | `systemd-repart`, `systemd-standalone-sysusers`, `erofs-utils`, `e2fsprogs`, `dosfstools`, `mtools`, `fdisk` |
| Boot | `qemu-system-x86`, `ovmf` |
| Chaves e TLS | `gnupg`, `openssl` |
| Ferramentas de host do kernel | `libelf-dev`, `libssl-dev` |
| Rust, para o forge e para as receitas | `cargo`, `rustc` e `libstd-rust-dev:amd64`, a biblioteca padrão para alvos x86_64 (o amd64 é adicionado como arquitetura estrangeira só para ela) |
| Arquivos e downloads | `cpio`, `xz-utils`, `bzip2`, `zstd`, `gzip`, `file`, `rsync`, `curl`, `ca-certificates`, `git` |

Builds cruzados que geram código Wayland (o próprio wayland, o Mesa) precisam de um `wayland-scanner`
da mesma versão do libwayland contra o qual constroem, então o toolbox constrói o seu a partir da
release que a receita `wayland` usa, verificada com o mesmo sha256. A receita `wayland` falha se as
duas versões divergirem.

## Como o eqos a executa

```bash
./eqos test base
```

1. A imagem da toolbox recebe a tag `equanticos-toolbox:<first 12 hex of the Containerfile's sha256>`.
   Quando o Containerfile muda, a tag muda e o `eqos` constrói a nova imagem; nada mais dispara uma
   reconstrução.
2. O contêiner monta o repositório em `/eqos` e um **tmpfs de 12 GB** em `/work`
   (`EQOS_WORK_SIZE` o altera). Os builds e a montagem de imagens acontecem no tmpfs: ele é rápido,
   diferencia maiúsculas de minúsculas e não ocupa espaço em disco.
3. O home e o target do Cargo ficam em `out/`, então o forge compila uma vez e permanece compilado. Em
   um git worktree, o `out/` é o do checkout principal, montado no seu lugar, então um worktree
   reaproveita todo pacote já construído. O forge é dele, em `out/cargo-target-worktrees/<nome>`: toda árvore é montada em `/eqos`, e um
   build compartilhado deixaria o cargo tomar o forge de uma árvore pelo de outra.
4. Só para `run --display`, ele publica a porta VNC da toolbox, 5900, no `127.0.0.1` do host, nunca
   nos seus outros endereços, em `EQOS_VNC_PORT`: 5901 por padrão, já que o próprio Compartilhamento
   de Tela do Mac escuta na 5900. Nenhum outro comando publica uma porta, então dois testes, ou um
   teste e um run, nunca disputam uma.
5. Ele executa `cargo build --release` para o forge e depois o forge com os argumentos dados ao `eqos`.

## Compilação cruzada

A toolbox nunca executa um binário do alvo. As receitas constroem com os compiladores cruzados x86_64
contra um sysroot de pacotes nossos ([Receitas](Recipes-pt-BR#o-que-o-script-de-build-recebe)), e o QEMU executa o
resultado em emulação de sistema completo. Em um host x86_64 vale o mesmo: a toolbox é x86_64 ali, e os
builds continuam passando pelos compiladores cruzados e pelo sysroot, então o resultado é o mesmo.

## Estágio 0

O GCC da toolbox é o do Debian, e o `gcc-runtime` copia o seu `libgcc_s` e o `libstdc++` para as imagens. Até que o
GCC também seja construído a partir do código-fonte, a versão do compilador faz parte de toda imagem:
mudar a versão do Debian da toolbox significa reconstruir tudo, para o que o `FORGE_ABI` existe.

## Manutenção

Cada mudança no Containerfile deixa a imagem anterior da toolbox para trás (1,5 a 2 GB). Remova as
antigas:

```bash
docker images equanticos-toolbox
```

```bash
docker rmi equanticos-toolbox:<old tag>
```
