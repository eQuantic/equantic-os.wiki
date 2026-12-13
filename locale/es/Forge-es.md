# Forge

> 🌐 Esta página en: [English](Forge) · [Português](Forge-pt-BR) · **Español** · [Français](Forge-fr) · [Deutsch](Forge-de)

**forge** es la herramienta de build de eQuanticOS, escrita en Rust, en `forge/`. Construye recetas
como paquetes, ensambla paquetes como imágenes, arranca las imágenes en QEMU y juzga el resultado.
`./eqos` la construye y la ejecuta dentro de la [toolbox](Toolbox-es); esta página explica cómo está
construida por dentro.

## Módulos

| Archivo | Hace |
|---|---|
| `main.rs` | la línea de comandos: `list`, `build`, `image`, `run`, `test` |
| `recipe.rs` | carga `recipes/*/recipe.toml`, comprueba dependencias, las ordena, calcula las claves de build |
| `build.rs` | construye una receta: fetch, sysroot, archivos de toolchain, el script de build, la comprobación del `/usr` unificado, el paquete |
| `image.rs` | carga `image.toml`, ensambla imágenes initramfs y de disco, construye releases de actualización |
| `boot.rs` | ejecuta QEMU: interactivo, pruebas de un solo boot, escenarios con el servidor de actualizaciones |
| `display.rs` | ejecuta los pasos de pantalla mediante QMP: lee la pantalla de vuelta y comprueba píxeles, mueve el puntero, hace clic |
| `keys.rs` | claves de firma de desarrollo, firmas de manifiestos, la CA de prueba |
| `util.rs` | pequeñas utilidades compartidas: ejecutar comandos, hashing, descomprimir |

## Dónde trabaja

forge corre desde la raíz del repositorio (o `FORGE_ROOT`). Escribe:

| Ruta | Qué |
|---|---|
| `out/sources/` | descargas, verificadas una vez |
| `out/pkgs/` | paquetes, `<name>-<key>.tar.zst` |
| `out/logs/` | el log del último build de cada receta |
| `out/images/` | imágenes ensambladas, logs de boot, capturas de pantalla, releases de actualización |
| `out/keys/` | claves ([Actualizaciones](Updates-es#claves)) |
| `FORGE_WORK` | espacio temporal para builds y ensamblado de imágenes; `eqos` lo apunta a un tmpfs |

Los paquetes son tarballs zstd y no carpetas porque el volumen del host puede no distinguir mayúsculas
de minúsculas (el valor por defecto de macOS), y los headers del kernel tienen archivos cuyos nombres
difieren solo en las mayúsculas. Todo lo que necesita nombres sensibles a mayúsculas se queda dentro
del tmpfs o dentro de un tarball.

## Construir una receta

Para cada receta en orden de dependencias, salvo que su paquete ya exista:

1. **Fetch.** Descarga la fuente una vez en `out/sources/`, la rechaza si su sha256 no coincide y la
   descomprime sin su directorio superior (o la copia, cuando `unpack = false`). Una fuente `local` se
   copia desde el repositorio.
2. **Sysroot.** Descomprime el paquete de cada dependencia, de forma recursiva, en una carpeta de
   sysroot.
3. **Archivos de toolchain.** Escribe `toolchain.env` y `meson-cross.ini`, ambos apuntando a los
   compiladores cruzados y al sysroot.
4. **Build.** Ejecuta el script de la receta bajo `bash -e -u -o pipefail` con las
   [variables](Recipes-es#lo-que-recibe-el-script-de-build), toda la salida en `out/logs/<name>.log`.
   Si falla, imprime las últimas 60 líneas.
5. **Comprobación.** Rechaza las rutas reservadas (`bin`, `sbin`, `lib`, `lib64`, `usr/sbin`,
   `usr/lib64`) salvo que la receta sea `filesystem`: las elimina cuando están vacías y falla cuando
   contienen algo.
6. **Empaquetado.** Hace tar y zstd de `DESTDIR` como paquete.

La clave es un sha256 de los archivos de la receta, las claves de sus dependencias y `FORGE_ABI`
([Recetas](Recipes-es#la-clave-de-build)).

## Ensamblar una imagen

[Imágenes](Images-es#cómo-se-ensambla-una-imagen) y
[Disposición del disco](DiskLayout-es#cómo-se-construye-el-disco) describen los pasos. Tres detalles
importan al cambiarlos:

- Una imagen de disco rechaza las definiciones de repart con un `Type=usr` o `Type=root` a secas, que
  significarían la arquitectura de la máquina de build.
- `systemd-repart` corre con `TMPDIR` en el tmpfs de trabajo; por defecto escribiría sus archivos
  temporales en la capa propia del contenedor.
- Los scripts de shell (`#!/bin/sh`) de cada overlay se comprueban con `sh -n` antes de copiarse, de
  modo que un script que no se puede analizar hace fallar la imagen, no el boot.

## Arrancar y juzgar

`boot.rs` construye una única línea de comandos de QEMU para todos los usos: q35, `-cpu max`, 1 GiB,
dos CPU, `-nographic` con la consola serie en stdio. Una imagen de disco añade el código de OVMF y una
copia de su almacén de variables, el disco como virtio, cadenas SMBIOS para credenciales y línea de
comandos adicional, y `-snapshot` para las pruebas. Una prueba con pasos de pantalla añade virtio-gpu, `-vga
none`, una tableta y un teclado virtio, y un socket QMP.

`watch` lee stdout y stderr línea a línea, escribe cada una en el log, falla al instante ante un texto
de `fail`, avanza por los pasos esperados en orden, ejecuta cada paso de pantalla cuando aparece
su línea, y exige que QEMU termine limpiamente tras el último paso, con todos los pasos de pantalla
hechos. Un timeout nombra el paso que esperaba.

Para los escenarios, forge construye primero cada release (un `/usr` erofs con los overlays de la
release y su UKI), escribe `SHA256SUMS`, lo firma con la clave del escenario, opcionalmente corrompe
cada imagen de `/usr`, y sirve la carpeta por HTTPS desde un pequeño servidor Python en el puerto 8443
mientras dura el escenario.

## Claves

`keys.rs` genera las claves en el primer uso y guarda sus mitades secretas en `out/keys/` con modo
0600. gpg corre con un home en el tmpfs de trabajo, creado de nuevo cada vez a partir de la clave
exportada, de modo que ningún socket de agente ni llavero se queda en el disco del host. Firma con
claves ed25519 y exporta llaveros públicos para las imágenes. La CA de prueba y el certificado del
servidor son P-256, hechos con openssl, con el certificado válido para la IP `10.0.2.2`.
