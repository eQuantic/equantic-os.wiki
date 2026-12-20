# Pruebas

> 🌐 Esta página en: [English](Testing) · [Português](Testing-pt-BR) · **Español** · [Français](Testing-fr) · [Deutsch](Testing-de)

**La prueba es un boot.** Un cambio en una receta, una imagen o forge está terminado cuando `./eqos
test <image>` pasa, no cuando compila. Una prueba arranca la imagen en QEMU, sin pantalla, y lee su
consola serie línea a línea. Solo pasa cuando la propia imagen imprime su marcador de éxito y después
se apaga.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` ejecuta una prueba de una imagen: `boot` para la prueba de un solo boot, o el nombre de un
escenario.

## La prueba de un solo boot

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Campo | Significado |
|---|---|
| `pass` | el boot pasa solo cuando este texto llega a la consola |
| `fail` | cualquiera de estos en la consola hace fallar el boot al instante |
| `timeout_secs` | cuánto esperar a `pass` |
| `cmdline` | se añade a la línea de comandos del kernel en los boots de prueba |
| `[[test.display]]` | pasos que comprueban la pantalla de la imagen y manejan su puntero ([más abajo](#comprobar-la-pantalla)) |

Tras `pass`, QEMU debe terminar limpiamente: la imagen se apaga sola. Una prueba que alcanza su
marcador pero deja QEMU en ejecución, o termina con un error, falla. Cada línea de la consola se
escribe en `out/images/<image>/boot.log`.

Una imagen de disco arranca con `-snapshot`, de modo que el disco se queda como se construyó, y recibe
la línea de comandos adicional mediante SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), porque su
línea de comandos está sellada dentro de su UKI.

## boot-check

`equanticos.test=1` en la línea de comandos es lo que convierte un boot en un boot de prueba. En las
imágenes con systemd, `equanticos-boot-check.service` ejecuta `/usr/lib/equanticos/boot-check` cuando
el boot ha terminado. Espera a `systemctl is-system-running --wait`, reúne datos, imprime una línea
y, en un boot de prueba, apaga la máquina:

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot bus=active logind=active activatable=yes net=10.0.2.15/24
```

o, cuando el estado no es `running` o algún dato es incorrecto:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

precedida de cada unidad fallida y las últimas líneas de su journal, para que un fallo pueda corregirse
sin volver a ejecutar: una prueba deja de leer la consola en la línea del veredicto, y lo que viniera
después no llegaría al log de la prueba.

Cada imagen con systemd informa de su bus del sistema y de logind (`bus=active logind=active`), y de
si el bus conoce los servicios que puede arrancar bajo demanda (`activatable=yes`); un boot al que le
falta cualquiera de los tres falla. Lo demás que comprueba depende de los archivos
que el overlay de la imagen pone en `/etc/equanticos/`:

| Archivo | Comprueba |
|---|---|
| `expect-disk` | `/usr` es erofs, montado desde un slot usr; `/` es ext4; systemd-boot lo arrancó (su variable EFI `LoaderInfo`) |
| `expect-network` | DHCP dio una dirección IPv4 en 30 segundos |
| `expect-desktop` | en un boot de prueba, el compositor corre en una sesión de logind en seat0 y la VT 1, de tipo `wayland` y activa, cuyo bus de usuario responde; tres clientes de prueba mostraron sus ventanas, el GL recibió el clic de la prueba, el reloj de la barra superior mostró la hora del sistema, el dma-buf recibió el cierre que envió su marco, y el de software fue maximizado y restaurado, estos dos últimos esperados hasta tres minutos cada uno mientras corren los pasos de pantalla ([Gráficos](Graphics-es#la-prueba)) |

Un nuevo tipo de dato sigue el mismo camino: un archivo que dice que la imagen lo espera, una
comprobación en `boot-check`, y una palabra en `problems` cuando falla.

## Comprobar la pantalla

Una línea de consola que dice «dibujé» no demuestra nada sobre la pantalla. Los pasos `[[test.display]]`
leen la pantalla de vuelta desde el dispositivo de pantalla de QEMU, comprueban sus píxeles y manejan
el puntero del guest:

```toml
[[test.display]]
wait = "EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client"
pixels = [
    { at = [0.05, 0.05], rgb = "#0f2540" },  # the desktop
    { at = [0.30, 0.30], rgb = "#80b85c" },  # the window
]
pointer = [0.5, 0.5]

[[test.display]]
wait = "EQUANTICOS_POINTER"
pixels = [{ at = [0.5, 0.5], offset = [2, 6], rgb = "#ffffff" }]  # inside the arrow
click = "left"

[[test.display]]
wait = "EQUANTICOS_CLIENT_CLICK button=272"
```

| Campo | Significado |
|---|---|
| `wait` | el paso se ejecuta cuando este texto llega a la consola |
| `pixels` | cada píxel debe estar dentro de `tolerance` de su color en cada canal |
| `at`, `offset` | dónde: fracciones de la pantalla, más un número fijo de píxeles para algo de tamaño fijo dibujado allí |
| `tolerance` | por canal, 8 por defecto |
| `golden` | `{ at = [x, y], size = [w, h], file = "<path>" }`: la región en ese píxel, de ese tamaño, debe coincidir con el archivo PPM (relativo a la raíz del repositorio) dentro de `tolerance`; con `FORGE_UPDATE_GOLDENS=1` la región se escribe en el archivo en lugar de compararse |
| `pointer` | tras la comprobación, mueve el puntero aquí, como fracciones de la pantalla |
| `click` | tras la comprobación y el movimiento, pulsa y suelta `left`, `right` o `middle` |
| `clicks` | cuántas veces hacer clic, 1 por defecto: 2 es un doble clic |
| `drag_to` | tras el movimiento, pulsa el botón izquierdo, mueve el puntero a este punto (fracciones de la pantalla) en diez pasos y lo suelta; el arrastre empieza en `pointer` |
| `hold` | con `drag_to`, mantiene el botón pulsado al final del arrastre, para que los pasos siguientes lean la pantalla mientras sigue pulsado |
| `release` | tras la comprobación y el movimiento del paso, suelta el botón que un `hold` mantuvo pulsado; un paso rechaza un arrastre o un clic mientras sigue pulsado |
| `keys_up` | tras la comprobación, el movimiento y soltar el botón, suelta estas teclas, con los nombres de QEMU (`alt`, `shift`, `ctrl`, `esc`), que un paso anterior pulsó; se rechaza para una tecla que no está pulsada |
| `keys_down` | después pulsa estas teclas, antes del arrastre o el clic del paso, y las mantiene pulsadas hasta el `keys_up` de un paso posterior; se rechaza para una tecla ya pulsada. El paso siguiente puede esperar a que el guest las informe antes de arrastrar: un compositor que lee la entrada con retraso puede tomar los eventos del teclado después de los de la tableta |

Con pasos, QEMU arranca con una pantalla virtio-gpu (y sin VGA por defecto, que de otro modo sería la
pantalla leída), un teclado y una tableta virtio, y un socket QMP. Los pasos se ejecutan en orden, cada
uno en su propia línea de la consola: forge toma un `screendump` y comprueba los píxeles, reintentando
durante unos segundos, ya que el host puede mostrar un frame tarde, y después envía el puntero y el
botón mediante `input-send-event` de QMP. Un clic se mantiene 50 ms, y los dos clics de un doble clic
van separados por 150 ms, como los enviaría una mano. La prueba falla si un píxel es incorrecto,
nombrando el píxel y lo que encontró, o si la línea de un paso nunca llegó. Cuando la primera captura
y la última no coinciden en lo que está mal, se nombran ambas: el guest puede terminar su boot y
apagarse mientras un paso espera, y entonces la última captura es negra, o ni siquiera puede tomarse.
La última captura se queda en `out/images/<image>/screen.ppm`.

Cada paso de pantalla deja además su propia imagen, en `out/images/<image>/screens/`, numeradas en
orden: la pantalla tal como el paso la encontró, antes de que se moviera el puntero, con cada píxel
leído rodeado y la región de cada imagen de referencia enmarcada, en verde donde la comprobación se
cumplió y en rojo donde no. Un paso que falla guarda la captura en la que su comprobación falló por
primera vez. `screens/index.html` recorre los pasos: el marcador de cada uno, lo que hizo o por qué
falló, lo que cada comprobación esperaba y encontró, y su imagen. Se vuelve a escribir después de cada
paso, así que una prueba que se detiene a medias lo deja completo hasta ahí, y forge dice dónde está
al final de la prueba (`screens out/images/desktop/screens/index.html`). Las imágenes son PNG, de unas
decenas de kilobytes cada una.

El paso de la prueba del escritorio que deja el puntero en el lado de una ventana, con el lado
iluminado, el puntero ↔ y los tres píxeles que lee:

![El paso de pantalla 16 de la prueba del escritorio, con sus tres comprobaciones rodeadas en verde](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-passed.png)

El quinto paso de la misma prueba con el color del escritorio esperado mal a propósito: el píxel leído
en 64,40 aparece rodeado en rojo y los demás en verde, y la imagen de referencia de la barra inactiva,
a la que el paso nunca llegó, no se marca:

![El paso de pantalla 5 de la prueba del escritorio fallando, con el píxel erróneo rodeado en rojo](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-failed.png)

Una imagen de referencia (`golden`) guarda lo que una comprobación de píxeles no puede: que la pantalla
muestra un texto dado, en una tipografía y un tamaño dados. Es la salida del propio compositor, escrita
una vez con `FORGE_UPDATE_GOLDENS=1 ./eqos test <image>`, mirada y confirmada con commit junto a la
imagen (`images/desktop/golden/`). Un fallo nombra cuántos píxeles difieren y el primero de ellos.
Reescribe el archivo solo cuando el cambio lo pretende: la referencia es la prueba de que nada más se
movió.

El guest dice cuándo mirar. El compositor imprime sus marcadores en el vblank del frame que muestra lo
que dicen ([Gráficos](Graphics-es#los-marcadores-del-compositor)), así que la captura tomada en esa
línea lo muestra.

## Probar el escritorio por VNC

`./eqos run desktop --display` ([Comandos](Commands-es#run)) es como una persona prueba el escritorio,
y `scripts/check-desktop-over-vnc.py` lo arranca del mismo modo y lo comprueba desde el host. Ejecuta
ese comando en un terminal propio y lee la dirección y la contraseña que imprime forge; después, como
cliente VNC en el host:

1. exige que el servidor rechace una contraseña incorrecta y no ofrezca ninguna otra autenticación, que
   el puerto esté cerrado en la dirección exterior del host, y que `./eqos screen --url` dé la
   dirección y la contraseña que imprimió forge;
2. espera a que la pantalla muestre la sesión tal como arranca fuera de un boot de prueba: el cristal
   de la barra superior, la ventana del probe de software, la ventana del probe dma-buf encima de ella
   y un punto de ejecución bajo cada uno de los dos mosaicos del dock;
3. arrastra la ventana dma-buf por su barra hasta el borde izquierdo y la mantiene allí hasta que
   aparece la vista previa de la mitad izquierda, como la espera una persona, y entonces la suelta: la
   ventana ocupa la mitad izquierda y el snap assist oscurece la derecha;
4. pulsa Escape: la mitad derecha deja de estar oscurecida.

Después escribe `systemctl poweroff` en la consola y exige que `./eqos` termine con estado 0. Una
comprobación que nunca se cumple falla con el color que leyó en cada punto incorrecto y la captura de
pantalla. Todas las capturas de pantalla y el log de la consola se quedan en
`out/images/desktop/vnc/`.

```bash
scripts/check-desktop-over-vnc.py
```

Necesita Docker, Python 3 y `openssl`: la autenticación por contraseña de VNC cifra el desafío del
servidor con DES, del que Python carece. CI ejecuta solo su `--self-test`, que comprueba ese cifrado
contra el ejemplo de FIPS 81; ejecutar el boot le corresponde al autor cuando cambian `run`, `./eqos` o
la sesión del escritorio.

## Escenarios

Una imagen de disco también puede tener `[[scenario]]`: varios boots en una sola ejecución de QEMU,
con el guest reiniciándose solo, y cada escenario con `steps` ordenados que deben llegar todos a la
consola en orden. Prueban actualizaciones y rollbacks, y [Actualizaciones y
rollback](Updates-es#los-escenarios) los describe.

## Cuando una prueba falla

forge imprime la línea que la hizo fallar, o el paso que esperaba cuando se agotó el tiempo, y la ruta
del log. Leer el log desde el final suele bastar: `boot-check` imprime las unidades fallidas con sus
propias palabras.
