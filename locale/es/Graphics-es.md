# Gráficos

> 🌐 Esta página en: [English](Graphics) · [Português](Graphics-pt-BR) · **Español** · [Français](Graphics-fr) · [Deutsch](Graphics-de)

El escritorio se construye de abajo arriba, y cada capa se demuestra con lo que llega a la pantalla.
Hoy eQuanticOS tiene su propio compositor Wayland: muestra las ventanas de los clientes en marcos
propios, cuyas barras de título las mueven, cierran, maximizan y restauran, sigue al puntero y pasa
los clics y las teclas a la ventana que tiene debajo, dibuja con OpenGL ES mediante Mesa (llvmpipe
donde ningún driver de GPU reclama la pantalla) y dibuja texto en la tipografía de la interfaz. El
resto del shell viene después ([Hoja de ruta](Roadmap-es)).

## La pila

| Capa | Componente | Función |
|---|---|---|
| Pantalla | el KMS del kernel, `virtio-gpu` en QEMU | modos, conectores, los buffers en pantalla |
| Dibujo | Mesa: GBM, EGL, OpenGL ES, y llvmpipe sobre LLVM | buffers que la pantalla muestra, y el dibujo en ellos; llvmpipe donde ningún driver de GPU reclama la pantalla |
| Entrada | evdev, libevdev, mtdev, libinput | teclados, ratones, touchpads y tabletas |
| Keymaps | libxkbcommon, xkeyboard-config | códigos de tecla a símbolos, en todas las distribuciones |
| Seat | logind, mediante libseat; el bus del sistema de dbus-broker; Linux-PAM | la sesión del compositor en seat0, y el acceso a los dispositivos de pantalla y de entrada |
| Compositor | `eqos-compositor`, en Rust sobre [Smithay](https://github.com/Smithay/smithay) | ventanas y sus marcos, puntero, foco, el protocolo Wayland |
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
- **Ventanas.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, xdg-decoration, wl_seat, wl_data_device y
  wl_output. Una ventana nueva se centra en la pantalla con su barra de título, se sube al frente y
  recibe el teclado, y a su cliente se le dice que está activa. Un clic sube al frente la ventana que
  está bajo el puntero y le da el foco; cuando la ventana con el foco se cierra, la ventana que queda
  encima de todas toma el teclado.
- **Entrada.** libinput mediante el seat: movimiento relativo y absoluto del puntero, botones,
  desplazamiento y teclas, con un keymap de xkeyboard-config. El puntero es una flecha que dibuja el
  propio compositor.
- **Sesión.** Corre en una sesión de logind de tipo `wayland` en seat0 y la VT 1. Su unidad nombra un
  servicio PAM, `PAMName=eqos-compositor`, así que systemd ejecuta esa pila antes de iniciarlo, y el
  `pam_systemd` de Linux-PAM registra la sesión; después libseat toma de logind los dispositivos de
  pantalla y de entrada, por el bus del sistema que ejecuta dbus-broker. libseat se construye solo con
  el backend de logind, así que un compositor que no obtiene una sesión no llega a iniciarse, en lugar
  de abrir él mismo los dispositivos.

Corre como `eqos-compositor.service`, una unidad `Type=notify`: systemd la considera iniciada cuando su
primer frame está en la pantalla, así que un boot que llega a `running` tiene un escritorio. Los
clientes lo encuentran en `/run/user/0/wayland-0`, el directorio de runtime de su sesión.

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

## Marcos de ventana

Una ventana cuyo cliente lo pide recibe el marco del sistema, tal como lo dibuja el canvas de diseño
(los boards 02 y 03 de eQuantic Glass). Un cliente lo pide mediante el protocolo xdg-decoration, y el
compositor prefiere dibujar el marco; un cliente que nunca lo pide dibuja el suyo, como dice el
protocolo, así que un toolkit que dibuja su propia barra de título nunca recibe dos.

El marco es la barra de título compacta:

- 32 px de alto sobre el contenido de la ventana, con las esquinas superiores redondeadas a 12, y un
  borde de 1 px alrededor de la ventana, blanco al 16 %;
- el título en Inter 13/600, centrado en la ventana y cortado con puntos suspensivos cuando no cabe;
- a la izquierda, cerrar, minimizar y maximizar: cuadrados de 14 px con r 4, a 24 px uno de otro,
  cada uno con un área de clic de 24 × 24. Son rojo, ámbar y verde en la ventana activa, y neutros en
  las demás, donde el título se atenúa a la mitad y la barra al 70 %. Sus glifos se muestran mientras
  el puntero está sobre ellos.

Lo que hace la barra:

- arrastrarla mueve la ventana, cuya barra nunca se sale por el borde superior de la pantalla;
- un doble clic maximiza la ventana o la restaura;
- cerrar pide al cliente que se cierre (`xdg_toplevel.close`);
- maximizar pide al cliente que llene la pantalla bajo la barra, y una segunda pulsación restaura el
  tamaño y el lugar que tenía la ventana. La ventana solo se mueve cuando el cliente adopta el nuevo
  estado, así que la pantalla nunca la muestra a medio camino;
- una pulsación atenúa un control, que actúa al soltar sobre él mismo; apartarse antes de soltar lo
  cancela;
- minimizar se dibuja como un contorno y no hace nada hasta que exista el dock, ya que una ventana
  minimizada necesita un lugar desde el que volver.

La barra es una imagen dibujada en la CPU por `desktop/chrome` (el crate `eqos-chrome`): formas
pintadas por cobertura, así que los bordes tienen antialiasing, y el título mediante el mismo código de
texto que la etiqueta. Solo se vuelve a dibujar cuando cambia lo que muestra, y las pruebas del crate
leen sus píxeles en la máquina de build. Las sombras y las esquinas inferiores redondeadas llegan más
tarde, con un shader.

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
   sobre la anterior, y cada uno pide el marco del compositor:
   - `probe-client`, en Rust, una ventana de 640x400 en verde eQuantic (`#80b85c`) en un buffer wl_shm;
   - `probe-dmabuf`, en C, una ventana de 480x300 en lima eQuantic (`#acf27f`) en un dumb buffer que
     reserva en el dispositivo de pantalla y entrega mediante linux-dmabuf, de modo que el camino
     dma-buf también se demuestra en QEMU;
   - `probe-gl`, en C, una ventana de 320x200 borrada a azul eQuantic (`#1f6fd1`) con OpenGL ES
     mediante EGL, que espera un clic.
3. El compositor informa de cada ventana con el tipo de buffer que recibió y `decoration=server`, y la
   prueba exige `buffer=shm` para la primera y `buffer=dmabuf` para la segunda. El cliente GL informa
   del renderer con el que dibujó, de su config de EGL (`alpha`, y `visual`, el formato de los buffers
   que recibe el compositor) y del píxel que leyó de vuelta de lo que dibujó (`drawn`): cuando la
   pantalla no coincide, esa línea dice qué lado está mal.
4. Cuando la ventana GL está en pantalla, forge toma una captura y comprueba el escritorio (`#0f2540`)
   y las tres ventanas, anidadas, y compara dos barras con imágenes de referencia: la de la ventana de
   software, inactiva (`bar-inactive.ppm`), y la de la ventana GL, activa (`bar-active.ppm`).
5. Arrastra la ventana GL por su barra mediante la tableta virtio de QEMU y, cuando el compositor
   informa del movimiento, encuentra la ventana GL en su nuevo lugar y la ventana de debajo donde ella
   estaba.
6. Mueve el puntero sobre la ventana GL, comprueba allí la flecha blanca y hace clic. El clic debe
   llegar al cliente GL, que imprime dónde cayó en su ventana y termina.
7. Hace clic en el control de cerrar de la ventana dma-buf. El cliente recibe el cierre y termina, y la
   ventana de software se ve donde estaba la dma-buf.
8. Hace clic en el control de maximizar de la ventana de software: el cliente vuelve a dibujar a
   1280x768, y la pantalla es verde bajo la barra. Un doble clic en la barra la restaura a 640x400 en
   su lugar.
9. `boot-check` lee la sesión del compositor de vuelta desde logind (`seat=seat0 vt=1 type=wayland
   session-state=active`), comprueba que el bus de usuario de la sesión responde, e informa de lo que
   recibieron los clientes, `close=received` y `maximise=restored` (una vez que el compositor también
   mostró la ventana restaurada), y de que el boot salió limpio.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1
  screen 1/12  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/12  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,216,640x400 buffer=shm decoration=server
  screen 3/12  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,266,480x300 buffer=dmabuf decoration=server
  screen 4/12  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,316,320x200 buffer=shm decoration=server
  screen 5/12  1280x800, 8 pixels as expected (...), 642x32 at 319,184 as images/desktop/golden/bar-inactive.ppm, pointer to 0.05,0.5
          | EQUANTICOS_POINTER x=64 y=400
  screen 6/12  322x32 at 479,284 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.375, drag to 0.75,0.5
          | EQUANTICOS_POINTER x=787 y=310
          | ...
          | EQUANTICOS_POINTER x=960 y=400
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,416,320x200
  screen 7/12  1280x800, 3 pixels as expected (...), pointer to 0.65,0.65
          | EQUANTICOS_POINTER x=832 y=520
  screen 8/12  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=104
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 9/12  1280x800, 1 pixels as expected (...), pointer to 0.327,0.3125, left click
          | EQUANTICOS_POINTER x=419 y=250
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 10/12  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.25, left click
          | EQUANTICOS_POINTER x=387 y=200
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,32,1280x768
  screen 11/12  1280x800, 2 pixels as expected (...), pointer to 0.5,0.02, left double-click
          | EQUANTICOS_POINTER x=640 y=16
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,216,640x400
  screen 12/12  1280x800, 3 pixels as expected (...)
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_RESIZED size=1280x768
          | EQUANTICOS_CLIENT_RESIZED size=640x400
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers desktop=click-received close=received maximise=restored gl=llvmpipe
  PASS
```

La comprobación falla en voz alta: si se le pide encontrar negro bajo la flecha, la misma prueba se
detiene en el paso del puntero con `(642,406) is #ffffff, expected #000000`; con la etiqueta dibujada
en Bold en lugar de SemiBold, se detiene en el paso de la etiqueta con `748 of 8448 pixels differ`; y
sin Inter en la imagen, nombra el paso de pantalla que nunca llegó, mientras el compositor informa
`font=none`. Sin la espera del compositor a un frame dibujado, el paso de la ventana GL se detiene con
`(512,320) is #acf27f, expected #1f6fd1`: el cliente dibujó su azul (`drawn=#1f6fd1ff`), y la pantalla
conservó la ventana que tenía debajo. Con el título de las barras en Inter Medium en lugar de
SemiBold, el paso de la ventana GL se detiene con `636 of 20544 pixels differ from
images/desktop/golden/bar-inactive.ppm`; con el control de maximizar sin efecto, el boot falla con
`problems: maximise` y `maximise=none`. Su primer doble clic falló de la misma manera: libinput
aplicaba debounce a los botones de la tableta virtio y descartaba el segundo clic cada vez que el
compositor leía la entrada con retraso, hasta que la tableta quedó marcada como virtual. Su primera versión, en el hito 5a, detectó que la captura leía la VGA por defecto de q35 en lugar de virtio-gpu; desde entonces
los boots de prueba con pantalla no tienen VGA por defecto.

## Los marcadores del compositor

En un boot de prueba (`equanticos.test=1`) el compositor imprime una línea por cada hecho que la prueba
comprueba; fuera de las pruebas no imprime nada:

| Línea | Cuándo |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id>` | su primer frame está en la pantalla; la sesión es la sesión de logind en la que corre |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | con su primer frame: la etiqueta, la familia que eligió el sistema de fuentes (`none` sin fuentes) y dónde está |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | un frame que muestra una ventana nueva está en la pantalla; la geometría es la del contenido, la barra está encima |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | un frame que muestra la ventana en un lugar nuevo está en la pantalla, una vez terminado un arrastre |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | un frame que muestra la ventana maximizada, al tamaño que dibujó su cliente, está en la pantalla |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | lo mismo, de vuelta de maximizada |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | un frame que muestra la ventana con otro tamaño, en el mismo estado, está en la pantalla |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | un frame sin la ventana está en la pantalla |
| `EQUANTICOS_POINTER x=<x> y=<y>` | un frame que muestra el puntero donde lo movió la entrada está en la pantalla |

Cada uno se imprime en el vblank del frame que lo muestra, no cuando el frame se dibuja, de modo que
una captura tomada en esa línea muestra lo que dice. Una ventana se compara con lo último que se
imprimió de ella, así que una línea siempre significa que la pantalla cambió. Las mismas líneas van a
`/run/user/0/marks`, donde `boot-check`, que no puede leer la consola, encuentra lo que la
pantalla ya mostró.
