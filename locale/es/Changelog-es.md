# Changelog

> 🌐 Esta página en: [English](Changelog) · [Português](Changelog-pt-BR) · **Español** · [Français](Changelog-fr) · [Deutsch](Changelog-de)

Cada hito de eQuanticOS, del más nuevo al más antiguo: qué trajo, y dónde leer el resto. Todavía no
hay releases numeradas; cada hito es un commit en `main`, y su prueba es lo que lo demuestra. Lo que
viene después está en la [Hoja de ruta](Roadmap-es).

## Hito 8l: el menú de ventana

*20 de diciembre de 2026* · [`f177ae4`](https://github.com/eQuantic/equantic-os/commit/f177ae4)

Dejar el puntero sobre el control de maximizar de una ventana abre el menú de ventana, como lo hace
macOS desde el mismo botón y como lo dibuja el board 20: sobre cristal Thick, "Return to previous
size" una vez colocada la ventana, las cuatro mitades, después llenar, lado a lado, tres y cuatro,
que colocan las ventanas que hay justo detrás de ella en su orden de apilamiento, y luego "Move to
display" y "Centre". Sobre una opción, cada ventana que coloca aparece contorneada donde quedará, y
el pie nombra sus teclas, que también funcionan sin el menú: Super con las flechas, Alt para las
mitades superior e inferior, Alt y un dígito para las disposiciones, C para centrar y Z para el
menú. Un clic en el control sigue maximizando. La prueba del escritorio abre el menú, lo compara con
una imagen de referencia, acopla la ventana a la izquierda desde él y la devuelve, y después hace lo
mismo con Super ← y Super ↓. Véase [Gráficos](Graphics-es#el-menú-de-ventana).

## Hito 8k: el tinte adaptativo del cristal

*20 de diciembre de 2026* · [`6dc5ecc`](https://github.com/eQuantic/equantic-os/commit/6dc5ecc)

El tinte de las barras sigue a lo que hay detrás de ellas, como Apple adapta el cristal de las barras
de herramientas y como lo dibuja el board 07: como mucho cuatro veces por segundo, el compositor lee
de vuelta el fondo desenfocado bajo la barra superior, el dock y su etiqueta, y su tinta pasa a
oscura sobre contenido claro y a clara sobre contenido oscuro, con una histéresis de 0.1 para que
nunca parpadee. El relleno que hay debajo es el mínimo que mantiene la tinta a 4.5 : 1 en el peor
píxel, y el símbolo de la barra superior pasa a color bajo tinta oscura. La prueba del escritorio
arrastra una ventana bajo el dock y lee cómo el dock pasa a tinta oscura. Por el camino se
corrigieron dos defectos: el fondo del cristal recortaba las ventanas con marco en el lugar
equivocado, y un redimensionado podía olvidar su anclaje cuando el cliente daba tarde el ack de un
configure. Véase [Gráficos](Graphics-es#tinte-adaptativo).

## Hito 8j: el cristal

*20 de diciembre de 2026* · [`819dd8f`](https://github.com/eQuantic/equantic-os/commit/819dd8f)

Los controles del shell se apoyan sobre cristal: la barra superior, el dock y su etiqueta, y la
tarjeta del snap assist desenfocan y saturan lo que hay detrás de ellos, bajo su relleno y un ribete
de 1 px, en los materiales del sistema de diseño, Thin para el dock y Regular para la barra superior.
Smithay 0.7 no deja que ningún elemento lea lo que hay detrás de él, así que cada fondo se vuelve a
dibujar fuera de pantalla con un damage tracker propio, y se vuelve a desenfocar solo cuando algo
detrás de él ha cambiado: reducido a la mitad tres veces y desenfocado por una gaussiana a un octavo
de su tamaño. Donde los shaders del desenfoque no compilan, las superficies se quedan en la
alternativa sólida del diseño. La prueba del escritorio lee el cristal de la barra superior sobre el
escritorio con el color de su modelo, y el dock desenfocando el borde de una ventana maximizada.
Véase [Gráficos](Graphics-es#el-cristal).

## Hito 8i: snap assist y bordes compartidos

*20 de diciembre de 2026* · [`c572e26`](https://github.com/eQuantic/equantic-os/commit/c572e26)

Después de que una ventana se acopla a una mitad, el snap assist oscurece la mitad que ha quedado
libre y ofrece las demás ventanas en una tarjeta de cristal, como lo dibuja el board 10 del canvas de
diseño: un clic en una de ellas ocupa esa mitad con ella, y "Not now", Escape o pulsar fuera cierran
la tarjeta. Un lado que comparten dos ventanas redimensiona ambas, y la línea se detiene donde
cualquiera de ellas llega a su tamaño mínimo. El probe dma-buf dibuja a cada tamaño que le pide el
compositor, así que la prueba del escritorio pone dos ventanas lado a lado desde la tarjeta y
arrastra su borde compartido. Los pasos de prueba ahora pulsan las teclas y las sueltan en pasos
separados (`keys_down`, `keys_up`), y el compositor informa de los modificadores del teclado, así
que la prueba espera a que se vea Alt antes de arrastrar. Véase
[Gráficos](Graphics-es#snap-assist-y-bordes-compartidos).

## Hito 8h: bordes magnéticos, y Alt para arrastrar libremente

*19 de diciembre de 2026* · [`4e09aa3`](https://github.com/eQuantic/equantic-os/commit/4e09aa3)

Mientras no hay ningún objetivo de snapping bajo el puntero, los lados de una ventana arrastrada se
ven atraídos hacia las líneas cercanas, como lo dibuja el board 10 del canvas de diseño: a menos de
8 px de los lados del área de trabajo o de los lados de una ventana a su altura, y gana el lado más
cercano. La línea que ha tomado un lado se muestra como una guía, 1 px de accent-300 con un
resplandor, por encima de todas las ventanas. Con Alt pulsado, la ventana arrastrada ni se ve
atraída ni se acopla. Un paso de prueba puede mantener teclas pulsadas durante su arrastre (`keys`),
600 ms antes de él, para que un compositor que lee la entrada con retraso las vea igualmente
primero, y la prueba del escritorio atrae una ventana contra el lado izquierdo, lee su guía y la
aparta arrastrándola con Alt pulsado. Véase [Gráficos](Graphics-es#snapping).

## Hito 8g: snapping a los bordes de la pantalla

*19 de diciembre de 2026* · [`7562d48`](https://github.com/eQuantic/equantic-os/commit/7562d48)

Una ventana arrastrada por su barra se acopla a los bordes de la pantalla, como la dibuja el board 10
del canvas de diseño: el borde superior la maximiza, un lado le hace ocupar esa mitad del área de
trabajo, y un lado a menos de 72 px de la parte superior o inferior del área de trabajo, ese cuarto.
Decide el puntero, y un objetivo se arma pasados 150 ms, cuando un contorno de cristal lo muestra bajo
la ventana. El cliente recibe el tamaño del objetivo y los estados `tiled` de los lados que toca.
Arrastrada 3 px, una ventana acoplada o maximizada vuelve a salir con su propio tamaño bajo el
puntero. Un paso de prueba ahora puede mantener un arrastre (`hold`, `release`), y la prueba del
escritorio lee las dos vistas previas, acopla la ventana a la mitad izquierda y al cuarto superior
derecho, y la vuelve a sacar arrastrándola. Véase [Gráficos](Graphics-es#snapping).

## Hito 8f: el dock

*16 de diciembre de 2026* · [`ea9e729`](https://github.com/eQuantic/equantic-os/commit/ea9e729)

El compositor dibuja el dock del board 07 del canvas de diseño a lo largo de la parte inferior de la
pantalla, por encima de todas las ventanas: un mosaico por aplicación abierta, agrupadas por app_id en
el orden en que se abrieron las aplicaciones, con la primera letra del nombre de la aplicación hasta
que las aplicaciones traigan iconos, y un punto de ejecución. El mosaico bajo el puntero sube con su
nombre encima, y un clic trae al frente la ventana de la aplicación que está más arriba, minimizada o
no. El control de minimizar de la barra de título funciona: una ventana minimizada sale de la pantalla
y su mosaico la devuelve, y el teclado pasa a la ventana que queda entonces arriba. El área de trabajo
termina 14 px por encima del dock, como el board 09 dibuja una ventana maximizada. La prueba del
escritorio lee el dock, alterna entre dos aplicaciones desde él, y minimiza una ventana y la devuelve.
Véase [Gráficos](Graphics-es#el-dock).

## Hito 8e: redimensionado desde los bordes

*16 de diciembre de 2026* · [`e03da10`](https://github.com/eQuantic/equantic-os/commit/e03da10)

Una ventana con marco se redimensiona desde sus asas, como las dibuja el board 10 del canvas de
diseño: una franja de 8 px en cada lado, 6 px fuera del marco y 2 px dentro, y una L de 16 px en cada
esquina, que prevalece donde se juntan los lados y abarca la esquina recortada. El asa bajo el puntero
se ilumina en accent-300 a lo largo del marco, y el puntero se convierte en la flecha de doble punta
de su dirección. Un arrastre configura al cliente con el estado `resizing` de xdg-shell una vez por
lote de entrada, dentro de sus límites y de un mínimo de 160x80, y mantiene en su sitio los lados que
no se arrastran mientras el cliente confirma cada tamaño; un cliente que dibuja su propio marco puede
iniciar el mismo arrastre. La prueba del escritorio ilumina un lado, lo arrastra hacia fuera y de
vuelta, arrastra una esquina hacia fuera y de vuelta, y no encuentra asas en una ventana maximizada.
Véase [Gráficos](Graphics-es#redimensionado).

## Hito 8d: esquinas y sombras

*15 de diciembre de 2026* · [`bda602c`](https://github.com/eQuantic/equantic-os/commit/bda602c)

Una ventana con marco tiene esquinas de 12 px en todo su contorno, el radio de la barra compacta: el
compositor recorta las superficies del cliente a la curva con un shader de textura en lugar del de
Smithay por defecto, trabajando en los propios píxeles del marco, y dibuja el borde como un anillo que
la sigue. Cada ventana proyecta la sombra del diseño, e2 cuando está activa y e1 cuando no, visible
solo fuera de su forma; una ventana maximizada tiene esquinas rectas y no tiene sombra. El puntero
solo alcanza una ventana sobre su forma. El shader de la sombra es exacto a lo largo de los bordes y
solo muestrea lo que las esquinas recortan, y eqos-chrome ejecuta el mismo modelo en la CPU, ceñido a
las matemáticas por sus pruebas; la prueba del escritorio lee las esquinas y la sombra en la pantalla
con los valores de ese modelo, y un clic en una esquina recortada debe llegar al escritorio. Véase
[Gráficos](Graphics-es#esquinas-y-sombras).

## Hito 8c: la barra superior

*15 de diciembre de 2026* · [`9b7a950`](https://github.com/eQuantic/equantic-os/commit/9b7a950)

El compositor dibuja la barra superior del diseño eQuantic Glass a lo largo de la parte superior de la
pantalla: el símbolo de eQuantic, el nombre de la aplicación activa, tomado de su entrada de
escritorio o, si no, del título de la ventana, y el reloj en la zona horaria del sistema, que despierta
al cambiar cada minuto y cuando se ajusta la hora. Las ventanas se colocan, maximizan y arrastran en el
área que queda bajo ella. La barra se dibuja en el compositor, como GNOME Shell dibuja la suya, y es
sólida hasta que llegue el cristal. eqos-chrome aprendió a rellenar trazados vectoriales, y dibuja el
símbolo a partir del propio SVG del canvas de diseño. La prueba del escritorio compara la parte
izquierda de la barra con una imagen de referencia y exige que el reloj marque la hora del sistema. Es
el primer diseño que se abrió con una sección Prior art, como ahora pide el proyecto. Véase
[Gráficos](Graphics-es#la-barra-superior).

## Hito 8b: sesiones mediante logind

*15 de diciembre de 2026* · [`b934e04`](https://github.com/eQuantic/equantic-os/commit/b934e04)

Cada imagen con systemd tiene un bus del sistema D-Bus, ejecutado por dbus-broker, y logind sobre él;
el informe del boot nombra a ambos, y un boot sin ellos falla. El compositor corre en una sesión de
logind de tipo `wayland` en seat0 y la VT 1: su unidad abre la sesión mediante un servicio PAM propio,
el `pam_systemd` de Linux-PAM la registra, y libseat, ahora construida solo con el backend de logind,
toma de logind los dispositivos de pantalla y de entrada. La prueba del escritorio lee la sesión de
vuelta desde logind y exige que el bus de usuario de la sesión responda. Linux-PAM se construye sin
`pam_unix`, ya que todavía nadie inicia sesión con una contraseña, y su build necesita libcrypt, que
ahora proporciona libxcrypt, puesto que glibc ya no la incluye; expat llega con el bus. Los boots de
la imagen de disco los bendice el propio health check de systemd, `systemd-boot-check-no-failures`,
que necesitaba el bus, en lugar del script que lo sustituía. Véase
[Gráficos](Graphics-es#el-compositor) y [Actualizaciones](Updates-es#conteo-de-boots).

## Hito 8a: marcos de ventana

*14 de diciembre de 2026* · [`cfd2bb3`](https://github.com/eQuantic/equantic-os/commit/cfd2bb3)

Las ventanas reciben el marco del sistema: la barra de título compacta del diseño eQuantic Glass,
dibujada por el compositor para cada cliente que la pide mediante xdg-decoration. El título va en
Inter, centrado en la ventana, y cerrar, minimizar y maximizar están a la izquierda, en color en la
ventana activa y neutros en las demás. Arrastrar la barra mueve la ventana, cerrar pide al cliente que
se cierre, y maximizar o un doble clic hacen que la ventana llene la pantalla y la restauran;
minimizar espera al dock. El marco lo dibuja un crate nuevo, `eqos-chrome`, cuyas pruebas corren en la
máquina de build. La prueba del escritorio compara una barra activa y una inactiva con imágenes de
referencia, arrastra, cierra, maximiza y restaura ventanas, y exige que cada cliente diga lo que
recibió; los pasos de pantalla de forge aprendieron a arrastrar y a hacer doble clic. El primer doble
clic encontró que libinput aplicaba debounce a los botones de la tableta virtual de QEMU y perdía el
segundo clic cada vez que el compositor leía la entrada tarde; ahora la tableta se marca como virtual,
como la de spice. Véase [Gráficos](Graphics-es#marcos-de-ventana).

## Hito 7b: llvmpipe

*14 de diciembre de 2026* · [`e0300be`](https://github.com/eQuantic/equantic-os/commit/e0300be)

Mesa dibuja con llvmpipe en lugar de softpipe: los shaders se compilan a código x86_64 con LLVM 23,
construido desde el código fuente como una sola biblioteca compartida con solo el target X86, y el
dibujo se reparte entre todos los núcleos. El compositor informa `renderer=gles:llvmpipe` en QEMU y el
cliente GL también dibuja con él. El build cruzado de LLVM necesita herramientas que corran en la
máquina de build, así que una receta nueva, `llvm-native`, las construye, con un `llvm-config` que
describe el LLVM x86_64 para el build de Mesa; forge ahora da a los proyectos CMake un archivo de
toolchain, y se niega a ensamblar una imagen que contenga código para otra máquina. El primer boot con
llvmpipe encontró un defecto en el compositor: ponía frames en cola sin esperar a que se dibujaran
cuando KMS no puede esperar por sí mismo, algo que el dibujo síncrono de softpipe había ocultado; ahora
espera. Véase [Gráficos](Graphics-es#el-compositor).

## Hito 7a: texto en el escritorio

*13 de diciembre de 2026* · [`bb5a8ef`](https://github.com/eQuantic/equantic-os/commit/bb5a8ef)

El compositor dibuja texto, con cosmic-text en Rust, a partir de las fuentes bajo `/usr/share/fonts`, y
la imagen del escritorio incluye Inter, la tipografía que el sistema de diseño nombra para la
interfaz. Su primer texto es una etiqueta, "eQuanticOS" en Inter SemiBold, abajo a la izquierda del
escritorio, detrás de todas las ventanas. La prueba del escritorio exige que el sistema de fuentes haya
elegido Inter y compara la región de la etiqueta con una imagen de referencia, así que otra cadena,
tamaño, peso o tipografía la hace fallar; un paso de pantalla ahora puede nombrar un `golden` así. Un
sistema sin ninguna fuente ya no tumba el compositor. En un git worktree, `./eqos` construye en el
`out/` del checkout principal. Véase [Gráficos](Graphics-es#texto).

## Hito 6b: clientes en la ruta de la GPU

*13 de diciembre de 2026* · [`017873b`](https://github.com/eQuantic/equantic-os/commit/017873b)

Los clientes pueden dibujar con EGL y OpenGL ES en sus propias ventanas, mediante la plataforma Wayland
de Mesa sobre libwayland 1.26, y entregar dma-bufs, que el compositor importa a OpenGL ES mediante
linux-dmabuf. La prueba `desktop` ahora apila tres ventanas: una wl_shm, una dma-buf de un cliente que
reserva su propio buffer en el dispositivo de pantalla, y una dibujada con OpenGL ES, y lee las tres de
vuelta desde la pantalla antes de que el clic vaya al cliente GL. El compositor informa del tipo de
buffer que envió cada ventana. Recetas nuevas: libffi, wayland, wayland-protocols y `eqos-probes`; la
toolbox construye su propio `wayland-scanner`. forge ahora comprueba los scripts de shell de los
overlays con `sh -n`, después de que un `boot-check` roto le costara a una prueba todo su timeout.
Véase [Gráficos](Graphics-es#clientes).

## Hito 6a: dibujar con OpenGL ES

*13 de diciembre de 2026* · [`ae50e3d`](https://github.com/eQuantic/equantic-os/commit/ae50e3d)

El compositor dibuja con OpenGL ES mediante Mesa 26.3.2: GBM reserva los buffers que la pantalla
muestra, EGL y el `GlesRenderer` de Smithay dibujan en ellos, y el `DrmCompositor` de Smithay los
presenta. Mesa se construye solo con softpipe, así que en el virtio-gpu de QEMU GBM recurre a
`kms_swrast` y el mismo camino corre en todas las pruebas. El compositor informa de su renderer, y la
prueba `desktop` exige `renderer=gles:` antes de leer de vuelta la ventana, el puntero y el clic como
antes; los colores salen exactos. `gcc-runtime` ahora incluye también `libstdc++`, y pixman se fue con
el renderer por software. Véase [Gráficos](Graphics-es).

## Hito 5b: nuestro propio compositor

*13 de diciembre de 2026* · [`07341ba`](https://github.com/eQuantic/equantic-os/commit/07341ba)

`eqos-compositor`, el compositor Wayland propio de eQuanticOS, en Rust sobre Smithay, maneja la
pantalla mediante KMS y dibuja por software (pixman sobre dumb buffers, todavía sin Mesa), con entrada
mediante libinput, keymaps mediante xkbcommon y dispositivos mediante libseat. Muestra las ventanas
centradas, sigue al puntero y da el teclado a la ventana en la que se hizo clic. La prueba `desktop` lo
maneja como lo haría una persona: un cliente Wayland muestra una ventana, forge la lee de vuelta desde
la pantalla, mueve el puntero mediante la tableta de QEMU y lee la flecha de vuelta, y después hace
clic, y el clic debe llegar al cliente. Recetas nuevas: pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config, seatd y `eqos-desktop`, la primera construida a partir de este repositorio (`local`)
y la primera en Rust. `kms-probe` dio paso al compositor. Mira [Gráficos](Graphics-es) y
[Pruebas](Testing-es#comprobar-la-pantalla).

## Hito 5a: píxeles en pantalla

*13 de diciembre de 2026* · [`3a22b3a`](https://github.com/eQuantic/equantic-os/commit/3a22b3a)

El kernel maneja la pantalla mediante modesetting, con DRM y virtio-gpu, y se construye libdrm
2.4.134. `kms-probe` fija el modo preferido de la pantalla y pinta cuatro cuadrantes, y la prueba de la
nueva imagen `desktop` lee la pantalla de vuelta desde QEMU mediante QMP y falla a menos que cada
cuadrante muestre su color. Su primera ejecución detectó que la captura leía la VGA por defecto de q35
en lugar de virtio-gpu. Mira [Gráficos](Graphics-es) y
[Pruebas](Testing-es#comprobar-la-pantalla).

## Hito 4: actualizaciones firmadas por HTTPS

*13 de diciembre de 2026* · [`810c577`](https://github.com/eQuantic/equantic-os/commit/810c577)

systemd-sysupdate descarga releases por HTTPS y no instala nada a menos que el manifiesto `SHA256SUMS`
lleve una firma válida de la clave de release y cada archivo coincida con él. El sistema gana networkd
con DHCP, resolved sin DNS de reserva incorporado, GnuPG 2.5.24 y sus cinco bibliotecas, y el conjunto
de CA de Mozilla en `/usr`. forge genera las claves de desarrollo y la CA de prueba, firma manifiestos
y ejecuta los escenarios contra un servidor HTTPS real, entregándole al guest su URL y su CA como
credenciales de systemd por SMBIOS. Escenarios nuevos: `untrusted-signature` y `corrupt-download`.
Mira [Actualizaciones y rollback](Updates-es) y [Red y confianza](NetworkAndTrust-es).

## Hito 3b: actualizaciones A/B atómicas con rollback automático

*13 de diciembre de 2026* · [`555e892`](https://github.com/eQuantic/equantic-os/commit/555e892)

systemd-sysupdate instala una versión nueva en el slot libre de `/usr` y su UKI con tres intentos. Una
versión que arranca bien se bendice y se conserva; una que falla tres veces se abandona, y systemd-boot
vuelve a la versión anterior. `equanticos-health-check` decide qué significa «bien» sin D-Bus, y un
preset `disable *` final evita que systemd habilite unidades que nadie eligió. Los primeros
escenarios: `update` y `rollback`. Mira [Actualizaciones y rollback](Updates-es#conteo-de-boots).

## Hito 3a: un disco GPT mediante UEFI

*13 de diciembre de 2026* · [`082b311`](https://github.com/eQuantic/equantic-os/commit/082b311)

La imagen `disk`: un disco GPT hecho por systemd-repart, con una ESP, dos slots de `/usr` (erofs, solo
lectura) y una raíz ext4. Arranca mediante OVMF, systemd-boot y una UKI construida con el `ukify` de
nuestro systemd, con un initrd de systemd que monta `/usr` desde el slot que nombra la UKI. Mira
[Proceso de arranque](BootProcess-es) y [Disposición del disco](DiskLayout-es).

## Hito 2: systemd como PID 1

*13 de diciembre de 2026* · [`8425336`](https://github.com/eQuantic/equantic-os/commit/8425336)

systemd 262 arranca limpiamente la imagen `base`, con las bibliotecas de util-linux debajo.
`boot-check` espera a `systemctl is-system-running --wait` e informa de `running` o de cada unidad
fallida con su journal. Mira [Pruebas](Testing-es#boot-check).

## Hito 1: una base arrancable construida desde el código fuente

*11 de diciembre de 2026* · [`2f5d8df`](https://github.com/eQuantic/equantic-os/commit/2f5d8df)

forge, la toolbox y las primeras recetas: Linux 7.3.8, glibc 2.44 y busybox, compilados de forma
cruzada desde un host arm64 a x86_64 y arrancados en QEMU por la imagen `minimal`, cuya prueba pasa con
el marcador que imprime su `/init`. Cada fuente fijada con sha256, `/usr` unificado impuesto. Mira
[Primeros pasos](GettingStarted-es) y [Recetas](Recipes-es).
