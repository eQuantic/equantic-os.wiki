# Toolbox

> 🌐 Esta página en: [English](Toolbox) · [Português](Toolbox-pt-BR) · **Español** · [Français](Toolbox-fr) · [Deutsch](Toolbox-de)

La **toolbox** es el contenedor en el que corre cada build, imagen y boot, definido en
`toolbox/Containerfile`. Es la razón por la que el host no necesita nada más que Docker.

## Qué es

Una imagen Debian trixie, que corre de forma nativa en la arquitectura del host (arm64 en Apple
Silicon), con:

| Grupo | Paquetes |
|---|---|
| Compiladores cruzados a x86_64 | `gcc-x86-64-linux-gnu`, `g++-x86-64-linux-gnu`, `binutils-x86-64-linux-gnu` |
| Sistemas de build y sus herramientas | `build-essential`, `meson`, `ninja-build`, `cmake`, `pkgconf`, `bison`, `flex`, `gawk`, `perl`, `python3`, `gperf`, `texinfo`, `bc` |
| El build de systemd | `python3-jinja2`, `python3-pyelftools`, `python3-pefile` |
| El build de Mesa | `python3-mako`, `python3-yaml`, `python3-packaging` |
| Generación de código Wayland | `wayland-scanner`, construido en el Containerfile a partir del mismo tarball que `recipes/wayland` (con `libexpat1-dev`) |
| Herramientas de imagen | `systemd-repart`, `systemd-standalone-sysusers`, `erofs-utils`, `e2fsprogs`, `dosfstools`, `mtools`, `fdisk` |
| Arranque | `qemu-system-x86`, `ovmf` |
| Claves y TLS | `gnupg`, `openssl` |
| Las herramientas de host del kernel | `libelf-dev`, `libssl-dev` |
| Rust, para forge y para las recetas | `cargo`, `rustc`, y `libstd-rust-dev:amd64`, la biblioteca estándar para destinos x86_64 (amd64 se añade como arquitectura foránea solo para ella) |
| Archivos y descargas | `cpio`, `xz-utils`, `bzip2`, `zstd`, `gzip`, `file`, `rsync`, `curl`, `ca-certificates`, `git` |

Los builds cruzados que generan código Wayland (wayland mismo, Mesa) necesitan un `wayland-scanner` de
la misma versión que la libwayland contra la que construyen, así que la toolbox construye el suyo a
partir de la release que usa la receta `wayland`, comprobada con el mismo sha256. La receta `wayland`
falla si las dos versiones difieren.

## Cómo la ejecuta eqos

```bash
./eqos test base
```

1. La imagen de la toolbox se etiqueta `equanticos-toolbox:<first 12 hex of the Containerfile's sha256>`.
   Cuando cambia el Containerfile, cambia la etiqueta y `eqos` construye la imagen nueva; nada más
   provoca una reconstrucción.
2. El contenedor monta el repositorio en `/eqos` y un **tmpfs de 12 GB** en `/work`
   (`EQOS_WORK_SIZE` lo cambia). Los builds y el ensamblado de imágenes ocurren en el tmpfs: es
   rápido, distingue mayúsculas de minúsculas y no ocupa espacio en disco.
3. El home y el target de Cargo viven bajo `out/`, así que forge compila una vez y se queda
   compilado. En un git worktree, `out/` es el del checkout principal, montado en su lugar, así que un
   worktree reutiliza todos los paquetes ya construidos. Su forge es propio, en `out/cargo-target-worktrees/<nombre>`: todo árbol se monta en `/eqos`, y un
   build compartido dejaría que cargo tomara el forge de un árbol por el de otro.
4. Solo para `run --display`, publica el puerto VNC de la toolbox, el 5900, en el `127.0.0.1` del
   host, nunca en sus otras direcciones, en `EQOS_VNC_PORT`: el 5901 por defecto, ya que el propio
   Compartir pantalla del Mac escucha en el 5900. Ningún otro comando publica un puerto, así que dos
   pruebas, o una prueba y un run, nunca compiten por uno.
5. Ejecuta `cargo build --release` para forge, y después forge con los argumentos dados a `eqos`.

## Compilación cruzada

La toolbox nunca ejecuta un binario del destino. Las recetas se construyen con los compiladores
cruzados x86_64 contra un sysroot de nuestros propios paquetes
([Recetas](Recipes-es#lo-que-recibe-el-script-de-build)), y QEMU ejecuta el resultado con emulación de
sistema completo. En un host x86_64 ocurre lo mismo: allí la toolbox es x86_64, y los builds siguen
pasando por los compiladores cruzados y el sysroot, así que el resultado es el mismo.

## Stage 0

El GCC de la toolbox es el de Debian, y `gcc-runtime` copia su `libgcc_s` y `libstdc++` en las imágenes. Hasta que
GCC también se construya desde el código fuente, la versión del compilador forma parte de cada imagen:
subir la release de Debian de la toolbox significa reconstruirlo todo, para lo cual existe `FORGE_ABI`.

## Mantenimiento

Cada cambio del Containerfile deja atrás la imagen anterior de la toolbox (de 1,5 a 2 GB). Elimina las
antiguas:

```bash
docker images equanticos-toolbox
```

```bash
docker rmi equanticos-toolbox:<old tag>
```
