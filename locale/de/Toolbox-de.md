# Toolbox

> 🌐 Diese Seite auf: [English](Toolbox) · [Português](Toolbox-pt-BR) · [Español](Toolbox-es) · [Français](Toolbox-fr) · **Deutsch**

Die **Toolbox** ist der Container, in dem jeder Build, jedes Image und jeder Boot läuft, definiert in
`toolbox/Containerfile`. Deshalb braucht der Host nichts außer Docker.

## Was sie ist

Ein Debian-trixie-Image, das nativ auf der Architektur des Hosts läuft (arm64 auf Apple Silicon), mit:

| Gruppe | Pakete |
|---|---|
| Cross-Compiler für x86_64 | `gcc-x86-64-linux-gnu`, `g++-x86-64-linux-gnu`, `binutils-x86-64-linux-gnu` |
| Build-Systeme und ihre Werkzeuge | `build-essential`, `meson`, `ninja-build`, `cmake`, `pkgconf`, `bison`, `flex`, `gawk`, `perl`, `python3`, `gperf`, `texinfo`, `bc` |
| Der Build von systemd | `python3-jinja2`, `python3-pyelftools`, `python3-pefile` |
| Der Build von Mesa | `python3-mako`, `python3-yaml`, `python3-packaging` |
| Wayland-Codegenerierung | `wayland-scanner`, im Containerfile aus demselben Tarball gebaut wie `recipes/wayland` (mit `libexpat1-dev`) |
| Image-Werkzeuge | `systemd-repart`, `systemd-standalone-sysusers`, `erofs-utils`, `e2fsprogs`, `dosfstools`, `mtools`, `fdisk` |
| Booten | `qemu-system-x86`, `ovmf` |
| Schlüssel und TLS | `gnupg`, `openssl` |
| Die Host-Werkzeuge des Kernels | `libelf-dev`, `libssl-dev` |
| Rust, für forge und für Rezepte | `cargo`, `rustc` und `libstd-rust-dev:amd64`, die Standardbibliothek für x86_64-Ziele (amd64 wird nur dafür als Fremdarchitektur hinzugefügt) |
| Archive und Downloads | `cpio`, `xz-utils`, `bzip2`, `zstd`, `gzip`, `file`, `rsync`, `curl`, `ca-certificates`, `git` |

Cross-Builds, die Wayland-Code generieren (wayland selbst, Mesa), brauchen einen `wayland-scanner` in
derselben Version wie die libwayland, gegen die sie bauen; daher baut die Toolbox ihren eigenen aus dem
Release, das das Rezept `wayland` verwendet, geprüft gegen denselben sha256. Das Rezept `wayland`
scheitert, wenn die beiden Versionen auseinanderlaufen.

## Wie eqos sie ausführt

```bash
./eqos test base
```

1. Das Toolbox-Image wird mit `equanticos-toolbox:<first 12 hex of the Containerfile's sha256>`
   getaggt. Ändert sich das Containerfile, ändert sich der Tag, und `eqos` baut das neue Image; nichts
   anderes löst einen Neubau aus.
2. Der Container hängt das Repository unter `/eqos` und ein **12-GB-tmpfs** unter `/work` ein
   (`EQOS_WORK_SIZE` ändert das). Builds und das Zusammensetzen von Images geschehen im tmpfs: Es ist
   schnell, unterscheidet Groß- und Kleinschreibung und belegt keinen Plattenplatz.
3. Cargos Home und Target liegen unter `out/`, sodass forge einmal kompiliert und kompiliert bleibt. In einem Git-Worktree ist `out/` das des Haupt-Checkouts, an seiner Stelle
   eingehängt, sodass ein Worktree jedes bereits gebaute Paket wiederverwendet. Sein forge gehört ihm allein, unter `out/cargo-target-worktrees/<Name>`: Jeder Baum wird unter
   `/eqos` eingehängt, und ein gemeinsamer Build ließe cargo das forge eines Baums für das eines anderen halten.
4. Nur für `run --display` veröffentlicht es den VNC-Port der Toolbox, 5900, auf dem `127.0.0.1` des
   Hosts, nie auf seinen anderen Adressen, unter `EQOS_VNC_PORT`: standardmäßig 5901, da die
   Mac-eigene Bildschirmfreigabe auf 5900 lauscht. Kein anderer Befehl veröffentlicht einen Port,
   sodass zwei Tests, oder ein Test und ein Run, nie um einen konkurrieren.
5. Es führt `cargo build --release` für forge aus, dann forge mit den Argumenten, die `eqos` erhielt.

## Cross-Kompilierung

Die Toolbox führt nie ein Ziel-Binary aus. Rezepte bauen mit den x86_64-Cross-Compilern gegen einen
Sysroot aus unseren eigenen Paketen ([Rezepte](Recipes-de#was-das-build-skript-bekommt)), und QEMU
führt das Ergebnis in Vollsystem-Emulation aus. Auf einem x86_64-Host gilt dasselbe: Die Toolbox ist
dort x86_64, und Builds laufen weiterhin über die Cross-Compiler und den Sysroot, sodass das Ergebnis
dasselbe ist.

## Stage 0

Das GCC der Toolbox ist das von Debian, und `gcc-runtime` kopiert dessen `libgcc_s` und `libstdc++` in Images. Solange
GCC nicht ebenfalls aus dem Quellcode gebaut wird, ist die Version des Compilers Teil jedes Images: Die
Debian-Version der Toolbox anzuheben heißt, alles neu zu bauen, wofür `FORGE_ABI` existiert.

## Aufräumen

Jede Änderung am Containerfile hinterlässt das vorherige Toolbox-Image (1,5 bis 2 GB). Entfernen Sie
die alten:

```bash
docker images equanticos-toolbox
```

```bash
docker rmi equanticos-toolbox:<old tag>
```
