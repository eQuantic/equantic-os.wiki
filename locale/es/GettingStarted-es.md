# Primeros pasos

> 🌐 Esta página en: [English](GettingStarted) · [Português](GettingStarted-pt-BR) · **Español** · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

## Lo que necesitas

- **Docker.** Todo lo demás (los compiladores cruzados, Rust, meson, QEMU, el firmware UEFI) corre
  dentro del contenedor de build, la [toolbox](Toolbox-es).
- Unos **20 GB** libres para descargas, paquetes e imágenes, y una máquina con al menos 16 GB de
  memoria: los builds corren en un tmpfs de 12 GB dentro del contenedor.

El host puede ser un Mac con Apple Silicon. La toolbox corre de forma nativa en la arquitectura del
host y compila de forma cruzada a x86_64, lo que es mucho más rápido que emular x86_64.

## Obtén el código fuente

```bash
git clone git@github.com:eQuantic/equantic-os.git
```

```bash
cd equantic-os
```

## El primer build

```bash
./eqos test minimal
```

La primera ejecución construye la imagen de la toolbox y después todos los componentes que necesita la
imagen `minimal`: el kernel Linux, glibc y busybox. La primera vez tarda un rato (el kernel y glibc
son la mayor parte). Después forge los empaqueta en un initramfs, lo arranca en QEMU y vigila la
consola serie:

```
  test    equanticos.test=1
          | EQUANTICOS_BOOT_OK ...
  step 1/1  EQUANTICOS_BOOT_OK ...
  PASS
```

`PASS` significa que la imagen imprimió su marcador de éxito y después se apagó sola. Cualquier otra
cosa (un kernel panic, un marcador de fallo, un timeout) hace fallar el comando con la línea que lo
provocó.

Una segunda ejecución tarda segundos: un componente solo se reconstruye cuando cambia su receta o algo
de lo que depende ([cómo se decide](Recipes-es#la-clave-de-build)).

## Las demás imágenes

| Imagen | Qué arranca | Primera ejecución |
|---|---|---|
| `minimal` | un script de shell de busybox como PID 1, desde un initramfs | kernel, glibc, busybox |
| `base` | systemd como PID 1, desde un initramfs | añade util-linux, systemd y dbus-broker |
| `disk` | un disco GPT mediante UEFI, con slots A/B de `/usr`, y después los escenarios de actualización | añade TLS, curl, GnuPG; unos 5 minutos de boots |
| `desktop` | `base` más el compositor y un cliente Wayland, manejados con el puntero y comprobados en la pantalla | añade Mesa, libinput, xkbcommon, seatd y el compositor (Rust) |

```bash
./eqos test base
```

```bash
./eqos test disk
```

[Imágenes](Images-es) describe cada una, y [Pruebas](Testing-es) lo que comprueba cada prueba.

## Arrancar una tú mismo

```bash
./eqos run base
```

La consola serie llega a tu terminal. Fuera de un boot de prueba hay un shell de root en ella. `Ctrl-A
X` cierra QEMU.

`./eqos run disk` arranca la imagen de disco de verdad: a diferencia de un boot de prueba, lo que
cambia en el disco se queda.

### Probar el escritorio

```bash
./eqos run desktop --display
```

Antes del boot, el comando imprime la dirección de la pantalla y una contraseña creada para este boot.
En un Mac, ejecuta la línea `open` que imprime: la pantalla se abre en Compartir pantalla. En otros
sistemas sirve cualquier visor VNC. Cuando el log del boot ya haya desplazado esas líneas fuera de la
vista, `./eqos screen` en otra terminal la vuelve a abrir.

El escritorio muestra su barra superior, su dock y dos ventanas para probar: arrastra una por su
barra, acóplala a un lado o a una esquina, redimensiónala desde un borde, minimízala al dock y tráela
de vuelta. Cerrar una ventana termina su aplicación hasta el siguiente boot. La consola se queda en el
terminal, con su shell de root, y `Ctrl-A X` cierra QEMU.

## Dónde queda cada cosa

Todo lo que forge produce va a `out/`, que nunca se commitea:

| Ruta | Qué |
|---|---|
| `out/sources/` | tarballs de código fuente descargados, conservados tras la primera descarga |
| `out/pkgs/` | paquetes construidos, `<name>-<key>.tar.zst` |
| `out/logs/` | la salida completa del último build de cada receta |
| `out/images/<image>/` | el kernel, initramfs o disco, los logs de boot y las capturas de pantalla |
| `out/keys/` | claves de firma de desarrollo y la CA de prueba ([Actualizaciones](Updates-es#claves)) |

Cuando una receta falla, forge imprime las últimas líneas de su log, y el log completo está en
`out/logs/<recipe>.log`.

## Siguiente

El [Tutorial](Tutorial-es) añade un componente al sistema y lo demuestra con un boot.
