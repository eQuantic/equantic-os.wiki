# Proceso de arranque

> 🌐 Esta página en: [English](BootProcess) · [Português](BootProcess-pt-BR) · **Español** · [Français](BootProcess-fr) · [Deutsch](BootProcess-de)

Esta página sigue la imagen `disk` desde el encendido hasta un sistema en ejecución. Es el camino que
seguirá el sistema en hardware real. Las imágenes con initramfs (`minimal`, `base`, `desktop`) se
saltan la primera mitad: QEMU carga directamente su kernel y su initramfs, y systemd arranca desde el
initramfs como PID 1.

## La cadena

```
UEFI firmware
 └─ systemd-boot          EFI/BOOT/BOOTX64.EFI on the ESP
     └─ UKI               EFI/Linux/equanticos_<version>.efi
         ├─ kernel
         ├─ initrd        systemd, udev, mount tools
         └─ cmdline       mount.usr=PARTLABEL=equanticos_<version> ...
             └─ systemd in the initrd: mounts / and /usr, switches root
                 └─ systemd, PID 1 of the real system
```

### 1. Firmware

UEFI lee la GPT, encuentra la EFI System Partition (ESP) y ejecuta su cargador de reserva,
`EFI/BOOT/BOOTX64.EFI`, que es systemd-boot. En QEMU el firmware es OVMF; su almacén de variables
vive junto al disco (`out/images/disk/efivars.fd`), de modo que las entradas de arranque persisten
entre ejecuciones como en una máquina real.

### 2. systemd-boot

`loader/loader.conf` dice `timeout 0` y `editor no`: sin menú y sin edición de la línea de comandos.
systemd-boot lista las UKI de `EFI/Linux/`, las ordena por versión y arranca la más nueva que todavía
tenga intentos disponibles ([conteo de boots](Updates-es#conteo-de-boots)). Deja su nombre en la
variable EFI `LoaderInfo`, que es como `boot-check` sabe que la máquina arrancó de verdad a través de
él.

### 3. La UKI

Una **unified kernel image** es un único ejecutable EFI que contiene el kernel, el initrd, la línea de
comandos del kernel y `os-release`, construido por el `ukify` de systemd alrededor del EFI stub de
systemd. Como la línea de comandos está dentro, no se puede convencer a una UKI de montar otra cosa, y
la UKI de cada versión nombra su propio `/usr`:

```
root=PARTLABEL=equanticos-root rootfstype=ext4 rw
mount.usr=PARTLABEL=equanticos_0.1 mount.usrfstype=erofs mount.usrflags=ro
console=ttyS0 panic=-1
```

Así, cambiar de versión es arrancar otra UKI, y abandonar una versión mala es arrancar la anterior.

Los boots de prueba añaden a la línea de comandos mediante SMBIOS
(`io.systemd.stub.kernel-cmdline-extra`), que el stub agrega mientras Secure Boot está desactivado.
Las mismas cadenas SMBIOS llevan credenciales de systemd
(`io.systemd.credential.binary:<name>=<base64>`), con las que las pruebas de actualización le pasan al
guest la dirección del servidor de actualizaciones.

### 4. El initrd

El initrd es pequeño y tiene un solo trabajo: encontrar las particiones de la raíz y de `/usr`,
montarlas y pasar el control. Contiene glibc, las bibliotecas de util-linux, busybox y systemd, con
`/init` enlazado a systemd y `/etc/initrd-release` indicándole a systemd que es un initrd. udev crea
`/dev/disk/by-partlabel/*` (lee las etiquetas mediante libblkid), systemd monta `/sysroot` y
`/sysroot/usr` a partir de las etiquetas de la línea de comandos, y cambia de raíz.

El initrd necesita usuarios y grupos que nombran sus unidades (`systemd-journal`, ...). Nada corre en
él para crearlos, así que el build escribe su `/etc/passwd` y su `/etc/group` con el
`systemd-sysusers --root` de la toolbox, que solo lee `sysusers.d` y escribe archivos.

### 5. El sistema en ejecución

systemd, ahora PID 1 del sistema real, inicia `multi-user.target`:

- `/` es la partición raíz ext4: `/etc`, `/var`, `/home`.
- `/usr` es el slot erofs de solo lectura que nombró la UKI: todo el sistema operativo.
- `systemd-gpt-auto-generator` encuentra la ESP y la monta en `/boot`.
- systemd-networkd y systemd-resolved levantan la red ([Red y confianza](NetworkAndTrust-es)).
- dbus-broker ejecuta el bus del sistema, y logind arranca sobre él.
- `systemd-boot-check-no-failures.service` corre antes de `boot-complete.target`, que decide si este
  boot cuenta ([Actualizaciones](Updates-es#conteo-de-boots)).
- En un boot de prueba, `boot-check` informa del estado y apaga ([Pruebas](Testing-es#boot-check)).

## Primer boot

La partición raíz sale del build solo con lo que los overlays ponen en `/etc`. En el primer boot
systemd aplica los presets ([Imágenes](Images-es#presets)), escribe `/etc/machine-id` y crea usuarios
a partir de `sysusers.d`. `systemd-firstboot` está enmascarado: sus preguntas (locale, zona horaria,
contraseña de root) serán el onboarding de eQuanticOS.
