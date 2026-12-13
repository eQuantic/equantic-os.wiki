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
| `[test.display]` | comprueba lo que la imagen dibuja en su pantalla ([más abajo](#comprobar-la-pantalla)) |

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
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot net=10.0.2.15/24
```

o, cuando el estado no es `running` o algún dato es incorrecto:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

seguida de cada unidad fallida y las últimas líneas de su journal, para que un fallo pueda corregirse
sin volver a ejecutar.

Lo que comprueba depende de los archivos que el overlay de la imagen pone en `/etc/equanticos/`:

| Archivo | Comprueba |
|---|---|
| `expect-disk` | `/usr` es erofs, montado desde un slot usr; `/` es ext4; systemd-boot lo arrancó (su variable EFI `LoaderInfo`) |
| `expect-network` | DHCP dio una dirección IPv4 en 30 segundos |
| `expect-display` | `kms-probe` fijó un modo y dibujó ([Gráficos](Graphics-es)) |

Un nuevo tipo de dato sigue el mismo camino: un archivo que dice que la imagen lo espera, una
comprobación en `boot-check`, y una palabra en `problems` cuando falla.

## Comprobar la pantalla

Una línea de consola que dice «dibujé» no demuestra nada sobre la pantalla. `[test.display]` lee la
pantalla de vuelta desde el dispositivo de pantalla de QEMU y comprueba sus píxeles:

```toml
[test.display]
after = "EQUANTICOS_KMS_OK"
pixels = [
    { at = [0.25, 0.25], rgb = "#e0352b" },
    { at = [0.75, 0.25], rgb = "#2bb24c" },
    { at = [0.25, 0.75], rgb = "#1e5eff" },
    { at = [0.75, 0.75], rgb = "#f5f5f7" },
]
```

Con ella, QEMU arranca con una pantalla virtio-gpu (y sin VGA por defecto, que de otro modo sería la
pantalla leída) y un socket QMP. Cuando `after` llega a la consola, forge toma un `screendump`, y la
prueba falla a menos que cada píxel esté dentro de `tolerance` (8 por defecto) de su color en cada
canal. Las posiciones son fracciones de la pantalla, así que la comprobación vale sea cual sea el
modo que eligiera el guest. Reintenta durante unos segundos, ya que el host puede mostrar un frame
tarde, y la prueba también falla si `after` nunca llegó. La captura se queda en
`out/images/<image>/screen.ppm`.

## Escenarios

Una imagen de disco también puede tener `[[scenario]]`: varios boots en una sola ejecución de QEMU,
con el guest reiniciándose solo, y cada escenario con `steps` ordenados que deben llegar todos a la
consola en orden. Prueban actualizaciones y rollbacks, y [Actualizaciones y
rollback](Updates-es#los-escenarios) los describe.

## Cuando una prueba falla

forge imprime la línea que la hizo fallar, o el paso que esperaba cuando se agotó el tiempo, y la ruta
del log. Leer el log desde el final suele bastar: `boot-check` imprime las unidades fallidas con sus
propias palabras.
