# Gráficos

> 🌐 Esta página en: [English](Graphics) · [Português](Graphics-pt-BR) · **Español** · [Français](Graphics-fr) · [Deutsch](Graphics-de)

El escritorio se construye de abajo arriba, y cada capa se demuestra con lo que llega a la pantalla.
Hoy eQuanticOS tiene su propio compositor Wayland: muestra las ventanas de los clientes en marcos
propios, cuyas barras de título las mueven, cierran, maximizan y restauran, sigue al puntero y pasa
los clics y las teclas a la ventana que tiene debajo, dibuja con OpenGL ES mediante Mesa (llvmpipe
donde ningún driver de GPU reclama la pantalla), dibuja texto en la tipografía de la interfaz y dibuja
la barra superior con la aplicación activa y el reloj. El resto del shell viene después
([Hoja de ruta](Roadmap-es)).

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
  borde de 1 px alrededor de la ventana, blanco al 16 %, que sigue las esquinas inferiores redondeadas
  de la ventana;
- el título en Inter 13/600, centrado en la ventana y cortado con puntos suspensivos cuando no cabe;
- a la izquierda, cerrar, minimizar y maximizar: cuadrados de 14 px con r 4, a 24 px uno de otro,
  cada uno con un área de clic de 24 × 24. Son rojo, ámbar y verde en la ventana activa, y neutros en
  las demás, donde el título se atenúa a la mitad y la barra al 70 %. Sus glifos se muestran mientras
  el puntero está sobre ellos.

Lo que hace la barra:

- arrastrarla mueve la ventana, cuya barra nunca se sale por el borde superior de la pantalla;
- un doble clic maximiza la ventana o la restaura;
- cerrar pide al cliente que se cierre (`xdg_toplevel.close`);
- maximizar pide al cliente que llene el área de trabajo, entre la barra superior y el dock, y una
  segunda pulsación restaura el tamaño y el lugar que tenía la ventana. La ventana solo se mueve cuando
  el cliente adopta el nuevo estado, así que la pantalla nunca la muestra a medio camino;
- minimizar quita la ventana de la pantalla y la lleva al mosaico de su aplicación en
  [el dock](#el-dock), donde un clic la devuelve;
- una pulsación atenúa un control, que actúa al soltar sobre él mismo; apartarse antes de soltar lo
  cancela.

La barra es una imagen dibujada en la CPU por `desktop/chrome` (el crate `eqos-chrome`): formas
pintadas por cobertura, así que los bordes tienen antialiasing, y el título mediante el mismo código de
texto que la etiqueta. Solo se vuelve a dibujar cuando cambia lo que muestra, y las pruebas del crate
leen sus píxeles en la máquina de build.

### Esquinas y sombras

Una ventana con marco tiene una sola forma: su barra, su contenido y su borde juntos, con esquinas de
12 px en todo su contorno, el radio de la barra compacta. El compositor dibuja el resto de esa forma
con shaders, mediante lo que Smithay ofrece para dibujar por cuenta propia
(`desktop/compositor/src/shape.rs`):

- **las esquinas inferiores**: las superficies del cliente se dibujan mediante un shader de textura
  puesto en lugar del de Smithay por defecto, que las recorta a la forma por dentro del borde, de
  11 px, de modo que el contenido, el borde y el exterior comparten los centros de sus esquinas. El
  recorte se calcula en los propios píxeles del marco, así que recorta igual todas las superficies de
  la ventana; los popups de una ventana nunca se recortan;
- **el borde** bajo la barra es un anillo entre la forma y la forma reducida 1 px hacia dentro, así
  que sigue la curva;
- **la sombra** es la elevación del diseño: e2, `0 40 90` negro al 55 %, en la ventana activa, y e1,
  `0 18 40` negro al 35 %, en las demás. Es la forma de la ventana desenfocada por una gaussiana de la
  mitad del radio de desenfoque, como CSS interpreta un box-shadow, y visible solo fuera de la forma,
  de modo que la barra translúcida deja ver el escritorio a través de ella.

Una ventana maximizada llega a los bordes de la pantalla: esquinas rectas, sin recorte, sin sombra. El
puntero solo alcanza una ventana sobre su forma o sus asas (más abajo); una esquina recortada queda
dentro del asa de su esquina.

El shader de la sombra calcula en forma cerrada el desenfoque del rectángulo de esquinas rectas, un
producto de dos funciones de error, y resta lo que las esquinas recortan en cuatro filas muestreadas en
cada franja de esquinas. El mismo modelo corre en la CPU en `eqos-chrome`, cuyas pruebas lo ciñen a las
matemáticas, y la prueba del escritorio lee los píxeles del shader con los valores que da ese modelo.

### Redimensionado

Una ventana con marco se redimensiona desde sus asas, como las dibuja el board 10 del canvas de diseño:

- cada lado tiene una franja de 8 px, 6 px fuera del marco y 2 px dentro de él, de modo que una
  ventana pegada al borde de la pantalla todavía puede redimensionarse; cada esquina tiene una L de
  16 px a lo largo de ambos lados, que prevalece donde se juntan los lados. Un asa pertenece a la
  ventana que enmarca, por encima de lo que haya debajo, y una ventana maximizada no tiene ninguna;
- sobre un asa el puntero es una flecha de doble punta, ↔ o ↕ en un lado y una diagonal en una
  esquina, y el asa se ilumina como una línea de 2 px en accent-300 a lo largo del marco, siguiendo sus
  esquinas redondeadas;
- un arrastre da a la ventana el tamaño que marca el puntero: el compositor configura al cliente con el
  estado `resizing` de xdg-shell, una vez por lote de entrada en lugar de en cada movimiento, y
  mantiene los lados que no se arrastran donde estaban mientras el cliente confirma cada tamaño. Una
  ventana se mantiene dentro del mínimo y el máximo de su cliente y nunca por debajo de 160x80, el
  espacio para los controles de su barra, y arrastrar su parte superior nunca pone su barra bajo la
  barra superior. Un cliente que dibuja su propio marco puede iniciar el mismo arrastre
  (`xdg_toplevel.resize`).

El compositor informa de la nueva geometría una vez terminado el arrastre
(`EQUANTICOS_WINDOW_RESIZED`).

### Snapping

Una ventana arrastrada por su barra se acopla a los bordes de la pantalla (snapping), como la dibuja
el board 10. Decide el puntero, no la ventana:

- en el borde superior (en la barra superior, o hasta 2 px por debajo de ella) la ventana se
  maximiza;
- en el borde izquierdo o derecho (hasta 2 px) ocupa esa mitad del área de trabajo;
- en un lado, a menos de 72 px de la parte superior o inferior del área de trabajo, ocupa ese cuarto.

Un objetivo se arma cuando el puntero se ha quedado 150 ms sobre él, de modo que un arrastre rápido
que pasa por un borde nunca acopla la ventana por accidente. Un contorno de cristal lo muestra
entonces bajo la ventana arrastrada: el objetivo reducido 6 px hacia dentro, esquinas de 14,
accent-300 al 14 % dentro de un borde de 2 px al 80 %. Soltar acopla la ventana; salir antes del
objetivo, o soltar antes de que se arme, no. El acoplamiento configura al cliente con el tamaño del
objetivo y los estados `tiled` de xdg-shell de los lados del área de trabajo que toca, como Mutter se
lo indica a una ventana acoplada sola, y mueve la ventana allí cuando el cliente confirma ese tamaño.
Las mitades y los cuartos cubren el área de trabajo exactamente.

Una ventana acoplada o maximizada arrastrada 3 px por su barra recupera el tamaño que tenía antes y,
una vez que su cliente lo confirma, se coloca bajo el puntero con el punto de su barra que sujetaba el
puntero mantenido en proporción, como hacen GNOME, KWin y COSMIC. Una ventana acoplada que se
redimensiona desde sus asas queda flotando con su nuevo tamaño.

Mientras no hay ningún objetivo bajo el puntero, los lados de la ventana arrastrada se ven atraídos
hacia las líneas cercanas, los bordes magnéticos del board: cada lado de su marco a menos de 8 px de
una línea se coloca sobre ella. Las líneas son los lados del área de trabajo y los lados de todas
las demás ventanas que no están maximizadas y están a su altura (solapadas con ella, o a menos de
40 px en sentido transversal), primero en horizontal, luego en vertical, y gana el más cercano de
los dos lados de una ventana. La línea que ha tomado un lado se muestra como una guía mientras dura
el arrastre: 1 px de accent-300 con un resplandor de 6 px, sobre el propio píxel más exterior del
lado, de un extremo a otro del área de trabajo, por encima de todas las ventanas y por debajo de la
barra superior y del dock. Es una atracción, como las de KWin y COSMIC, y no una resistencia como la
de GNOME, que solo detiene un lado en el momento en que sobrepasa un borde; y ninguno de ellos
dibuja una guía. Con Alt pulsado, la ventana arrastrada ni se ve atraída ni se acopla.

### Snap assist y bordes compartidos

Una vez que una ventana arrastrada a una mitad se ve allí, el snap assist ofrece las demás ventanas
para la mitad que ha quedado libre, como lo dibuja el board 10. La mitad libre se oscurece, #0b1020
al 35 %, y una tarjeta de cristal en su centro muestra "Fill the other side", una píldora por cada
otra ventana, la de delante primero, con el nombre de su aplicación y el color de su mosaico en el
dock, y "Not now". Soltar sobre una píldora acopla esa ventana a la mitad libre y la pasa al frente.
Un nombre se corta pasados 320 px, como la etiqueta del dock, y la tarjeta ofrece solo las ventanas
de delante que caben en la mitad, 14 en el área de trabajo. "Not now", Escape, pulsar en cualquier
lugar fuera de la tarjeta, un nuevo arrastre o redimensionado, o que la ventana acoplada salga de su
mitad o se cierre: cualquiera de ellos la cierra. Sin otra ventana, o con una ventana ya acoplada a
la otra mitad o a uno de sus cuartos, no se abre ninguna tarjeta. macOS ofrece el lado libre de la
misma manera en Split View, a pantalla completa, y Windows y el Tiling Assistant de Ubuntu lo hacen
en el escritorio, este con un selector de aplicaciones; GNOME, KWin y COSMIC no ofrecen nada. Un
cuarto deja libre una L de tres cuartos, no un solo rectángulo, así que solo una mitad abre la
tarjeta.

Un lado que comparten dos ventanas redimensiona ambas, como lo hace el separador de Split View en
macOS. Cuando se arrastra un lado de una ventana y el lado opuesto de otra ventana coincide con él,
a menos de 2 px (los bordes de 1 px de los marcos) a lo largo de más de 40 px, el otro lado sigue al
arrastrado, y la línea se detiene donde cualquiera de las dos ventanas llega a su tamaño mínimo,
como lo mantienen el tile match de Mutter y los tiles de KWin. Vale para cualquier par de ventanas
cuyos lados coinciden, no solo para las acopladas: los bordes magnéticos alinean las ventanas, y un
borde compartido es para lo que sirve alinearlas. Después, ambas ventanas quedan flotando con sus
nuevos tamaños, como una ventana acoplada que se redimensiona; Split View, Mutter, KWin y Windows
mantienen la pareja junta en la nueva proporción.

### El menú de ventana

Dejar el puntero 400 ms sobre el control de maximizar de una ventana, el verde, abre el menú de
ventana debajo de él, como lo ofrece macOS desde el mismo botón desde Sequoia, y Windows 11 desde su
propio botón de maximizar. Lo dibuja el board 20: 308 px de cristal Thick, su propio color al 82 %,
con su sombra. En orden:

- **Return to previous size**, primero, una vez que la ventana está acoplada o maximizada.
- **Move & resize**: las mitades izquierda, derecha, superior e inferior.
- **Fill & arrange**: llenar la pantalla, lado a lado, tres y cuatro. Una disposición coloca la
  ventana y las ventanas que hay justo detrás de ella, en su orden de apilamiento, como macOS coloca
  sus "ventanas siguientes"; un mosaico aparece atenuado mientras no haya suficientes ventanas
  detrás.
- **Move to display**, atenuado mientras haya un solo monitor, como indica el pie.
- **Centre**: la ventana en el centro del área de trabajo, con su tamaño, o con el tamaño al que
  vuelve.

Sobre una opción, cada ventana que coloca aparece contorneada donde quedará, 4 px hacia dentro: su
propia ventana en accent, las demás con trazo discontinuo y con su nombre. El pie nombra la opción y
sus teclas. Un clic actúa al soltar sobre la misma opción, y la ventana conserva el teclado. Un clic
rápido en el control sigue maximizando: pulsar interrumpe la espera. El menú se queda 300 ms después
de que el puntero salga de él y del control, y Escape, pulsar fuera de él, o que su ventana se
arrastre, se redimensione, se minimice o se cierre lo cierran.

Las teclas hacen lo mismo sin el menú, en la ventana que tiene el teclado, y la ventana nunca las
ve:

| Teclas | Qué hacen |
|---|---|
| Super ← / Super → | la mitad izquierda / derecha |
| Super Alt ↑ / Super Alt ↓ | la mitad superior / inferior |
| Super ↑ | llenar la pantalla |
| Super ↓ | volver al tamaño anterior |
| Super Alt 2 / 3 / 4 | lado a lado / tres / cuatro |
| Super C | centrar |
| Super Z | abrir el menú de ventana |

Super es la tecla que los usuarios de Windows y GNOME ya usan para las mitades; macOS usa Fn o Globe
con Control, y C para centrar, que eQuanticOS conserva. La pantalla completa, "Keep above other
windows", recorrer el menú con el teclado, la pulsación larga para las pantallas táctiles y el menú
para las ventanas que dibujan su propio marco llegarán más adelante.

## La barra superior

El compositor dibuja la barra superior del canvas de diseño (board 07), de 28 px, a lo largo de la
parte superior de la pantalla y por encima de todas las ventanas. Se dibuja en el compositor, como
GNOME Shell dibuja la suya, y no mediante un cliente aparte por layer-shell, como hacen KDE Plasma y
COSMIC: el cristal de la barra necesita lo que solo ve el compositor, lo que hay debajo de ella.

- **El símbolo de eQuantic**, de 22 px, en la esquina izquierda de la barra, donde se abrirá el menú
  del sistema. Se dibuja a partir del propio SVG del canvas de diseño: `eqos-chrome` lee los datos de
  trazado que este usa (`M`, `L`, `C`, `Z` absolutos) y los rellena por cobertura, y una prueba
  mantiene la copia en `desktop/chrome/assets/` igual al archivo del canvas.
- **El nombre de la aplicación activa**, en Inter 13/600: el `Name` de la entrada de escritorio del
  app_id de la ventana con el foco (`/usr/share/applications/<app_id>.desktop`), o si no, el título de
  la ventana. GNOME quitó el nombre de la aplicación de su barra; eQuanticOS lo mantiene, como hace
  macOS, porque los menús de la aplicación irán a su lado.
- **El reloj**, a la derecha, `Sun 13 Dec 14:32` en la zona horaria del sistema, con las cifras
  tabulares de Inter para que nunca tiemble. Un `timerfd` sobre el reloj de pared, armado para el
  siguiente minuto entero, despierta al compositor cuando cambia el minuto y cuando se ajusta la hora,
  como hace el reloj de pared de GNOME.

La barra reserva su altura: las ventanas nuevas se centran en el área de trabajo que queda bajo ella,
maximizar llena esa área, y la barra propia de una ventana no puede arrastrarse bajo ella. La barra
es de cristal Regular (véase [El cristal](#el-cristal)). Un clic en la barra deja el teclado donde
está.

## El dock

El compositor dibuja el dock del canvas de diseño (board 07) a lo largo de la parte inferior de la
pantalla, por encima de todas las ventanas, por la misma razón por la que dibuja la barra superior:
ningún protocolo upstream permite a un cliente a la vez listar las ventanas y actuar sobre ellas, y el
cristal necesita lo que solo ve el compositor.

- **La barra**: 72 px de alto con esquinas de 24, centrada 14 px por encima del borde inferior, de
  cristal Thin dentro de un borde de 1 px blanco al 18 %, como su etiqueta. Sin ninguna aplicación
  abierta no se dibuja.
- **Los mosaicos**: uno por aplicación abierta, con las ventanas agrupadas por app_id, en el orden en
  que se abrieron las aplicaciones, de modo que un mosaico nunca se mueve bajo una mano que va a por
  él. Un mosaico mide 52 px con esquinas de 14, a 10 px de los extremos del dock y del siguiente.
  Ninguna aplicación trae todavía un icono, así que un mosaico muestra la primera letra del nombre de
  la aplicación (el `Name` de su entrada de escritorio, o el título de su ventana, como la nombra la
  barra superior) sobre uno de los colores de mosaico del board, elegido por el app_id. Una ventana que
  no nombra ninguna aplicación recibe un mosaico propio, y una aplicación sale cuando se cierra su
  última ventana.
- **El punto de ejecución**: 4 px, 8 px bajo el mosaico, uno por aplicación, tenga las ventanas que
  tenga.
- **El puntero**: el mosaico bajo él sube 6 px y su nombre aparece encima en una etiqueta. Una
  pulsación comprime el mosaico; soltar sobre él trae al frente la ventana delantera de la aplicación
  y le da el teclado: su ventana más alta en la pila o, cuando todas están minimizadas, la última
  minimizada, devuelta primero. Un clic nunca minimiza, como tampoco lo hace el dash de GNOME:
  minimizar tiene su propio control.

Una ventana minimizada sale de la pantalla y conserva su lugar. El teclado pasa a la ventana que queda
entonces arriba, y la ventana minimizada no recibe callbacks de frame hasta que vuelve, que es lo que
xdg-shell pide a un cliente que use para regular su ritmo. Un cliente puede minimizar su propia
ventana (`xdg_toplevel.set_minimized`), y el compositor anuncia ahora lo que hace, maximizar y
minimizar, en `wm_capabilities`.

El dock reserva su espacio: 14 px bajo él, sus 72 px, y 14 px por encima, donde se detiene una
ventana maximizada (board 09). El área de trabajo es la pantalla menos la barra superior y esa
reserva, y se mantiene tenga o no mosaicos el dock, de modo que ninguna ventana se mueve cuando se
abre la primera aplicación. Las ventanas todavía pueden arrastrarse sobre la franja del dock, y el dock
queda por encima de ellas.

## El cristal

Los controles del shell se apoyan sobre cristal, como Apple pone Liquid Glass en los controles y la
navegación y nunca en el contenido: la barra superior, el dock y su etiqueta, y la tarjeta del snap
assist. Lo que hay detrás de cada uno se desenfoca y se satura, y la imagen de la superficie va
encima con su relleno, su borde de 1 px donde lo tiene, y su ribete, un brillo de 1 px a lo largo de
la parte superior por dentro del borde y una sombra a lo largo de la inferior. Apple no da cifras
para sus materiales, así que se toman las del sistema de diseño (Foundations, "Glass materials"):

| Material | Dónde | Desenfoque | Saturación | Relleno | Ribete |
|---|---|---|---|---|---|
| Thin | el dock y su etiqueta | 20 | 160 % | blanco al 8 % | blanco al 28 % arriba |
| Regular | la barra superior | 28 | 180 % | blanco al 12 % | blanco al 32 % arriba, ink al 18 % abajo |

La tarjeta del snap assist conserva el dibujo propio del board 10: el desenfoque, la saturación y el
ribete de Regular bajo el color de la tarjeta al 85 %.

Cómo se dibuja:

- **El fondo, dibujado de nuevo fuera de pantalla.** Smithay 0.7 no da a un elemento ninguna manera
  de leer lo que se dibujó detrás de él, y una copia del frame leería píxeles que el damage tracker
  no volvió a pintar, entre ellos los del propio cristal. Así que, antes de cada frame, un damage
  tracker propio dibuja los elementos que hay detrás de una superficie en una textura de su región
  (la superficie y tres desviaciones típicas de su desenfoque a su alrededor).
- **Desenfocado solo cuando algo ha cambiado.** Ese tracker dice cuándo ha cambiado algo detrás de
  la superficie; solo entonces se vuelve a desenfocar el fondo y se vuelve a dibujar el cristal de la
  superficie.
- **Una gaussiana, como lo es `blur()` de CSS.** El fondo se reduce a la mitad tres veces, cada
  reducción un promedio de 2x2, se desenfoca a un octavo de su tamaño con una gaussiana en dos
  pasadas y se vuelve a dibujar a tamaño completo. La gaussiana añade solo la varianza que no añaden
  las reducciones ni el dibujado de vuelta, como `ClutterBlur` de GNOME reduce antes de desenfocar.
  KWin, Hyprland y COSMIC usan dual Kawase en su lugar.
- **Saturado, y luego recortado.** El dibujado de vuelta satura como lo hace `saturate()` de CSS y
  recorta a la forma redondeada de la superficie; el relleno y el ribete están en la imagen de la
  superficie, que dibuja `eqos-chrome`.

Donde los shaders del cristal no compilan, las superficies son la alternativa sólida del diseño,
`#232838`, con el mismo borde y el mismo ribete, y `EQUANTICOS_COMPOSITOR_READY` termina con
`glass=solid` en lugar de `glass=blur`.

### Tinte adaptativo

El tinte de las barras sigue a lo que hay detrás de ellas, como Apple adapta el cristal de los
elementos pequeños como las barras de herramientas: su texto y sus símbolos se oscurecen sobre
contenido claro y se aclaran sobre contenido oscuro. Para la barra superior, el dock y su etiqueta:

- **La lectura.** Una vez que ha cambiado el fondo de una barra, y como mucho cuatro veces por
  segundo (los 4 Hz del board 07), el compositor lee de vuelta desde la GPU el fondo desenfocado que
  hay bajo ella, a un octavo de su tamaño, y lo mide como lo muestra el cristal, saturado: su
  luminancia relativa media, y su píxel más oscuro y su píxel más claro.
- **La tinta.** Clara (`#EEF1F8`) u oscura (`#0E1324`): oscura donde la luminancia media pasa de
  0.178, donde las dos tintas contrastan por igual con lo que hay detrás, con una histéresis de 0.1
  alrededor de ese valor para que la tinta nunca parpadee.
- **El tinte justo.** El relleno es el mínimo que mantiene la tinta a 4.5 : 1 en el peor píxel: bajo
  tinta oscura, blanco, como mínimo el de las barras claras del board 07 (45 % en la barra superior,
  40 % en el dock); bajo tinta clara, el blanco propio del material, o ink-950 donde lo que hay
  detrás es demasiado claro para el blanco.
- **Lo que sigue a la tinta.** El texto de la barra superior y su símbolo de eQuantic, en color bajo
  tinta oscura (la versión de la marca del canvas para fondos claros), los puntos de ejecución del
  dock, el texto de la etiqueta y, bajo tinta oscura, el borde (blanco al 70 %) y la sombra
  (ink al 6 %) de la barra clara del board 07.

La tarjeta del snap assist conserva la tinta clara: su propio color al 85 % la mantiene a 8.7 : 1
incluso sobre blanco. La luz que sigue al puntero, la refracción en los bordes y el ajuste Reduce
transparency llegan más adelante.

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
     dma-buf también se demuestra en QEMU. Dibuja un buffer nuevo a cada tamaño que le pide el
     compositor (`EQUANTICOS_DMABUF_RESIZED size=<w>x<h>`);
   - `probe-gl`, en C, una ventana de 320x200 borrada a azul eQuantic (`#1f6fd1`) con OpenGL ES
     mediante EGL, que espera un clic.
3. El compositor informa de cada ventana con el tipo de buffer que recibió y `decoration=server`, y la
   prueba exige `buffer=shm` para la primera y `buffer=dmabuf` para la segunda. El cliente GL informa
   del renderer con el que dibujó, de su config de EGL (`alpha`, y `visual`, el formato de los buffers
   que recibe el compositor) y del píxel que leyó de vuelta de lo que dibujó (`drawn`): cuando la
   pantalla no coincide, esa línea dice qué lado está mal.
4. Cuando la ventana GL está en pantalla, forge toma una captura y comprueba el escritorio
   (`#0f2540`), el cristal de la barra superior sobre él (`#1f416c`: el azul del escritorio saturado
   al 180 % bajo blanco al 12 %) y las tres ventanas, anidadas, y compara tres barras con
   imágenes de referencia: la de la ventana de software, inactiva (`bar-inactive.ppm`), la de la
   ventana GL, activa (`bar-active.ppm`), y la parte izquierda de la barra superior, que nombra al
   cliente GL `GL Probe` a partir de la entrada de escritorio que incluye `probe-gl` (`top-bar.ppm`).
   Junto a la ventana de software, que no está activa, lee el escritorio oscurecido por la sombra de
   e1, con el valor que da el modelo de la sombra de `eqos-chrome`.
5. El dock contiene las tres aplicaciones, `Software Probe, DMA-BUF Probe, GL Probe`, nombradas por las
   entradas de escritorio que incluyen los probes. La prueba lo compara con una imagen de referencia
   (`dock.ppm`), lee su cristal sobre el escritorio (`#183860`) y el punto de ejecución bajo cada
   mosaico. Deja el puntero sobre el mosaico del centro, que sube con su etiqueta (`dock-hover.ppm`),
   y hace clic: la ventana dma-buf pasa delante de la GL y la barra superior la nombra. Un clic en el
   mosaico de la aplicación GL devuelve al frente la ventana GL.
6. Arrastra la ventana GL por su barra mediante la tableta virtio de QEMU y, cuando el compositor
   informa del movimiento, encuentra la ventana GL en su nuevo lugar y la ventana de debajo donde ella
   estaba.
7. Mueve el puntero sobre la ventana GL, comprueba allí la flecha blanca y hace clic. El clic debe
   llegar al cliente GL, que imprime dónde cayó en su ventana y termina.
8. Arrastra la ventana dma-buf hasta el borde izquierdo, lee la vista previa y suelta: la ventana
   ocupa la mitad izquierda, la mitad derecha se oscurece, y la tarjeta del snap assist ofrece
   `Software Probe`, comparada con una imagen de referencia (`snap-assist.ppm`). Escape cierra la
   tarjeta. Acoplada de nuevo, la ventana la vuelve a abrir, y un clic en la píldora ocupa la mitad
   derecha con la ventana de software. Arrastrada hacia fuera y de vuelta al borde derecho, la
   ventana de software se acopla allí de nuevo sin tarjeta, ya que la mitad izquierda está ocupada.
   La prueba arrastra el lado izquierdo de la ventana de software, con el que coincide el lado
   derecho de la ventana dma-buf en x=640, 100 px hacia la derecha: la ventana dma-buf crece con él
   hasta 740 de ancho, lo que se lee más allá de x=640 bajo la sombra de la ventana de software.
   Después, el lado vuelve.
9. Hace clic en el control de cerrar de la ventana dma-buf. El cliente recibe el cierre y termina. La
   ventana de software vuelve a 640x400 en `320,180` mediante su lado inferior y su barra.
10. Deja el puntero justo fuera del lado derecho de la ventana de software: el lado se ilumina en
    accent-300 y el puntero es ↔. Arrastra el lado 100 px hacia fuera, y la ventana mide 740x400 con
    su lado izquierdo donde estaba, y luego de vuelta; después, la esquina superior izquierda en
    (-50, -30), y la ventana mide 690x430 en 270,150, con sus lados derecho e inferior donde estaban,
    y luego de vuelta.
11. Arrastra la ventana de software por su barra hasta el borde izquierdo y mantiene el botón pulsado
    allí: pasados 150 ms aparece la vista previa de la mitad izquierda, y la prueba lee su borde, su
    relleno y la otra mitad lisa. Al soltar, la ventana ocupa la mitad izquierda en `0,60,640x640`.
    Cuando la arrastra fuera de la mitad hasta el borde derecho cerca de la parte superior y la
    mantiene allí, aparece la vista previa del cuarto superior derecho; al soltar, la ventana ocupa el
    cuarto en `640,60,640x304`. Arrastrada hacia fuera desde el centro de su barra hasta (640, 164),
    vuelve con su propio tamaño y el centro de su barra bajo el puntero, en `320,180`, donde estaba.
12. Arrastra la ventana hasta 5 px del lado izquierdo del área de trabajo y la mantiene allí: su
    lado se ve atraído hacia el del área de trabajo, y la guía aparece a lo largo del lado, donde la
    prueba la lee por debajo de la ventana y por debajo de la barra superior. Al soltar, la ventana
    queda en `1,180`, pegada al lado. Se pulsa Alt y, una vez que el compositor lo informa
    (`EQUANTICOS_MODIFIERS alt=down`), la ventana se arrastra 4 px de vuelta hacia la derecha: se
    queda en `5,180`, donde la dejó el puntero. Se suelta Alt, y la ventana se arrastra de vuelta a
    `320,180`. Después se arrastra 500 px hacia abajo, con su verde bajo el dock: el dock lo lee y
    pasa a tinta oscura sobre blanco al 40 %
    (`EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40`), lo que se compara con una imagen
    de referencia (`dock-tint.ppm`), y la ventana vuelve a subir.
13. Deja el puntero sobre el control de maximizar de la ventana de software: el menú de ventana se
    abre debajo de él, lo que se compara con una imagen de referencia (`window-menu.ppm`). Sobre el
    mosaico de la mitad izquierda, la mitad izquierda del área de trabajo aparece contorneada en
    accent, lo que la prueba lee en sus dos lados, y un clic acopla allí la ventana. Dejar el puntero
    sobre el control de la ventana acoplada abre el menú con "Return to previous size" primero, y un
    clic en él devuelve la ventana a `320,180`. Después se pulsa Super y, una vez que el compositor
    lo informa (`logo=down`), ← acopla la ventana a la izquierda y ↓ la devuelve.
14. Hace clic en el control de minimizar de la ventana de software: el escritorio queda liso donde
    estaba la ventana, y el dock conserva el mosaico de su aplicación, el único (`dock-minimised.ppm`).
    Un clic en el mosaico devuelve la ventana a donde estaba.
15. Hace clic en el control de maximizar de la ventana: el cliente vuelve a dibujar a 1280x640, y la
    pantalla es verde desde debajo de la barra superior y la barra propia de la ventana hasta 14 px por
    encima del dock, hasta sus esquinas rectas, con su borde debajo. El cristal del dock desenfoca el
    verde de la ventana en su parte superior, lo que se compara con una imagen de referencia
    (`dock-glass.ppm`). En su borde derecho el puntero sigue siendo la flecha: una ventana maximizada
    no tiene asas. Un doble clic en la barra de la ventana la restaura a 640x400 en su lugar.
16. Restaurada y sola, la ventana está activa: la prueba lee sus esquinas recortadas, arriba y abajo,
    el contenido dentro de la curva, la sombra de e2 a su lado y debajo de ella y ninguna bajo la
    barra, todo con los valores del modelo, y compara su esquina inferior izquierda, con el borde y la
    sombra, con una imagen de referencia (`corner.ppm`).
17. `boot-check` lee la sesión del compositor de vuelta desde logind (`seat=seat0 vt=1 type=wayland
    session-state=active`), comprueba que el bus de usuario de la sesión responde y que el reloj de la
    barra superior marca la hora del sistema (`clock=system`), e informa de lo que recibieron los
    clientes, `close=received` y `maximise=restored` (una vez que el compositor también mostró la
    ventana restaurada), y de que el boot salió limpio.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1 glass=blur
  screen 1/58  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/58  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps=""
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,180,640x400 buffer=shm decoration=server
  screen 3/58  pointer to 0.05,0.5
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,230,480x300 buffer=dmabuf decoration=server
  screen 4/58  seen
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,280,320x200 buffer=shm decoration=server
  screen 5/58  1280x800, 9 pixels as expected (...), 642x32 at 319,148 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 6/58  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe, GL Probe"
  screen 7/58  1280x800, 4 pixels as expected (...), 196x72 at 542,714 as images/desktop/golden/dock.ppm, pointer to 0.5,0.98
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
  screen 8/58  196x110 at 542,672 as images/desktop/golden/dock-hover.ppm, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
  screen 9/58  1280x800, 1 pixels as expected (...), pointer to 0.5484375,0.9375, left click
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 10/58  1280x800, 1 pixels as expected (...), pointer to 0.05,0.5
  screen 11/58  322x32 at 479,248 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.33, drag to 0.75,0.455
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,380,320x200
  screen 12/58  1280x800, 3 pixels as expected (...), pointer to 0.65,0.5875
  screen 13/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 14/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.2675, drag to 0,0.4, held
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 15/58  1280x800, 1 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
  screen 16/58  1280x800, 2 pixels as expected (...)
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 17/58  1280x800, 1 pixels as expected (...), 200x150 at 860,290 as images/desktop/golden/snap-assist.ppm, esc down
          | EQUANTICOS_SNAP_ASSIST closed
  screen 18/58  1280x800, 1 pixels as expected (...), pointer to 0.25,0.055, esc up, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 19/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 20/58  pointer to 0.7265625,0.44625, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_SNAP_ASSIST closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 21/58  1280x800, 3 pixels as expected (...), pointer to 0.75,0.055, drag to 0.9999,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=right geometry=640,28,640x672
  screen 22/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 23/58  1280x800, 2 pixels as expected (...), pointer to 0.49921875,0.5, drag to 0.57734375,0.5
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=640,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,740x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=740,60,540x640
  screen 24/58  1280x800, 3 pixels as expected (...), pointer to 0.57734375,0.5, drag to 0.49921875,0.5
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x640
  screen 25/58  1280x800, 2 pixels as expected (...), pointer to 0.01484375,0.055, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 26/58  pointer to 0.78125,0.8775, drag to 0.78125,0.5775
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x400
  screen 27/58  pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 28/58  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.475
  screen 29/58  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.475, drag to 0.83125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,740x400
  screen 30/58  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.475, drag to 0.753125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 31/58  pointer to 0.246875,0.18125, drag to 0.2078125,0.14375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,150,690x430
  screen 32/58  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.14375, drag to 0.246875,0.18125
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 33/58  pointer to 0.5,0.205, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 34/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=-320,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 35/58  1280x800, 3 pixels as expected (...), pointer to 0.25,0.055, drag to 0.9999,0.075, held
          | EQUANTICOS_SNAP_PREVIEW target=top-right geometry=640,28,640x336
  screen 36/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,76,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=top-right geometry=640,60,640x304
  screen 37/58  1280x800, 2 pixels as expected (...), pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 38/58  1280x800, 2 pixels as expected (...), pointer to 0.5,0.205, drag to 0.25390625,0.205, held
          | EQUANTICOS_GUIDES x=0 y=none
  screen 39/58  1280x800, 2 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=1,180,640x400
  screen 40/58  1280x800, 1 pixels as expected (...), alt down
          | EQUANTICOS_MODIFIERS alt=down ctrl=up shift=up logo=up
  screen 41/58  pointer to 0.25078125,0.205, drag to 0.25390625,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=5,180,640x400
  screen 42/58  pointer to 0.25390625,0.205, alt up, drag to 0.5,0.205
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 43/58  pointer to 0.5,0.205, drag to 0.5,0.83
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,680,640x400
          | EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40
  screen 44/58  72x72 at 604,714 as images/desktop/golden/dock-tint.ppm, pointer to 0.5,0.83, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 45/58  pointer to 0.3023,0.205
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 46/58  308x260 at 354,177 as images/desktop/golden/window-menu.ppm, pointer to 0.3109375,0.28875
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=left
  screen 47/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 48/58  pointer to 0.05234375,0.055
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 49/58  pointer to 0.146875,0.1, left click
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=restore
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 50/58  meta_l down
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=down
  screen 51/58  left down
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 52/58  left up, down down
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 53/58  pointer to 0.28359375,0.205, down up, meta_l up, left click
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 54/58  1280x800, 2 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-minimised.ppm, pointer to 0.5,0.9375, left click
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_UNMINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 55/58  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.205, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x640
  screen 56/58  1280x800, 6 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-glass.ppm, pointer to 0.9999,0.5
  screen 57/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,180,640x400
  screen 58/58  1280x800, 14 pixels as expected (...), 64x64 at 289,550 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_SHOWN size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=740x640
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_SHOWN size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=540x640
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=690x430
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x304
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=1280x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | ...
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers clock=system desktop=click-received close=received maximise=restored gl=llvmpipe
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

Las esquinas y las sombras fallan en voz alta del mismo modo. Con el contenido sin recortar y todas
las sombras de e1, el último paso nombra los píxeles: `(309,380) is #0d2139, expected #0c1d31` junto a
la ventana, y
`(320,579) is #80b85c, expected #0c1c31` en la esquina del contenido. Ese paso lee la pantalla mientras
`boot-check` termina el boot, y al principio forge solo informaba de que el socket de QEMU había
desaparecido: ahora una comprobación de pantalla da la discrepancia de la primera captura además de la
de la última, que para entonces es una pantalla negra. Un shader que no compila detiene el compositor
de inmediato (`shaders: Failed to compile Shader`), como hizo la primera sombra por una palabra que
GLSL reserva, `cast`.

Y también el redimensionado. Sin el anclaje al confirmar, el arrastre de la esquina deja la ventana en
`320,180` y el paso que espera `geometry=270,150,690x430` nunca se ejecuta; con asas en una ventana
maximizada, el paso en su borde se detiene con `(1273,400) is #ffffff, expected #80b85c`, el puntero
↔ donde debería estar la flecha. Al principio esa comprobación pasaba de las dos maneras: su puntero
se detenía 0.02 px antes de donde estaría la franja. El primer arrastre colgó el compositor por
completo: el final del grab preguntaba al puntero dónde estaba desde dentro del propio grab del
puntero, y se esperaba a sí mismo.

Y también el snapping. Con la vista previa reducida 8 px hacia dentro en lugar de 6, el paso que
mantiene el arrastre en el borde izquierdo se detiene con `(320,34) is #0f2540, expected #558fc8`,
donde debería estar el borde de la vista previa. Su primera ejecución se atascó después del cuarto:
la ventana se informó como desacoplada mientras todavía se veía con el tamaño del cuarto, así que el
paso que la esperaba de vuelta en `320,180,640x400` nunca se ejecutó.

Y también los bordes magnéticos. Con la atracción a 3 px en lugar de 8, no aparece ninguna guía y la
prueba se detiene tras el arrastre a 5 px del lado. Las primeras ejecuciones del paso de Alt también
se detuvieron: el compositor veía Alt pulsado y soltado después de todo el arrastre, aunque forge lo
enviaba primero. El teclado y la tableta son dos dispositivos, y un compositor que lee la entrada
con retraso toma por turnos los eventos en cola de uno y de otro. Una ventaja de 600 ms aguantó un
tiempo y volvió a perder la carrera cuando la prueba creció, así que ahora la prueba espera el propio
aviso del compositor de que Alt está pulsado antes de arrastrar.

Y también el snap assist y el borde compartido. Con el emparejamiento desactivado, el paso posterior
al arrastre del borde compartido se detiene con `(700,400) is #0d2139, expected #99d771`: el
escritorio, donde la ventana dma-buf debería haber crecido. Con la tarjeta abriéndose sobre una
mitad ocupada, el paso que vuelve a acoplar la ventana de software se detiene con
`(320,400) is #29353c, expected #acf27f`: la tarjeta, sobre la ventana dma-buf. La primera ejecución
se atascó después del arrastre: cada ventana se informa como desacoplada, en su mitad, antes de
informarse como redimensionada, y el paso esperaba la línea equivocada. Una posterior se detuvo con
la ventana dma-buf de 650 de ancho: un tamaño pedido mientras el probe dibujaba el anterior esperaba
al siguiente evento para dibujarse.

Y también el cristal. Con su desenfoque reducido a una desviación típica de 0.3, el paso que compara
el dock y su etiqueta se detiene con
`711 of 21560 pixels differ from images/desktop/golden/dock-hover.ppm`: la etiqueta muestra nítidos
los mosaicos que hay debajo.

Y también su tinte. Con la tinta fijada en clara, el dock nunca pasa a tinta oscura sobre la
ventana: conserva la tinta clara y oscurece su cristal con ink-950 en su lugar
(`fill=#0b1020@0.40`), y la prueba se detiene ahí. Sus primeras ejecuciones encontraron dos
defectos. El recorte redondeado de una ventana con marco se leía según dónde está un píxel en el
frame, así que en el fondo del cristal, dibujado fuera de pantalla en el origen de su región, la
ventana bajo el dock quedaba recortada: ahora el recorte se desplaza con el lugar donde se dibuja la
ventana. Y el paso del borde compartido se atascaba con la ventana en su lado anterior: el configure
de la pulsación, que quita a una ventana acoplada sus estados tiled, recibía su ack después de
soltar, y el compositor soltaba entonces el anclaje del redimensionado; ahora lo mantiene hasta que
el cliente ha dado el ack de cada configure.

Y también el dock. Con el punto de ejecución dibujado 1 px más arriba, el paso del dock se detiene con
`48 of 14112 pixels differ from images/desktop/golden/dock.ppm (the first at 576,779: #606572 where the reference has #232838)`.
Su primera ejecución se detuvo en la ventana maximizada con `(0,700) is #36485f, expected #0f2540`: el
borde de 1 px de la ventana, que antes ocultaba la parte inferior de la pantalla, ahora se ve por
encima de la reserva del dock, y el paso lo lee ahí.

Y también el menú de ventana. Con los contornos dibujados 8 px hacia dentro en lugar de 4, el paso
sobre el mosaico de la mitad izquierda se detiene con
`(5,500) is #0f2540, expected #66a9ea; (634,650) is #0d2037, expected #66a9ea`: el escritorio y la
ventana, donde deberían estar los lados del contorno. Sus primeras ejecuciones leían el lado derecho
del contorno bajo el propio menú, y después bajo la sombra del menú, un poco más oscura: la
comprobación lo lee 150 px más abajo.

## Los marcadores del compositor

En un boot de prueba (`equanticos.test=1`) el compositor imprime una línea por cada hecho que la prueba
comprueba; fuera de las pruebas no imprime nada:

| Línea | Cuándo |
|---|---|
| `EQUANTICOS_GLASS surface=<top-bar\|dock\|dock-label> ink=<light\|dark> fill=<#rrggbb>@<alpha>` | un frame que muestra la barra con otro tinte está en la pantalla |
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id> glass=<blur\|solid>` | su primer frame está en la pantalla; la sesión es la sesión de logind en la que corre, y `glass` dice si las superficies del shell se apoyan sobre cristal o sobre la alternativa sólida |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | con su primer frame: la etiqueta, la familia que eligió el sistema de fuentes (`none` sin fuentes) y dónde está |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | un frame que muestra una ventana nueva está en la pantalla; la geometría es la del contenido, la barra está encima |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | un frame que muestra la ventana en un lugar nuevo está en la pantalla, una vez terminado un arrastre |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | un frame que muestra la ventana maximizada, al tamaño que dibujó su cliente, está en la pantalla |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | lo mismo, de vuelta de maximizada |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | un frame que muestra la ventana con otro tamaño, en el mismo estado, está en la pantalla |
| `EQUANTICOS_WINDOW_SNAPPED app_id=<id> target=<target> geometry=...` | un frame que muestra la ventana acoplada a una mitad o a un cuarto (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`), o a otro, está en la pantalla |
| `EQUANTICOS_WINDOW_UNSNAPPED app_id=<id> geometry=...` | un frame que muestra la ventana flotante de nuevo está en la pantalla |
| `EQUANTICOS_GUIDES x=<x\|none> y=<y\|none>` | un frame que muestra las guías de los lados atraídos de una ventana arrastrada está en la pantalla; cada valor es la columna o la fila en la que se dibuja la guía |
| `EQUANTICOS_SNAP_PREVIEW target=<target> geometry=<x>,<y>,<w>x<h>` | un frame que muestra la vista previa de un objetivo de snapping está en la pantalla; la geometría es la del objetivo, la de la ventana con marco con su barra |
| `EQUANTICOS_SNAP_ASSIST side=<left\|right> apps="<name>, <name>, ..."` | un frame que muestra la tarjeta del snap assist para esa mitad, que ofrece esas ventanas, está en la pantalla |
| `EQUANTICOS_SNAP_ASSIST closed` | un frame sin la tarjeta está en la pantalla |
| `EQUANTICOS_WINDOW_MENU app_id=<id> shown` | un frame que muestra el menú de ventana sobre esa ventana está en la pantalla |
| `EQUANTICOS_WINDOW_MENU app_id=<id> hover=<choice>` | un frame que muestra esa opción iluminada está en la pantalla: `restore`, `left`, `right`, `top`, `bottom`, `fill`, `two`, `three`, `four`, `display` o `centre` |
| `EQUANTICOS_WINDOW_MENU closed` | un frame sin el menú está en la pantalla |
| `EQUANTICOS_MODIFIERS alt=<down\|up> ctrl=<down\|up> shift=<down\|up> logo=<down\|up>` | los modificadores del teclado cambiaron; se imprime cuando el compositor lee la tecla, no en un vblank |
| `EQUANTICOS_WINDOW_MINIMISED app_id=<id> geometry=...` | un frame sin la ventana minimizada está en la pantalla; la geometría es donde estaba, y adonde vuelve |
| `EQUANTICOS_WINDOW_UNMINIMISED app_id=<id> geometry=...` | un frame que muestra la ventana de vuelta del dock está en la pantalla |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | un frame sin la ventana está en la pantalla |
| `EQUANTICOS_POINTER x=<x> y=<y>` | un frame que muestra el puntero donde lo movió la entrada está en la pantalla |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | un frame que muestra la barra superior con el nombre de otra aplicación u otro minuto está en la pantalla; `app=""` cuando no hay ninguna ventana activa |
| `EQUANTICOS_DOCK apps="<name>, <name>, ..."` | un frame que muestra el dock con otras aplicaciones está en la pantalla; `apps=""` cuando no hay ninguna aplicación abierta |

Cada uno se imprime en el vblank del frame que lo muestra, no cuando el frame se dibuja, de modo que
una captura tomada en esa línea muestra lo que dice. Una ventana se compara con lo último que se
imprimió de ella, así que una línea siempre significa que la pantalla cambió. Las mismas líneas van a
`/run/user/0/marks`, donde `boot-check`, que no puede leer la consola, encuentra lo que la
pantalla ya mostró.
