# Receitas

> 🌐 Esta página em: [English](Recipes) · **Português** · [Español](Recipes-es) · [Français](Recipes-fr) · [Deutsch](Recipes-de)

Uma **receita** constrói um componente a partir do código-fonte. É uma pasta, `recipes/<name>/`, com
um `recipe.toml` e qualquer arquivo que o build leia (uma configuração de kernel, um patch, um
arquivo C). O forge a transforma em um **pacote**: um tarball do que o build instalou, reaproveitado
até a receita mudar.

## recipe.toml

```toml
name = "xz"
version = "5.8.5"
depends = ["glibc"]
build = '''
. "$TOOLCHAIN_ENV"
./configure $HOST_ARGS --build="$(gcc -dumpmachine)" \
    --disable-static --disable-doc --disable-nls
make -j"$JOBS"
make install DESTDIR="$DESTDIR"
find "$DESTDIR" -name '*.la' -delete
test -e "$DESTDIR/usr/lib/liblzma.so.5"
'''

# xz publishes only GPG signatures; this sha256 was the same on GitHub's
# release and on SourceForge.
[source]
url = "https://github.com/tukaani-project/xz/releases/download/v5.8.5/xz-5.8.5.tar.xz"
sha256 = "753b33d20371fc0765e202763ef7771000b255fcb0b73951cf8c2baa86be47d2"
```

| Campo | Significado |
|---|---|
| `name` | deve ser o nome da pasta |
| `version` | a versão do upstream, mostrada na saída do build; ela não decide reconstruções, a [chave](#a-chave-de-build) decide |
| `depends` | receitas cujos pacotes este build compila e linka |
| `build` | um script bash, executado com `-e -u -o pipefail`: o primeiro comando que falhar faz o build falhar |
| `[source]` | o que baixar: `url`, `sha256` e, opcionalmente, `file` e `unpack` |
| `local` | no lugar de `[source]`: uma pasta deste repositório a construir, p. ex. `"desktop"` |

`build` vem **antes** de `[source]`: em TOML, tudo o que vem depois do cabeçalho de uma tabela pertence
a essa tabela.

### A origem

O forge baixa o arquivo uma vez para `out/sources/` e o recusa se o sha256 não conferir. A fonte é
descompactada na pasta de código-fonte do build, sem o diretório de nível superior, de modo que o
script começa onde estão o `./configure` ou o `meson.build`.

- `file` dá nome ao download quando o último segmento da URL é um nome ruim: os arquivos de tag do
  GitHub se chamam todos `v<version>.tar.gz`.
- `unpack = false` copia um único arquivo em vez de descompactá-lo (`ca-certificates` é um só `.pem`).
- `local = "<folder>"` constrói código mantido neste repositório em vez de baixado: a pasta é copiada
  como a fonte (sem `target/`), e cada arquivo dela faz parte da [chave](#a-chave-de-build). O
  `eqos-desktop` constrói o workspace Cargo `desktop/` assim.
- Sem `[source]` e sem `local` é uma receita que constrói apenas a partir da sua própria pasta:
  `filesystem` cria o layout da raiz a partir do nada.

O comentário acima de `[source]` diz de onde veio o checksum. Isso é uma regra, não um hábito: um
sha256 tirado do checksum assinado ou publicado pelo projeto ou, quando o projeto não publica nenhum,
como o arquivo foi verificado em vez disso (uma assinatura, uma tag assinada, dois mirrors que
concordam). [Pacotes](Packages-pt-BR) lista todos.

## O que o script de build recebe

O script roda em uma pasta nova no tmpfs da toolbox, com a fonte descompactada como diretório de
trabalho e estas variáveis definidas:

| Variável | Valor |
|---|---|
| `SRC` | a pasta de código-fonte (o diretório de trabalho) |
| `SYSROOT` | o pacote de cada dependência descompactado: aquilo contra o que o build compila e linka |
| `DESTDIR` | onde instalar; vira o pacote |
| `FILES` | a pasta da própria receita, para os seus patches, configurações e arquivos de código |
| `TARGET` | `x86_64-linux-gnu` |
| `CROSS_COMPILE` | `x86_64-linux-gnu-` |
| `JOBS` | o número de CPUs |
| `PKG_NAME`, `PKG_VERSION` | o nome e a versão da receita |
| `TOOLCHAIN_ENV` | um arquivo para dar source, para autotools e makefiles simples |
| `MESON_CROSS_FILE` | um arquivo cross do meson |
| `CMAKE_CROSS_TOOLCHAIN` | um arquivo de toolchain do CMake |

Os builds fazem compilação cruzada: a máquina de build nunca executa um binário do alvo. Dois
arquivos opcionais apontam um sistema de build para o alvo e para o sysroot:

- `. "$TOOLCHAIN_ENV"` define `CC` e `CXX` (os compiladores cruzados com `--sysroot`), os binutils, o
  pkg-config apontado apenas para o sysroot e `HOST_ARGS` para o autotools (`--host`, `--prefix=/usr`,
  `--libdir=/usr/lib`, `--sbindir=/usr/bin`...).
- `meson setup build --cross-file "$MESON_CROSS_FILE"` faz o mesmo para o meson.
- `cmake -DCMAKE_TOOLCHAIN_FILE="$CMAKE_CROSS_TOOLCHAIN"` faz o mesmo para o CMake: os compiladores
  x86_64, o sysroot, e buscas de bibliotecas e headers só no sysroot. Ele é exportado com nome próprio,
  e não como `CMAKE_TOOLCHAIN_FILE`, que o CMake leria do ambiente por conta própria e aplicaria
  também a uma ferramenta construída para a máquina de build.
- Para Rust, o `TOOLCHAIN_ENV` também define `CARGO_BUILD_TARGET=x86_64-unknown-linux-gnu`, o gcc
  cruzado como linker com `--sysroot`, `CARGO_TARGET_DIR` na pasta de trabalho do build e
  `PKG_CONFIG_ALLOW_CROSS=1`, de modo que `cargo build --release --locked` constrói para o alvo e
  linka contra o sysroot. Os crates vêm do crates.io como o `Cargo.lock` os fixa, cada um conferido
  pelo cargo contra o seu sha256.

São opcionais porque alguns builds precisam também do compilador da própria máquina de build: as
ferramentas de host do kernel, por exemplo, precisam encontrar as bibliotecas da toolbox.

## Falhe de forma explícita

Um build pode ter sucesso e ainda assim estar errado: o Kconfig descarta uma opção cuja dependência
está ausente, um script configure desabilita em silêncio um recurso que não encontrou, um linker
escolhe a biblioteca da máquina de build. Onde isso puder acontecer, a receita termina com uma
verificação que faz o build falhar:

```bash
test -e "$DESTDIR/usr/lib/libinput.so.10"
```

A receita `linux` compara o `.config` final com todas as opções que pediu. O `busybox` verifica se o
seu binário é x86_64 e carrega o nosso loader dinâmico. O `curl` verifica se o HTTPS está incluído.
Uma falha ali é barata; o mesmo defeito descoberto no boot não é.

## /usr mesclado

`/bin`, `/sbin`, `/lib` e `/lib64` são symlinks para `/usr`, e `/usr/sbin` e `/usr/lib64` não
existem. Somente a receita `filesystem` os cria. O forge remove esses caminhos de qualquer outro
pacote quando estão vazios, e faz o build falhar quando contêm algo: instale em `/usr/bin` e
`/usr/lib` (o `HOST_ARGS` já diz isso ao autotools).

## A chave de build

Um pacote é armazenado como `out/pkgs/<name>-<key>.tar.zst`. A chave é um sha256 de:

- todos os arquivos da pasta da receita e da sua pasta `local` (exceto `.DS_Store` e `target/`),
- as chaves das suas dependências,
- `FORGE_ABI`, uma constante no forge incrementada quando o ambiente de build muda de um jeito que as
  receitas não enxergam.

Assim, editar uma receita, ou qualquer arquivo da sua pasta, a reconstrói e tudo o que depende dela,
e nada além disso.

## Escrevendo uma nova receita

1. Copie uma receita que use o mesmo sistema de build: `xz` (autotools), `libdrm` (meson), `zlib`
   (configure simples), `eqos-desktop` (Rust, a partir deste repositório).
2. Fixe a fonte. Baixe-a, encontre o checksum ou a assinatura publicados pelo projeto e escreva no
   comentário como você a verificou.
3. Instale somente em `/usr`, sem bibliotecas estáticas nem documentação (o `strip_dev` da imagem
   descarta o que escapar).
4. Termine com uma verificação do que o sistema vai precisar do pacote.
5. `./eqos build <name>`, depois coloque-a em uma imagem e rode `./eqos test` nela. O
   [Tutorial](Tutorial-pt-BR) percorre tudo isso.
