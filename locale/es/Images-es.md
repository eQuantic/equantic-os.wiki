# Imágenes

> 🌐 Esta página en: [English](Images) · [Português](Images-pt-BR) · **Español** · [Français](Images-fr) · [Deutsch](Images-de)

Una **imagen** es un sistema arrancable hecho de paquetes: `images/<name>/image.toml` dice qué recetas
entran, en qué orden, con qué archivos encima y con qué línea de comandos del kernel, y cómo se prueba
su boot.

## Las imágenes

| Imagen | PID 1 | Arranca desde | Su prueba pasa cuando |
|---|---|---|---|
| `minimal` | un script de shell de busybox | initramfs | `/init` ejecuta glibc por sí mismo |
| `base` | systemd | initramfs | `systemctl is-system-running --wait` dice `running`: ninguna unidad falló, y el bus del sistema y logind están activos |
| `disk` | systemd | un disco GPT, mediante UEFI | como `base`, más `/usr` es erofs desde un slot usr, la raíz es ext4, systemd-boot lo arrancó y DHCP dio una dirección; después sus [escenarios de actualización](Updates-es#los-escenarios) |
| `desktop` | systemd | initramfs | como `base`, más [el compositor](Graphics-es) en una sesión de logind en seat0 y la VT 1, dibujando con OpenGL ES, su barra superior y su dock sobre cristal, con su tinte siguiendo lo que hay detrás de ellos, las ventanas de tres clientes (wl_shm, linux-dmabuf, EGL) en sus marcos, el puntero y el clic, aplicaciones alternadas desde el dock, dos ventanas lado a lado desde el snap assist, redimensionadas juntas por el lado que comparten, y una ventana arrastrada, cerrada, acoplada a una mitad y a un cuarto y sacada de nuevo arrastrándola, atraída contra un lado con su guía y apartada de él arrastrándola con Alt pulsado, minimizada al dock y de vuelta, maximizada y restaurada, colocada desde el menú de ventana de su control de maximizar y con las teclas de Super, cada uno comprobado en la pantalla |

Cada una se apoya en la de arriba, y cada una existe porque demuestra algo que las demás no.

## image.toml

```toml
name = "base"
kernel = "linux"
# busybox before systemd: where both ship a tool (init, poweroff, halt...)
# systemd's must win.
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Campo | Significado |
|---|---|
| `name` | debe ser el nombre de la carpeta |
| `kernel` | la receta que instala `/boot/vmlinuz` |
| `packages` | recetas descomprimidas en el sistema de archivos raíz, **en este orden**: un paquete posterior sobrescribe los archivos de uno anterior |
| `cmdline` | la línea de comandos del kernel; en una imagen de disco `@VERSION@` se convierte en la versión de la imagen |
| `overlays` | carpetas, relativas a `images/`, copiadas en orden sobre el sistema de archivos raíz; por defecto es el `overlay/` propio de la imagen |
| `strip_dev` | elimina headers, bibliotecas estáticas y archivos objeto, páginas man e info, y documentación |
| `[disk]` | presente en una [imagen de disco GPT](DiskLayout-es); ausente en un kernel con initramfs |
| `[test]` | la prueba de un solo boot ([Pruebas](Testing-es)) |
| `[[scenario]]` | pruebas de varios boots de una imagen de disco ([Actualizaciones](Updates-es#los-escenarios)) |

Se construye cada dependencia de un paquete listado, pero en la imagen solo entran los paquetes
listados. Una biblioteca que algún paquete necesita en tiempo de ejecución también debe listarse: la
imagen `disk` lista zlib, xz, OpenSSL y curl porque systemd-sysupdate las carga.

## Overlays

Un overlay es un árbol de archivos copiado sobre el sistema de archivos raíz después de los paquetes:
unidades, presets, scripts, configuración. Las imágenes los comparten: `disk` y `desktop` parten ambas
de `base/overlay` y añaden los suyos.

forge comprueba con `sh -n` cada script de shell de un overlay antes de copiarlo: un script que no se
puede analizar hace fallar el build, en lugar de fallar en el boot y dejar a una prueba esperando hasta
agotar su timeout.

Una imagen contiene solo código x86_64. Cuando sus paquetes y overlays están en su sitio, forge lee la
cabecera de cada archivo del sistema de archivos raíz y falla cuando un archivo ELF está construido
para otra máquina, nombrándolo: una herramienta construida para la máquina de build (`llvm-native`) o
una biblioteca de la toolbox llegaría a la imagen y solo fallaría cuando algo la ejecutara. El firmware
de los dispositivos, en `/usr/lib/firmware`, queda fuera: es código para los procesadores de los propios dispositivos.

Lo que contiene `base/overlay`:

| Archivo | Por qué |
|---|---|
| `/init` | un enlace a systemd, para arrancar desde un initramfs |
| `etc/systemd/system/default.target` | `multi-user.target` |
| `getty.target`, `systemd-firstboot.service` | enmascarados: todavía no hay `agetty`, y las preguntas del primer boot serán el onboarding de eQuanticOS |
| `equanticos-console.service` | un shell de root en la consola serie, fuera de los boots de prueba |
| `equanticos-boot-check.service` y `usr/lib/equanticos/boot-check` | informa del estado del boot en la consola ([Pruebas](Testing-es#boot-check)) |
| `usr/lib/systemd/system-preset/` | qué unidades están habilitadas ([más abajo](#presets)) |
| `usr/lib/systemd/network/89-equanticos-ethernet.network` | DHCP en redes cableadas ([Red y confianza](NetworkAndTrust-es)) |
| `etc/nsswitch.conf` | búsquedas de nombres mediante systemd-resolved |

Lo que añade `desktop/overlay`:

| Archivo | Por qué |
|---|---|
| `etc/equanticos/expect-desktop` | los datos de escritorio de `boot-check`, en un boot de prueba ([Pruebas](Testing-es#boot-check)) |
| `multi-user.target.wants/eqos-compositor.service` | el compositor arranca en cada boot |
| `equanticos-session.service` | fuera de un boot de prueba, una vez que el compositor está listo, entrega su socket Wayland al gestor de usuario de la sesión y arranca allí `equanticos-session.target` |
| `etc/systemd/user/equanticos-session.target` | el target propio de la sesión: se vincula a `graphical-session.target` y quiere `xdg-desktop-autostart.target` |
| `etc/xdg/autostart/eqos-probe-client.desktop`, `eqos-probe-dmabuf.desktop` | las ventanas que abre un boot interactivo, convertidas en unidades de usuario por el generador de autostart XDG de systemd: la del probe de software y después la del probe dma-buf |
| `etc/systemd/user/app-eqos\x2dprobe\x2ddmabuf@autostart.service.d/` | abre la ventana dma-buf una vez dibujada la de software, para que quede encima de la más grande |

Así, `./eqos run desktop --display` ([Comandos](Commands-es#run)) muestra la barra superior, el dock
con dos aplicaciones y sus dos ventanas. Un boot de prueba no arranca ninguna de ellas: sus propios
clientes, arrancados por `boot-check`, son las únicas ventanas, en el orden en que la prueba los
maneja.

### Presets

systemd habilita unidades en el primer boot a partir de presets, y no incluye un `disable *` final:
sin uno, el primer boot habilitaría todas las unidades que tienen una sección `[Install]`, incluidos
los timers de actualización y reinicio automáticos. `99-equanticos-default.preset` es ese `disable *`,
de modo que una unidad solo corre cuando un preset o un overlay la habilita. `10-equanticos.preset`
deshabilita `systemd-networkd-wait-online`, para que el boot nunca espere a la red.

## Cómo se ensambla una imagen

`./eqos image <name>` construye todos los paquetes que necesita y después:

- **Kernel e initramfs** (`minimal`, `base`, `desktop`): los paquetes y los overlays se descomprimen en
  un árbol, que se convierte en `out/images/<name>/initramfs.cpio.gz` junto a `vmlinuz`.
- **Disco** (`disk`): el mismo árbol se divide en `/usr` y el resto, `/usr` se convierte en una imagen
  erofs, se construyen un initrd de systemd y una UKI, y systemd-repart escribe un disco GPT,
  `out/images/disk/disk.raw`. [Disposición del disco](DiskLayout-es) lo cuenta entero.

Las herramientas que escriben sistemas de archivos (systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat,
systemd-sysusers) vienen de la toolbox. Solo escriben archivos; ninguna viaja en la imagen.
