# Tutorial: de uma receita a um boot

> 🌐 Esta página em: [English](Tutorial) · **Português** · [Español](Tutorial-es) · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

Este tutorial adiciona um programa ao eQuanticOS e prova que ele roda, do jeito que todo componente
daqui é adicionado: uma receita o constrói, uma imagem o inclui e um boot de teste mostra que
funciona. Leva cerca de dez minutos depois que `./eqos test base` tiver passado
([Primeiros passos](GettingStarted-pt-BR)).

O programa é pequeno de propósito, um arquivo C que diz olá e informa o nome da máquina em que roda,
para que o que você leia sejam os passos, não o programa.

## 1. A receita

Crie `recipes/hello/hello.c`:

```c
#include <stdio.h>
#include <sys/utsname.h>

int main(void)
{
    struct utsname u;
    uname(&u);
    printf("EQUANTICOS_HELLO from %s on %s\n", u.sysname, u.machine);
    return 0;
}
```

E `recipes/hello/recipe.toml`:

```toml
name = "hello"
version = "1"
depends = ["glibc"]
build = '''
. "$TOOLCHAIN_ENV"
$CC -O2 -Wall -Werror -o hello "$FILES/hello.c"
install -Dm755 hello "$DESTDIR/usr/bin/hello"
# Fail loudly: a binary for the build machine would build fine and never run.
file "$DESTDIR/usr/bin/hello" | grep -q 'x86-64'
'''
```

O que cada parte faz:

- `depends = ["glibc"]` coloca a nossa glibc no sysroot do build, para que o programa compile contra
  a biblioteca C que a imagem terá, não a da toolbox.
- `. "$TOOLCHAIN_ENV"` define `CC` como o compilador cruzado x86_64 com esse sysroot.
- `$FILES` é a pasta da receita, onde está o `hello.c`. Um programa mantido no repositório não
  precisa de `[source]`; um baixado do upstream fixaria o sha256 do seu tarball ali
  ([Receitas](Recipes-pt-BR#a-origem)).
- Ele instala em `/usr/bin`, nunca em `/bin`: `/bin` é um symlink ([/usr mesclado](Recipes-pt-BR#usr-mesclado)).
- A última linha é a **verificação explícita**. A toolbox roda na arquitetura da sua máquina; se o
  build tivesse usado o `gcc` da própria toolbox, teria sucesso e geraria um binário arm64 que não
  roda na imagem. A verificação faz o build falhar.

## 2. Construa

```bash
./eqos build hello
```

```
  cached  glibc 2.44
  build   hello 1
          -> /eqos/out/pkgs/hello-....tar.zst
```

O pacote é um tarball do que o build instalou:

```bash
tar -tf out/pkgs/hello-*.tar.zst
```

```
./usr/bin/hello
```

Rode o build de novo e ele diz `cached`: nada de que ele depende mudou. Mude um caractere em
`hello.c` e ele constrói de novo, porque a [chave](Recipes-pt-BR#a-chave-de-build) cobre todos os arquivos
da pasta da receita.

## 3. Uma imagem que o executa

Uma imagem para ele parte da `base` e adiciona o pacote e uma unit que o executa no boot. Crie
`images/hello/overlay/etc/systemd/system/hello.service`:

```ini
[Unit]
Description=Say hello on the console

[Service]
Type=oneshot
ExecStart=/usr/bin/hello
StandardOutput=tty
TTYPath=/dev/console

[Install]
WantedBy=multi-user.target
```

Aqui as units não são habilitadas por presets (toda imagem [desabilita tudo](Images-pt-BR#presets) que um
preset não nomeia), então o overlay a habilita com o link que `systemctl enable` criaria:

```bash
mkdir -p images/hello/overlay/etc/systemd/system/multi-user.target.wants
```

```bash
ln -s ../hello.service images/hello/overlay/etc/systemd/system/multi-user.target.wants/hello.service
```

Depois `images/hello/image.toml`:

```toml
name = "hello"
kernel = "linux"
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd", "hello"]
overlays = ["base/overlay", "hello/overlay"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_HELLO from Linux on x86_64"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

O marcador de sucesso é a própria linha do programa, com a máquina que ela nomeia. Ela só pode chegar
ao console se o kernel deu boot, o systemd iniciou a unit e o binário rodou em x86_64.

## 4. Prove

```bash
./eqos test hello
```

```
  test    equanticos.test=1
          | EQUANTICOS_HELLO from Linux on x86_64
  step 1/1  EQUANTICOS_HELLO from Linux on x86_64
          | EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running
  PASS
```

Depois da linha hello, o `boot-check` informa que o boot foi limpo e desliga a máquina, e só então o
forge diz `PASS`. Se a unit tivesse falhado, o boot terminaria com `EQUANTICOS_BOOT_FAIL` e o erro da
própria unit, e o teste junto.

Para mexer à mão, `./eqos run hello` dá o console com um shell root: digite `hello`.

## O que você fez

Os mesmos quatro passos adicionam qualquer coisa ao eQuanticOS: uma receita que constrói a partir de
uma fonte fixada e verifica o seu próprio resultado, um pacote que o forge reaproveita até algo mudar,
uma imagem que combina pacotes e overlays, e um boot que diz, nas palavras da própria imagem, que
funciona. A seguir:

- [Receitas](Recipes-pt-BR) para tudo o que uma receita pode dizer, e [Pacotes](Packages-pt-BR) para receitas reais
  para copiar.
- [Testes](Testing-pt-BR) para as verificações que o `boot-check` já faz e como adicionar uma.
