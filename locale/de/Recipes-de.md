# Rezepte

> 🌐 Diese Seite auf: [English](Recipes) · [Português](Recipes-pt-BR) · [Español](Recipes-es) · [Français](Recipes-fr) · **Deutsch**

Ein **Rezept** baut eine Komponente aus dem Quellcode. Es ist ein Ordner, `recipes/<name>/`, der eine
`recipe.toml` enthält und jede Datei, die der Build liest (eine Kernel-Konfiguration, einen Patch,
eine C-Datei). forge macht daraus ein **Paket**: einen Tarball dessen, was der Build installiert hat,
der wiederverwendet wird, bis sich das Rezept ändert.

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

| Feld | Bedeutung |
|---|---|
| `name` | muss der Name des Ordners sein |
| `version` | die Upstream-Version, in der Build-Ausgabe angezeigt; sie entscheidet nicht über Neubuilds, das tut der [Key](#der-build-key) |
| `depends` | Rezepte, deren Pakete dieser Build kompiliert und gegen die er linkt |
| `build` | ein Bash-Skript, ausgeführt mit `-e -u -o pipefail`: Der erste fehlschlagende Befehl lässt den Build scheitern |
| `[source]` | was heruntergeladen wird: `url`, `sha256` und optional `file` und `unpack` |
| `local` | statt `[source]`: ein Ordner dieses Repositorys, der gebaut wird, z. B. `"desktop"` |

`build` steht **vor** `[source]`: In TOML gehört alles nach einem Tabellenkopf zu dieser Tabelle.

### Die Quelle

forge lädt die Datei einmal nach `out/sources/` herunter und weist sie zurück, wenn ihr sha256 nicht
übereinstimmt. Eine Quelle wird in den Quellordner des Builds entpackt, mit entferntem obersten
Verzeichnis, sodass das Skript dort beginnt, wo `./configure` oder `meson.build` liegt.

- `file` benennt den Download, wenn das letzte Segment der URL ein schlechter Name ist:
  GitHub-Tag-Archive heißen alle `v<version>.tar.gz`.
- `unpack = false` kopiert eine einzelne Datei, statt sie zu entpacken (`ca-certificates` ist eine
  einzige `.pem`).
- `local = "<Ordner>"` baut Code, der in diesem Repository liegt, statt heruntergeladen zu werden: Der
  Ordner wird (ohne `target/`) als Quelle hineinkopiert, und jede Datei darin gehört zum
  [Key](#der-build-key). `eqos-desktop` baut auf diese Weise den Cargo-Workspace `desktop/`.
- Weder `[source]` noch `local` ist ein Rezept, das nur aus seinem eigenen Ordner baut: `filesystem`
  erzeugt das Root-Layout aus dem Nichts.

Der Kommentar über `[source]` sagt, woher die Checksumme stammt. Das ist eine Regel, keine Gewohnheit:
ein sha256 aus der signierten oder veröffentlichten Checksumme des Projekts oder, wenn das Projekt
keine veröffentlicht, wie die Datei stattdessen geprüft wurde (eine Signatur, ein signierter Tag, zwei
Mirrors, die übereinstimmen). [Pakete](Packages-de) listet jede auf.

## Was das Build-Skript bekommt

Das Skript läuft in einem frischen Ordner im tmpfs der Toolbox, mit der entpackten Quelle als
Arbeitsverzeichnis und diesen gesetzten Variablen:

| Variable | Wert |
|---|---|
| `SRC` | der Quellordner (das Arbeitsverzeichnis) |
| `SYSROOT` | das Paket jeder Abhängigkeit entpackt: das, wogegen der Build kompiliert und linkt |
| `DESTDIR` | wohin installiert wird; es wird zum Paket |
| `FILES` | der eigene Ordner des Rezepts, für seine Patches, Konfigurationen und Quelldateien |
| `TARGET` | `x86_64-linux-gnu` |
| `CROSS_COMPILE` | `x86_64-linux-gnu-` |
| `JOBS` | die Anzahl der CPUs |
| `PKG_NAME`, `PKG_VERSION` | Name und Version des Rezepts |
| `TOOLCHAIN_ENV` | eine Datei, die für Autotools und einfache Makefiles per source geladen wird |
| `MESON_CROSS_FILE` | eine meson-Cross-Datei |
| `CMAKE_CROSS_TOOLCHAIN` | eine CMake-Toolchain-Datei |

Builds kompilieren per Cross-Compiling: Der Build-Rechner führt nie ein Ziel-Binary aus. Zwei
Opt-in-Dateien richten ein Build-System auf das Ziel und den Sysroot aus:

- `. "$TOOLCHAIN_ENV"` setzt `CC` und `CXX` (die Cross-Compiler mit `--sysroot`), die binutils,
  pkg-config nur auf den Sysroot gerichtet, und `HOST_ARGS` für Autotools (`--host`, `--prefix=/usr`,
  `--libdir=/usr/lib`, `--sbindir=/usr/bin`...).
- `meson setup build --cross-file "$MESON_CROSS_FILE"` tut dasselbe für meson.
- `cmake -DCMAKE_TOOLCHAIN_FILE="$CMAKE_CROSS_TOOLCHAIN"` tut dasselbe für CMake: die x86_64-Compiler,
  den Sysroot, und Suchen nach Bibliotheken und Headern nur im Sysroot. Sie wird unter ihrem eigenen
  Namen exportiert, nicht als `CMAKE_TOOLCHAIN_FILE`, das CMake von selbst aus der Umgebung läse und
  auch auf ein für den Build-Rechner gebautes Werkzeug anwendete.
- Für Rust setzt `TOOLCHAIN_ENV` außerdem `CARGO_BUILD_TARGET=x86_64-unknown-linux-gnu`, den
  Cross-gcc als Linker mit `--sysroot`, `CARGO_TARGET_DIR` im Scratch-Ordner des Builds und
  `PKG_CONFIG_ALLOW_CROSS=1`, sodass `cargo build --release --locked` für das Ziel baut und gegen den
  Sysroot linkt. Crates kommen von crates.io, wie `Cargo.lock` sie festlegt, und cargo prüft jedes gegen
  sein sha256.

Sie sind Opt-in, weil manche Builds auch den eigenen Compiler des Build-Rechners brauchen: Die
Host-Werkzeuge des Kernels zum Beispiel müssen die Bibliotheken der Toolbox finden.

## Laut scheitern

Ein Build kann gelingen und trotzdem falsch sein: Kconfig verwirft eine Option, deren Abhängigkeit
fehlt, ein configure-Skript deaktiviert stillschweigend ein Feature, das es nicht finden konnte, ein
Linker nimmt die Bibliothek des Build-Rechners. Überall dort, wo das passieren kann, endet das Rezept
mit einer Prüfung, die den Build scheitern lässt:

```bash
test -e "$DESTDIR/usr/lib/libinput.so.10"
```

Das Rezept `linux` vergleicht die endgültige `.config` mit jeder Option, die es angefordert hat.
`busybox` prüft, dass sein Binary x86_64 ist und unseren dynamischen Loader lädt. `curl` prüft, dass
HTTPS enthalten ist. Ein Scheitern dort ist billig; derselbe Defekt, beim Boot gefunden, ist es nicht.

## Merged /usr

`/bin`, `/sbin`, `/lib` und `/lib64` sind Symlinks nach `/usr`, und `/usr/sbin` und `/usr/lib64`
existieren nicht. Nur das Rezept `filesystem` legt sie an. forge entfernt diese Pfade aus jedem
anderen Paket, wenn sie leer sind, und lässt den Build scheitern, wenn sie etwas enthalten:
Installieren Sie stattdessen nach `/usr/bin` und `/usr/lib` (`HOST_ARGS` sagt das Autotools bereits).

## Der Build-Key

Ein Paket wird als `out/pkgs/<name>-<key>.tar.zst` gespeichert. Der Key ist ein sha256 aus:

- jeder Datei im Ordner des Rezepts und in seinem `local`-Ordner (außer `.DS_Store` und `target/`),
- den Keys seiner Abhängigkeiten,
- `FORGE_ABI`, einer Konstante in forge, die erhöht wird, wenn sich die Build-Umgebung auf eine Weise
  ändert, die Rezepte nicht sehen können.

Das Bearbeiten eines Rezepts oder einer beliebigen Datei in seinem Ordner baut es also neu, samt
allem, was davon abhängt, und sonst nichts.

## Ein neues Rezept schreiben

1. Kopieren Sie ein Rezept, das dasselbe Build-System verwendet: `xz` (Autotools), `libdrm` (meson),
   `zlib` (einfaches configure), `eqos-desktop` (Rust, aus diesem Repository).
2. Legen Sie die Quelle fest. Laden Sie sie herunter, finden Sie die veröffentlichte Checksumme oder
   Signatur des Projekts und schreiben Sie in den Kommentar, wie Sie sie geprüft haben.
3. Installieren Sie nur nach `/usr`, ohne statische Bibliotheken oder Dokumentation (`strip_dev` im
   Image entfernt, was durchrutscht).
4. Enden Sie mit einer Prüfung dessen, was das System vom Paket brauchen wird.
5. `./eqos build <name>`, dann in ein Image aufnehmen und mit `./eqos test` testen. Das
   [Tutorial](Tutorial-de) führt durch alles.
