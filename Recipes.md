# Recipes

> 🌐 This page in: **English** · [Português](Recipes-pt-BR) · [Español](Recipes-es) · [Français](Recipes-fr) · [Deutsch](Recipes-de)

A **recipe** builds one component from source. It is a folder, `recipes/<name>/`, holding a
`recipe.toml` and any file the build reads (a kernel config, a patch, a C file). forge turns it into
a **package**: a tarball of what the build installed, reused until the recipe changes.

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

| Field | Meaning |
|---|---|
| `name` | must be the folder's name |
| `version` | the upstream version, shown in the build output; it does not decide rebuilds, the [key](#the-build-key) does |
| `depends` | recipes whose packages this build compiles and links against |
| `build` | a bash script, run with `-e -u -o pipefail`: the first failing command fails the build |
| `[source]` | what to download: `url`, `sha256`, and optionally `file` and `unpack` |
| `local` | instead of `[source]`: a folder of this repository to build, e.g. `"desktop"` |

`build` goes **before** `[source]`: in TOML, anything after a table header belongs to that table.

### The source

forge downloads the file once into `out/sources/` and refuses it unless its sha256 matches. A source
is unpacked into the build's source folder with its top directory stripped, so the script starts
where `./configure` or `meson.build` is.

- `file` names the download when the URL's last segment is a poor name: GitHub tag archives are all
  called `v<version>.tar.gz`.
- `unpack = false` copies a single file instead of unpacking it (`ca-certificates` is one `.pem`).
- `local = "<folder>"` builds code kept in this repository rather than downloaded: the folder is
  copied in as the source (without `target/`), and every file in it is part of the
  [key](#the-build-key). `eqos-desktop` builds the `desktop/` Cargo workspace this way.
- No `[source]` and no `local` is a recipe that builds only from its own folder: `filesystem`
  creates the root layout from nothing.

The comment above `[source]` says where the checksum came from. That is a rule, not a habit: a
sha256 taken from the project's signed or published checksum, or, when the project publishes none,
how the file was checked instead (a signature, a signed tag, two mirrors that agree).
[Packages](Packages) lists every one.

## What the build script gets

The script runs in a fresh folder in the toolbox's tmpfs, with the source unpacked as its working
directory and these variables set:

| Variable | Value |
|---|---|
| `SRC` | the source folder (the working directory) |
| `SYSROOT` | every dependency's package unpacked: what the build compiles and links against |
| `DESTDIR` | where to install; it becomes the package |
| `FILES` | the recipe's own folder, for its patches, configs and source files |
| `TARGET` | `x86_64-linux-gnu` |
| `CROSS_COMPILE` | `x86_64-linux-gnu-` |
| `JOBS` | the number of CPUs |
| `PKG_NAME`, `PKG_VERSION` | the recipe's name and version |
| `TOOLCHAIN_ENV` | a file to source for autotools and plain makefiles |
| `MESON_CROSS_FILE` | a meson cross file |
| `CMAKE_CROSS_TOOLCHAIN` | a CMake toolchain file |

Builds cross-compile: the build machine never runs a target binary. Two opt-in files aim a build
system at the target and the sysroot:

- `. "$TOOLCHAIN_ENV"` sets `CC` and `CXX` (the cross compilers with `--sysroot`), the binutils,
  pkg-config pointed at the sysroot only, and `HOST_ARGS` for autotools (`--host`, `--prefix=/usr`,
  `--libdir=/usr/lib`, `--sbindir=/usr/bin`...).
- `meson setup build --cross-file "$MESON_CROSS_FILE"` does the same for meson.
- `cmake -DCMAKE_TOOLCHAIN_FILE="$CMAKE_CROSS_TOOLCHAIN"` does the same for CMake: the x86_64
  compilers, the sysroot, and searches for libraries and headers in the sysroot only. It is exported
  under its own name, not as `CMAKE_TOOLCHAIN_FILE`, which CMake would read from the environment on
  its own and apply to a tool built for the build machine too.
- For Rust, `TOOLCHAIN_ENV` also sets `CARGO_BUILD_TARGET=x86_64-unknown-linux-gnu`, the cross gcc
  as the linker with `--sysroot`, `CARGO_TARGET_DIR` in the build's scratch folder and
  `PKG_CONFIG_ALLOW_CROSS=1`, so `cargo build --release --locked` builds for the target and links
  against the sysroot. Crates come from crates.io as `Cargo.lock` pins them, each checked against its
  sha256 by cargo.

They are opt-in because some builds need the build machine's own compiler too: the kernel's host
tools, for one, must find the toolbox's libraries.

## Fail loudly

A build can succeed and still be wrong: Kconfig drops an option whose dependency is missing, a
configure script silently disables a feature it could not find, a linker picks the build machine's
library. Wherever that can happen, the recipe ends with a check that fails the build:

```bash
test -e "$DESTDIR/usr/lib/libinput.so.10"
```

The `linux` recipe compares the final `.config` with every option it asked for. `busybox` checks
that its binary is x86_64 and loads our dynamic loader. `curl` checks that HTTPS is in. A failure
there is cheap; the same defect found at boot is not.

## Merged /usr

`/bin`, `/sbin`, `/lib` and `/lib64` are symlinks into `/usr`, and `/usr/sbin` and `/usr/lib64` do
not exist. Only the `filesystem` recipe creates them. forge removes those paths from any other
package when they are empty, and fails the build when they hold something: install into
`/usr/bin` and `/usr/lib` instead (`HOST_ARGS` already says so to autotools).

## The build key

A package is stored as `out/pkgs/<name>-<key>.tar.zst`. The key is a sha256 of:

- every file in the recipe's folder and in its `local` folder (except `.DS_Store` and `target/`),
- the keys of its dependencies,
- `FORGE_ABI`, a constant in forge bumped when the build environment changes in a way recipes cannot
  see.

So editing a recipe, or any file in its folder, rebuilds it and everything that depends on it, and
nothing else.

## Writing a new recipe

1. Copy a recipe that uses the same build system: `xz` (autotools), `libdrm` (meson), `zlib` (plain
   configure), `eqos-desktop` (Rust, from this repository).
2. Pin the source. Download it, find the project's published checksum or signature, and write in the
   comment how you checked it.
3. Install into `/usr` only, with no static libraries or documentation (`strip_dev` in the image
   drops what slips through).
4. End with a check for what the system will need from the package.
5. `./eqos build <name>`, then put it in an image and `./eqos test` it. The [Tutorial](Tutorial)
   walks through all of it.
