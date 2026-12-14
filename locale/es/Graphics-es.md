# Gráficos

> 🌐 Esta página en: [English](Graphics) · [Português](Graphics-pt-BR) · **Español** · [Français](Graphics-fr) · [Deutsch](Graphics-de)

El escritorio se construye de abajo arriba, y cada capa se demuestra con lo que llega a la pantalla.
Hoy eQuanticOS tiene su propio compositor Wayland: muestra la ventana de un cliente, sigue al puntero
y pasa los clics y las teclas a la ventana que tiene debajo, dibuja con OpenGL ES mediante Mesa (llvmpipe donde ningún driver de GPU reclama la pantalla) y
dibuja texto en la tipografía de la interfaz. El shell viene después ([Hoja de ruta](Roadmap-es)).

## La pila

| Capa | Componente | Función |
|---|---|---|
| Pantalla | el KMS del kernel, `virtio-gpu` en QEMU | modos, conectores, los buffers en pantalla |
| Dibujo | Mesa: GBM, EGL, OpenGL ES, y llvmpipe sobre LLVM | buffers que la pantalla muestra, y el dibujo en ellos; llvmpipe donde ningún driver de GPU reclama la pantalla |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, ratones, touchpads y tabletas |
| Keymaps | libxkbcommon, xkeyboard-config | códigos de tecla a símbolos, en todas las distribuciones |
| Seat | libseat (el backend builtin de seatd) | acceso a los dispositivos de pantalla y de entrada |
| Compositor | `eqos-compositor`, en Rust sobre [Smithay](https://github.com/Smithay/smithay) | ventanas, puntero, foco, el protocolo Wayland |
| Clientes | libwayland, el EGL de Mesa sobre Wayland | sobre lo que se construyen los clientes en C y EGL |
| Texto | cosmic-text, e Inter bajo `/usr/share/fonts` | composición, maquetación y rasterizado, en la tipografía de la interfaz |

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
- **Ventanas.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, wl_seat, wl_data_device y wl_output. Una ventana
  nueva se centra en la pantalla, se sube al frente y recibe el teclado. Un clic sube al frente la
  ventana que está bajo el puntero y le da el foco.
- **Entrada.** libinput mediante el seat: movimiento relativo y absoluto del puntero, botones,
  desplazamiento y teclas, con un keymap de xkeyboard-config. El puntero es una flecha que dibuja el
  propio compositor.

Corre como `eqos-compositor.service`, una unidad `Type=notify`: systemd la considera iniciada cuando su
primer frame está en la pantalla, así que un boot que llega a `running` tiene un escritorio. Los
clientes lo encuentran en `/run/equanticos-desktop/wayland-0`.

Mesa se construye con llvmpipe, su renderer por software: compila los shaders al código propio de la
CPU con LLVM (construido desde el código fuente, solo el target X86, una sola `libLLVM` compartida) y
reparte el dibujo entre todos los núcleos. En una pantalla que ningún driver de GPU reclama, el
virtio-gpu de QEMU por ejemplo, GBM recurre a `kms_swrast`, que dibuja con llvmpipe en dumb buffers:
el compositor corre el mismo camino de OpenGL ES en todas las pruebas que correrá en una GPU. Los
drivers de GPU (radeonsi primero) llegan con el hardware real.

Un frame se dibuja antes de mostrarse. Cuando la pantalla puede tomar el fence del frame
(`IN_FENCE_FD`), el kernel espera por él; cuando no puede, como con virtio-gpu, el compositor espera
él mismo al frame antes de entregarlo a KMS, como pide `needs_sync()` de Smithay. llvmpipe dibuja en
hilos, y sin esa espera una ventana dibujada en último lugar llegaba a la pantalla como lo que había
debajo de ella. El puntero se dibuja dentro del frame y no en un cursor plane, porque el screendump de QEMU no muestra el
cursor plane de virtio-gpu, y una prueba que no puede ver el puntero no puede demostrarlo.

## Texto

El compositor dibuja texto con [cosmic-text](https://github.com/pop-os/cosmic-text), en Rust: rustybuzz
da forma a una cadena, fontdb encuentra las tipografías bajo `/usr/share/fonts` y swash rasteriza los
glifos. El escritorio COSMIC dibuja su texto con él sobre la misma base de Smithay. FreeType,
HarfBuzz y fontconfig, que usan GTK y Qt, llegan con el primer toolkit de clientes.

La imagen del escritorio incluye Inter (la receta `font-inter`), la tipografía que el sistema de diseño
eQuantic Glass nombra para la interfaz, en sus TrueType estáticas Regular, Medium, SemiBold y Bold.
JetBrains Mono, la tipografía monoespaciada del diseño, llega con el primer texto monoespaciado.

El primer texto del compositor es una etiqueta, "eQuanticOS" en Inter SemiBold a 20 px, a 24 px de los
bordes izquierdo e inferior del escritorio, detrás de todas las ventanas. Se rasteriza una sola vez, en
una imagen que el renderer dibuja como el puntero. Un sistema sin ninguna fuente sigue teniendo su
escritorio: no se dibuja nada donde iría la etiqueta, y el compositor lo dice.

## Clientes

Un cliente Wayland entrega al compositor el contenido de su ventana en un buffer, de dos maneras, y el
compositor acepta ambas:

- **wl_shm**: píxeles en memoria compartida, dibujados por la CPU. El compositor los sube a OpenGL ES.
- **linux-dmabuf**: un buffer en la GPU, entregado como descriptor de archivo dma-buf, que el
  compositor importa a OpenGL ES sin copiarlo. El compositor anuncia los formatos que su renderer
  puede leer y el dispositivo en el que reservarlos (el render node).

Los clientes que dibujan con OpenGL ES lo hacen mediante el EGL de Mesa y su plataforma Wayland, sobre
libwayland. En QEMU, Mesa no tiene driver para el render node de virtio-gpu, así que un cliente EGL
recurre al software y envía buffers wl_shm (Mesa dice `failed to create dri2 screen` en la consola,
como hace aquí). En una GPU envía dma-bufs.

## La prueba

La prueba de la imagen `desktop` primero exige que el compositor informe de que dibuja con OpenGL ES
mediante llvmpipe (`renderer=gles:llvmpipe` en QEMU): no tiene otro renderer, y la prueba se asegura.
El cliente GL también debe haber dibujado con llvmpipe: `boot-check` informa de su renderer al final
de la última línea del arranque (`gl=llvmpipe`), y la prueba lo exige ahí.
Después maneja el
compositor como lo haría una persona, y lee cada resultado de vuelta desde la pantalla
([Pruebas](Testing-es#comprobar-la-pantalla)):

1. El compositor informa de la etiqueta y de la familia que el sistema de fuentes eligió para ella, y la
   prueba exige `font=Inter`; después compara la región de la etiqueta en la pantalla con una imagen de
   referencia, `images/desktop/golden/label.ppm`, píxel a píxel: otra cadena, tamaño, peso o
   tipografía la hace fallar.
2. `boot-check` inicia tres clientes Wayland, uno tras otro, de modo que cada ventana queda centrada
   sobre la anterior:
   - `probe-client`, en Rust, una ventana de 640x400 en verde eQuantic (`#80b85c`) en un buffer wl_shm;
   - `probe-dmabuf`, en C, una ventana de 480x300 en lima eQuantic (`#acf27f`) en un dumb buffer que
     reserva en el dispositivo de pantalla y entrega mediante linux-dmabuf, de modo que el camino
     dma-buf también se demuestra en QEMU;
   - `probe-gl`, en C, una ventana de 320x200 borrada a azul eQuantic (`#1f6fd1`) con OpenGL ES
     mediante EGL, que espera un clic.
3. El compositor informa de cada ventana con el tipo de buffer que recibió, y la prueba exige
   `buffer=shm` para la primera y `buffer=dmabuf` para la segunda. El cliente GL informa del renderer
   con el que dibujó, de su config de EGL (`alpha`, y `visual`, el formato de
   los buffers que recibe el compositor) y del píxel que leyó de vuelta de lo que dibujó (`drawn`):
   cuando la pantalla no coincide, esa línea dice qué lado está mal.
4. Cuando la ventana GL está en pantalla, forge toma una captura y comprueba el escritorio (`#0f2540`)
   y las tres ventanas, anidadas. Después mueve el puntero al centro de la pantalla mediante la tableta
   virtio de QEMU.
5. Cuando el compositor informa de que el puntero se movió, forge comprueba la flecha blanca en ese
   punto y la ventana GL a su lado, y hace clic.
6. El clic debe llegar al cliente GL, que imprime dónde cayó en su ventana, y `boot-check` informa de
   que el boot salió limpio.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe
  screen 1/7  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/7  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 3/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 4/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 5/7  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 6/7  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 7/7  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received gl=llvmpipe
  PASS
```

La comprobación falla en voz alta: si se le pide encontrar negro bajo la flecha, la misma prueba se
detiene en el paso del puntero con `(642,406) is #ffffff, expected #000000`; con la etiqueta dibujada
en Bold en lugar de SemiBold, se detiene en el paso de la etiqueta con `748 of 8448 pixels differ`; y
sin Inter en la imagen, nombra el paso de pantalla que nunca llegó, mientras el compositor informa
`font=none`. Sin la espera del compositor a un frame dibujado, el paso de la ventana GL se detiene con
`(512,320) is #acf27f, expected #1f6fd1`: el cliente dibujó su azul (`drawn=#1f6fd1ff`), y la pantalla
conservó la ventana que tenía debajo. Su primera versión, en el hito 5a, detectó que la captura leía la VGA por defecto de q35 en lugar de virtio-gpu; desde entonces
los boots de prueba con pantalla no tienen VGA por defecto.

## Los marcadores del compositor

En un boot de prueba (`equanticos.test=1`) el compositor imprime una línea por cada hecho que la prueba
comprueba; fuera de las pruebas no imprime nada:

| Línea | Cuándo |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | su primer frame está en la pantalla |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | con su primer frame: la etiqueta, la familia que eligió el sistema de fuentes (`none` sin fuentes) y dónde está |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | un frame que muestra una ventana nueva está en la pantalla |
| `EQUANTICOS_POINTER x=<x> y=<y>` | un frame que muestra el puntero donde lo movió la entrada está en la pantalla |

Cada uno se imprime en el vblank del frame que lo muestra, no cuando el frame se dibuja, de modo que
una captura tomada en esa línea muestra lo que dice.
