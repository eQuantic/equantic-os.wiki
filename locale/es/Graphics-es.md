# Gráficos

> 🌐 Esta página en: [English](Graphics) · [Português](Graphics-pt-BR) · **Español** · [Français](Graphics-fr) · [Deutsch](Graphics-de)

El escritorio se construye de abajo arriba, y cada capa se demuestra con lo que llega a la pantalla.
Hoy eQuanticOS tiene su propio compositor Wayland: muestra la ventana de un cliente, sigue al puntero
y pasa los clics y las teclas a la ventana que tiene debajo, y dibuja con OpenGL ES mediante Mesa. Los
clientes que dibujan con la GPU ellos mismos vienen después ([Hoja de ruta](Roadmap-es)).

## La pila

| Capa | Componente | Función |
|---|---|---|
| Pantalla | el KMS del kernel, `virtio-gpu` en QEMU | modos, conectores, los buffers en pantalla |
| Dibujo | Mesa: GBM, EGL, OpenGL ES | buffers que la pantalla muestra, y el dibujo en ellos; softpipe por debajo por ahora |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, ratones, touchpads y tabletas |
| Keymaps | libxkbcommon, xkeyboard-config | códigos de tecla a símbolos, en todas las distribuciones |
| Seat | libseat (el backend builtin de seatd) | acceso a los dispositivos de pantalla y de entrada |
| Compositor | `eqos-compositor`, en Rust sobre [Smithay](https://github.com/Smithay/smithay) | ventanas, puntero, foco, el protocolo Wayland |

El kernel se construye con `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` y
`CONFIG_VIRTIO_INPUT`. Los drivers de las GPU reales, amdgpu primero, llegan con el hito de hardware,
junto con su firmware.

## El compositor

`eqos-compositor` es el propio de eQuanticOS, en `desktop/compositor`: la pantalla, las ventanas, la
entrada y la animación son donde se siente la calidad del sistema, y ser dueños de ellas es lo que
permite que el sistema de diseño eQuantic Glass sea más que un tema. Lo construye la receta
`eqos-desktop`, que compila para x86_64 el workspace de Cargo `desktop/` de este repositorio.

Lo que hace hoy:

- **Pantalla.** Toma la primera pantalla conectada mediante libseat, fija su modo preferido.
  GBM reserva buffers que la pantalla puede mostrar, EGL y OpenGL ES dibujan en ellos, y el
  `DrmCompositor` de Smithay mantiene el swapchain, vuelve a dibujar solo lo que cambió y hace el flip.
  Un frame espera el vblank del anterior, y los clientes reciben sus frame callbacks cuando llega.
- **Ventanas.** wl_compositor, wl_shm, xdg-shell, wl_seat, wl_data_device y wl_output. Una ventana
  nueva se centra en la pantalla, se sube al frente y recibe el teclado. Un clic sube al frente la
  ventana que está bajo el puntero y le da el foco.
- **Entrada.** libinput mediante el seat: movimiento relativo y absoluto del puntero, botones,
  desplazamiento y teclas, con un keymap de xkeyboard-config. El puntero es una flecha que dibuja el
  propio compositor.

Corre como `eqos-compositor.service`, una unidad `Type=notify`: systemd la considera iniciada cuando su
primer frame está en la pantalla, así que un boot que llega a `running` tiene un escritorio. Los
clientes lo encuentran en `/run/equanticos-desktop/wayland-0`.

Mesa se construye solo con softpipe, por ahora. En una pantalla que ningún driver de GPU reclama, el
virtio-gpu de QEMU por ejemplo, GBM recurre a `kms_swrast`, que dibuja con softpipe en dumb buffers:
el compositor corre el mismo camino de OpenGL ES en todas las pruebas que correrá en una GPU. El
puntero se dibuja dentro del frame y no en un cursor plane, porque el screendump de QEMU no muestra el
cursor plane de virtio-gpu, y una prueba que no puede ver el puntero no puede demostrarlo.

## La prueba

La prueba de la imagen `desktop` primero exige que el compositor informe de que dibuja con OpenGL ES
(`renderer=gles:softpipe` en QEMU): no tiene otro renderer, y la prueba se asegura. Después maneja el
compositor como lo haría una persona, y lee cada resultado de vuelta desde la pantalla
([Pruebas](Testing-es#comprobar-la-pantalla)):

1. `boot-check` inicia `probe-client`, un cliente Wayland que muestra una ventana de 640x400 en verde
   eQuantic (`#80b85c`) y espera un clic.
2. Cuando el compositor informa de la ventana en pantalla, forge toma una captura y comprueba el
   escritorio (`#0f2540`) y la ventana, centrada. Después mueve el puntero al centro de la pantalla
   mediante la tableta virtio de QEMU.
3. Cuando el compositor informa de que el puntero se movió, forge comprueba la flecha blanca en ese
   punto y la ventana a su lado, y hace clic.
4. El clic debe llegar al cliente, que imprime dónde cayó en su ventana, y `boot-check` informa de que
   el boot salió limpio.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:softpipe
  screen 1/4  seen
  screen 2/4  1280x800, 4 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 3/4  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_CLIENT_CLICK button=272 x=320 y=200
  screen 4/4  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

La comprobación falla en voz alta: si se le pide encontrar negro bajo la flecha, la misma prueba se
detiene en el paso 2 con `(642,406) is #ffffff, expected #000000`. Su primera versión, en el hito 5a,
detectó que la captura leía la VGA por defecto de q35 en lugar de virtio-gpu; desde entonces los boots
de prueba con pantalla no tienen VGA por defecto.

## Los marcadores del compositor

En un boot de prueba (`equanticos.test=1`) el compositor imprime una línea por cada hecho que la prueba
comprueba; fuera de las pruebas no imprime nada:

| Línea | Cuándo |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | su primer frame está en la pantalla |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h>` | un frame que muestra una ventana nueva está en la pantalla |
| `EQUANTICOS_POINTER x=<x> y=<y>` | un frame que muestra el puntero donde lo movió la entrada está en la pantalla |

Cada uno se imprime en el vblank del frame que lo muestra, no cuando el frame se dibuja, de modo que
una captura tomada en esa línea muestra lo que dice.
