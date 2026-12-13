# Disposición del disco

> 🌐 Esta página en: [English](DiskLayout) · [Português](DiskLayout-pt-BR) · **Español** · [Français](DiskLayout-fr) · [Deutsch](DiskLayout-de)

`./eqos image disk` escribe `out/images/disk/disk.raw`, un disco GPT que arranca como un sistema
operativo sellado: el sistema es una única imagen de solo lectura, y los datos propios de la máquina
viven aparte.

| Partición | Tipo GPT | Sistema de archivos | Tamaño | Contiene |
|---|---|---|---|---|
| ESP (`ESP`) | `esp` | vfat | 512M | systemd-boot y una UKI por cada versión instalada |
| slot usr A (`equanticos_<version>`) | `usr-x86-64` | erofs, solo lectura | 1G | `/usr`: todo el sistema operativo |
| slot usr B (`_empty`) | `usr-x86-64` | ninguno todavía | 1G | donde se escribirá la siguiente versión |
| raíz (`equanticos-root`) | `root-x86-64` | ext4 | 512M | `/etc`, `/var`, `/home` |

## Por qué /usr es una partición

Todo lo que el sistema incluye está bajo `/usr`: programas, bibliotecas, unidades, configuración por
defecto, el bundle de CA, la clave que firma las actualizaciones. Hacer de él un sistema de archivos
separado, de solo lectura y comprimido da:

- **Una versión es un archivo.** Una release es la imagen de `/usr` más su UKI, escrita entera y
  comprobada entera. No hay estado de gestor de paquetes que se desvíe.
- **Nada cambia el sistema a sus espaldas.** erofs es de solo lectura por diseño; un sistema en
  ejecución no puede modificar la imagen desde la que arrancó.
- **Dos versiones lado a lado.** Con dos slots, una versión nueva se escribe en el que no está en uso
  y arrancarla es una elección que se hace en el cargador de arranque. La antigua sigue siendo
  arrancable hasta que la nueva se ha demostrado ([Actualizaciones](Updates-es)).

La partición raíz guarda solo lo que es propio de la máquina: `/etc` para la configuración local sobre
los valores por defecto de `/usr`, `/var` para el estado, `/home` para los archivos de las personas.
Una actualización nunca escribe ahí.

## Cómo se construye el disco

Las particiones se definen en `images/disk/repart.d/` y las escribe **systemd-repart**, sin conexión,
sin root ni dispositivos loop:

```ini
# /usr slot A: the version this image ships, read-only.
[Partition]
Type=usr-x86-64
Label=equanticos_@VERSION@
Format=erofs
CopyFiles=/usr:/
ReadOnly=yes
SizeMinBytes=1G
SizeMaxBytes=1G
```

forge rellena `@VERSION@` con la versión de la imagen (`[disk] version` en `image.toml`). El tipo debe
nombrar la arquitectura: un `Type=usr` a secas significa la de la máquina de build (arm64 en un host
Apple Silicon), y forge lo rechaza.

Antes de que corra repart, forge ensambla una versión del sistema:

1. Descomprime los paquetes y los overlays en un árbol, añade `IMAGE_ID` e `IMAGE_VERSION` a
   `os-release`, y pone la mitad pública de la clave de release en
   `/usr/lib/systemd/import-pubring.pgp`.
2. Saca `/usr` del árbol: se convierte en el slot A. El resto se convierte en la partición raíz, con
   los puntos de montaje `/usr` y `/efi` vacíos.
3. Construye el initrd a partir de `[disk] initrd_packages` e `images/disk/initrd-overlay/`.
4. Rellena la ESP: systemd-boot como `EFI/BOOT/BOOTX64.EFI`, `images/disk/esp/` (la configuración del
   cargador) y la UKI construida con el `ukify` de nuestro systemd.

La ESP es de 512M porque un sistema de archivos FAT32 necesita suficientes clusters para que el
firmware lo lea; con 256M salía demasiado pequeña y OVMF la ignoraba.

## Arrancarlo

```bash
./eqos test disk
```

```bash
./eqos run disk
```

Un boot de prueba usa `-snapshot`: el disco se queda como se construyó. `run` lo arranca de verdad, y
lo que cambia (la partición raíz, una segunda versión en el slot B, los contadores de boot) se queda.
