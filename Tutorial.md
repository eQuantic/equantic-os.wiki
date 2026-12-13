# Tutorial: from a recipe to a boot

> 🌐 This page in: **English** · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

This tutorial adds a program to eQuanticOS and proves it runs, the way every component here is
added: a recipe builds it, an image includes it, and a test boot shows it working. It takes about
ten minutes once `./eqos test base` has passed ([Getting Started](GettingStarted)).

The program is small on purpose, a C file that says hello and names the machine it runs on, so
the steps are what you read, not the program.

## 1. The recipe

Create `recipes/hello/hello.c`:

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

And `recipes/hello/recipe.toml`:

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

What each part does:

- `depends = ["glibc"]` puts our glibc in the build's sysroot, so the program compiles against the C
  library the image will have, not the toolbox's.
- `. "$TOOLCHAIN_ENV"` sets `CC` to the x86_64 cross compiler with that sysroot.
- `$FILES` is the recipe's folder, where `hello.c` is. A program kept in the repository needs no
  `[source]`; one downloaded from upstream would pin its tarball's sha256 there ([Recipes](Recipes#the-source)).
- It installs into `/usr/bin`, never `/bin`: `/bin` is a symlink ([merged /usr](Recipes#merged-usr)).
- The last line is the **loud check**. The toolbox runs on your machine's architecture; had the
  build used the toolbox's own `gcc`, it would succeed and give an arm64 binary that cannot run in
  the image. The check fails the build instead.

## 2. Build it

```bash
./eqos build hello
```

```
  cached  glibc 2.44
  build   hello 1
          -> /eqos/out/pkgs/hello-....tar.zst
```

The package is a tarball of what the build installed:

```bash
tar -tf out/pkgs/hello-*.tar.zst
```

```
./usr/bin/hello
```

Run the build again and it says `cached`: nothing it depends on changed. Change a character in
`hello.c` and it builds again, because the [key](Recipes#the-build-key) covers every file in the
recipe's folder.

## 3. An image that runs it

An image for it starts from `base` and adds the package and a unit that runs it at boot. Create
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

Units are not enabled by presets here (every image [disables everything](Images#presets) a preset
does not name), so the overlay enables it with the link `systemctl enable` would make:

```bash
mkdir -p images/hello/overlay/etc/systemd/system/multi-user.target.wants
```

```bash
ln -s ../hello.service images/hello/overlay/etc/systemd/system/multi-user.target.wants/hello.service
```

Then `images/hello/image.toml`:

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

The pass marker is the program's own line, with the machine it names. It can only reach the console
if the kernel booted, systemd started the unit, and the binary ran on x86_64.

## 4. Prove it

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

After the hello line, `boot-check` reports the boot clean and powers the machine off, and only then
does forge say `PASS`. Had the unit failed, the boot would end `EQUANTICOS_BOOT_FAIL` with the
unit's own error, and the test with it.

To poke at it by hand, `./eqos run hello` gives you the console with a root shell: type `hello`.

## What you did

The same four steps add anything to eQuanticOS: a recipe that builds from a pinned source and
checks its own result, a package forge reuses until something changes, an image that combines
packages and overlays, and a boot that says, in the image's own words, that it works. Next:

- [Recipes](Recipes) for everything a recipe can say, and [Packages](Packages) for real ones to copy.
- [Testing](Testing) for the checks `boot-check` already makes and how to add one.
