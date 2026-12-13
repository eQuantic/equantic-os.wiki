# Gráficos

> 🌐 Esta página en: [English](Graphics) · [Português](Graphics-pt-BR) · **Español** · [Français](Graphics-fr) · [Deutsch](Graphics-de)

El escritorio se construye de abajo arriba, y cada capa se demuestra con lo que llega a la pantalla.
Hoy la capa inferior está lista: los píxeles llegan a la pantalla mediante el modesetting del kernel.
El compositor es el trabajo en curso ([Hoja de ruta](Roadmap-es)).

## Modesetting del kernel

El kernel maneja las pantallas por sí mismo (**KMS**, kernel modesetting): conoce los conectores, sus
modos y los buffers que escanean. `libdrm` es la única biblioteca entre un programa y él.

El kernel se construye con `CONFIG_DRM` y `CONFIG_DRM_VIRTIO_GPU`, la pantalla de QEMU. Los drivers de
las GPU reales, amdgpu primero, llegan con el hito de hardware, junto con su firmware. La receta
`linux` hace fallar el build si Kconfig descarta cualquiera de las dos opciones.

## La prueba: kms-probe

`kms-probe` (`recipes/eqos-kms-probe`) es un programa en C de unas 150 líneas que usa solo libdrm:

1. Abre el primer `/dev/dri/card*` con una pantalla conectada que tenga un modo.
2. Elige el modo preferido del conector y un CRTC que pueda manejarlo.
3. Crea un dumb buffer de ese tamaño, pinta sus cuatro cuadrantes con colores fijos y fija el modo
   con él.
4. Imprime `EQUANTICOS_KMS_OK card=card0 connector=Virtual-1 mode=1280x800@75`, mantiene la imagen
   durante los segundos que se le indicaron y restaura lo que había.

| Cuadrante | Color |
|---|---|
| arriba a la izquierda | `#e0352b` |
| arriba a la derecha | `#2bb24c` |
| abajo a la izquierda | `#1e5eff` |
| abajo a la derecha | `#f5f5f7` |

La imagen `desktop` lo ejecuta desde `boot-check` (`/etc/equanticos/expect-display`), y su prueba lee
la pantalla de vuelta: cuando `EQUANTICOS_KMS_OK` llega a la consola, forge toma una captura de la
pantalla virtio-gpu mediante QMP y falla a menos que cada cuadrante muestre su color
([Pruebas](Testing-es#comprobar-la-pantalla)).

```bash
./eqos test desktop
```

```
  screen  1280x800, 4 pixels as expected (/eqos/out/images/desktop/screen.ppm)
  step 1/1  EQUANTICOS_BOOT_OK ... display=Virtual-1:1280x800@75
  PASS
```

La comprobación ya se ha ganado su lugar: en su primera ejecución la captura salió negra y de 720x400,
porque la VGA por defecto de q35 era la pantalla que mostraba QEMU, no la virtio-gpu en la que dibujó
la sonda. Ahora los boots de prueba con pantalla no tienen VGA por defecto.

## Lo que sigue

El compositor es el propio de eQuanticOS, escrito en Rust sobre [Smithay](https://github.com/Smithay/smithay):
la pantalla, las ventanas, la entrada y la animación son donde se siente la calidad del sistema, y ser
dueños de ellas es lo que permite que el sistema de diseño eQuantic Glass sea más que un tema. Empieza
con renderizado por software (pixman sobre dumb buffers), entrada mediante libinput, keymaps mediante
xkbcommon y acceso al seat mediante libseat, de modo que todo el camino pueda demostrarse antes de que
llegue la aceleración por GPU (Mesa). Su prueba dibujará una ventana desde un cliente Wayland real,
moverá el puntero mediante QEMU y hará clic, y leerá cada resultado de vuelta desde la pantalla.
