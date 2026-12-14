# Recetas

> 🌐 Esta página en: [English](Recipes) · [Português](Recipes-pt-BR) · **Español** · [Français](Recipes-fr) · [Deutsch](Recipes-de)

Una **receta** construye un componente a partir del código fuente. Es una carpeta, `recipes/<name>/`,
que contiene un `recipe.toml` y cualquier archivo que lea el build (una configuración del kernel, un
patch, un archivo C). forge la convierte en un **paquete**: un tarball de lo que instaló el build,
que se reutiliza hasta que la receta cambia.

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
| `name` | debe ser el nombre de la carpeta |
| `version` | la versión de upstream, que se muestra en la salida del build; no decide las reconstrucciones, las decide la [clave](#la-clave-de-build) |
| `depends` | recetas cuyos paquetes compila y enlaza este build |
| `build` | un script de bash, ejecutado con `-e -u -o pipefail`: el primer comando que falla hace fallar el build |
| `[source]` | qué descargar: `url`, `sha256` y, opcionalmente, `file` y `unpack` |
| `local` | en lugar de `[source]`: una carpeta de este repositorio que construir, p. ej. `"desktop"` |

`build` va **antes** de `[source]`: en TOML, todo lo que sigue a la cabecera de una tabla pertenece a
esa tabla.

### La fuente

forge descarga el archivo una sola vez en `out/sources/` y lo rechaza si su sha256 no coincide. La
fuente se descomprime en la carpeta de fuentes del build sin su directorio superior, de modo que el
script empieza donde está `./configure` o `meson.build`.

- `file` da nombre a la descarga cuando el último segmento de la URL es un mal nombre: los archivos de
  tags de GitHub se llaman todos `v<version>.tar.gz`.
- `unpack = false` copia un único archivo en lugar de descomprimirlo (`ca-certificates` es un solo
  `.pem`).
- `local = "<folder>"` construye código guardado en este repositorio en lugar de descargado: la carpeta
  se copia como fuente (sin `target/`), y cada archivo que contiene forma parte de la
  [clave](#la-clave-de-build). `eqos-desktop` construye así el workspace de Cargo `desktop/`.
- Sin `[source]` ni `local` es una receta que se construye solo desde su propia carpeta: `filesystem`
  crea el layout de la raíz desde la nada.

El comentario sobre `[source]` dice de dónde salió el checksum. Eso es una regla, no una costumbre: un
sha256 tomado del checksum firmado o publicado por el proyecto o, cuando el proyecto no publica
ninguno, cómo se comprobó el archivo en su lugar (una firma, un tag firmado, dos mirrors que
coinciden). [Paquetes](Packages-es) los lista todos.

## Lo que recibe el script de build

El script corre en una carpeta nueva en el tmpfs de la toolbox, con la fuente descomprimida como
directorio de trabajo y estas variables definidas:

| Variable | Valor |
|---|---|
| `SRC` | la carpeta de fuentes (el directorio de trabajo) |
| `SYSROOT` | el paquete de cada dependencia descomprimido: contra lo que el build compila y enlaza |
| `DESTDIR` | dónde instalar; se convierte en el paquete |
| `FILES` | la carpeta propia de la receta, para sus patches, configuraciones y archivos fuente |
| `TARGET` | `x86_64-linux-gnu` |
| `CROSS_COMPILE` | `x86_64-linux-gnu-` |
| `JOBS` | el número de CPUs |
| `PKG_NAME`, `PKG_VERSION` | el nombre y la versión de la receta |
| `TOOLCHAIN_ENV` | un archivo para cargar con `source` en autotools y makefiles simples |
| `MESON_CROSS_FILE` | un archivo cross de meson |
| `CMAKE_CROSS_TOOLCHAIN` | un archivo de toolchain de CMake |

Los builds se compilan de forma cruzada: la máquina de build nunca ejecuta un binario del destino. Dos
archivos opcionales apuntan un sistema de build al destino y al sysroot:

- `. "$TOOLCHAIN_ENV"` fija `CC` y `CXX` (los compiladores cruzados con `--sysroot`), los binutils,
  pkg-config apuntando solo al sysroot, y `HOST_ARGS` para autotools (`--host`, `--prefix=/usr`,
  `--libdir=/usr/lib`, `--sbindir=/usr/bin`...).
- `meson setup build --cross-file "$MESON_CROSS_FILE"` hace lo mismo para meson.
- `cmake -DCMAKE_TOOLCHAIN_FILE="$CMAKE_CROSS_TOOLCHAIN"` hace lo mismo para CMake: los compiladores
  x86_64, el sysroot, y búsquedas de bibliotecas y cabeceras solo en el sysroot. Se exporta con su
  propio nombre, no como `CMAKE_TOOLCHAIN_FILE`, que CMake leería del entorno por su cuenta y aplicaría
  también a una herramienta construida para la máquina de build.
- Para Rust, `TOOLCHAIN_ENV` fija además `CARGO_BUILD_TARGET=x86_64-unknown-linux-gnu`, el gcc cruzado
  como linker con `--sysroot`, `CARGO_TARGET_DIR` en la carpeta de trabajo del build y
  `PKG_CONFIG_ALLOW_CROSS=1`, de modo que `cargo build --release --locked` compila para el destino y
  enlaza contra el sysroot. Los crates vienen de crates.io tal como los fija `Cargo.lock`, y cargo
  comprueba cada uno contra su sha256.

Son opcionales porque algunos builds necesitan también el compilador propio de la máquina de build: las
herramientas de host del kernel, por ejemplo, deben encontrar las bibliotecas de la toolbox.

## Fallar en voz alta

Un build puede tener éxito y aun así estar mal: Kconfig descarta una opción cuya dependencia falta, un
script configure desactiva en silencio una funcionalidad que no pudo encontrar, un linker elige la
biblioteca de la máquina de build. Dondequiera que pueda ocurrir eso, la receta termina con una
comprobación que hace fallar el build:

```bash
test -e "$DESTDIR/usr/lib/libinput.so.10"
```

La receta `linux` compara el `.config` final con cada opción que pidió. `busybox` comprueba que su
binario es x86_64 y carga nuestro cargador dinámico. `curl` comprueba que HTTPS está incluido. Un
fallo ahí sale barato; el mismo defecto descubierto en el boot no.

## /usr unificado

`/bin`, `/sbin`, `/lib` y `/lib64` son enlaces simbólicos a `/usr`, y `/usr/sbin` y `/usr/lib64` no
existen. Solo la receta `filesystem` los crea. forge elimina esas rutas de cualquier otro paquete
cuando están vacías, y hace fallar el build cuando contienen algo: instala en `/usr/bin` y
`/usr/lib` en su lugar (`HOST_ARGS` ya se lo indica así a autotools).

## La clave de build

Un paquete se guarda como `out/pkgs/<name>-<key>.tar.zst`. La clave es un sha256 de:

- cada archivo de la carpeta de la receta y de su carpeta `local` (salvo `.DS_Store` y `target/`),
- las claves de sus dependencias,
- `FORGE_ABI`, una constante de forge que se incrementa cuando el entorno de build cambia de un modo
  que las recetas no pueden ver.

Así, editar una receta, o cualquier archivo de su carpeta, la reconstruye a ella y a todo lo que
depende de ella, y nada más.

## Escribir una receta nueva

1. Copia una receta que use el mismo sistema de build: `xz` (autotools), `libdrm` (meson), `zlib`
   (configure simple), `eqos-desktop` (Rust, de este repositorio).
2. Fija la fuente. Descárgala, busca el checksum o la firma publicados por el proyecto, y escribe en
   el comentario cómo la comprobaste.
3. Instala solo en `/usr`, sin bibliotecas estáticas ni documentación (`strip_dev` en la imagen
   elimina lo que se cuele).
4. Termina con una comprobación de lo que el sistema necesitará del paquete.
5. `./eqos build <name>`, después ponla en una imagen y haz `./eqos test`. El [Tutorial](Tutorial-es)
   recorre todo el proceso.
