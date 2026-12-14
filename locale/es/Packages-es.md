# Paquetes

> 🌐 Esta página en: [English](Packages) · [Português](Packages-pt-BR) · **Español** · [Français](Packages-fr) · [Deutsch](Packages-de)

Cada receta del repositorio, para qué sirve y cómo se verificó su fuente. El comentario sobre el
`[source]` de cada receta es la autoridad; esta página los reúne.

## Sistema base

| Receta | Versión | Para | Fuente verificada por |
|---|---|---|---|
| `filesystem` | 0.1 | el layout de la raíz y los enlaces simbólicos del `/usr` unificado | construida a partir de la carpeta de la receta |
| `linux-headers` | 7.3.8 | headers del kernel para glibc y todo lo que está encima | el `sha256sums.asc` firmado de kernel.org |
| `linux` | 7.3.8 | el kernel: defconfig de x86_64, `kvm_guest.config` y `equanticos.config` | el `sha256sums.asc` firmado de kernel.org |
| `glibc` | 2.44 | la biblioteca de C y el cargador dinámico | el mismo sha256 en dos mirrors de GNU |
| `gcc-runtime` | toolbox | `libgcc_s` y `libstdc++`, copiadas del compilador de la toolbox ([stage 0](Toolbox-es#stage-0)) | no se descarga |
| `busybox` | 1.38.0 | el shell y pequeñas herramientas, hasta que se reemplace cada una | el sha256 publicado por busybox.net |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (solo bibliotecas, por ahora) | el `sha256sums.asc` firmado de kernel.org |
| `systemd` | 262.2 | init, udev, networkd, resolved, logind, sysupdate, systemd-boot, ukify; sesiones PAM, cargando libpam para una unidad que nombra `PAMName=` | el archivo de tag de GitHub; sin checksum publicado, el mismo en dos descargas |
| `expat` | 2.11.0 | un parser de XML, para la configuración del lanzador del bus | firma de Sebastian Pipping, el maintainer de expat; el sha256 coincide con el digest de GitHub del asset de la release |
| `dbus-broker` | 37 | el bus del sistema D-Bus y el de cada usuario, con la configuración del bus, las unidades `dbus.socket` y el usuario `dbus` | firma de David Rheinsberg, el maintainer de dbus-broker; el sha256 coincide con el digest de GitHub y con el `.sha256sum` propio de la release |
| `libxcrypt` | 4.5.2 | libcrypt, el hash de contraseñas, que glibc ya no incluye y que necesita el build de Linux-PAM | firma de Björn Esser, el maintainer de libxcrypt, con su clave tomada de la release y de su cuenta de GitHub; el sha256 coincide con el digest de GitHub y con el `.sha256sum` propio de la release |
| `linux-pam` | 1.7.4 | Linux-PAM, que abre la sesión de logind del compositor; sin `pam_unix` hasta que lleguen las contraseñas | firma de Dmitry V. Levin, un maintainer de Linux-PAM; el sha256 coincide con el digest de GitHub del asset de la release |

## Compresión, TLS y confianza

| Receta | Versión | Para | Fuente verificada por |
|---|---|---|---|
| `zlib` | 1.4 | compresión | el sha256 publicado por zlib.net |
| `xz` | 5.8.5 | compresión | el mismo sha256 en la release de GitHub y en SourceForge |
| `openssl` | 3.5.10 | TLS, la línea 3.5 de soporte a largo plazo | el sha256 publicado por OpenSSL |
| `curl` | 8.24.0 | descargas HTTPS para systemd-sysupdate | el mismo sha256 en curl.se y en la release de GitHub |
| `ca-certificates` | 2026-12-03 | el conjunto de CA de Mozilla, tal como lo extrae curl | el sha256 publicado por curl.se |

## Firmas de actualización (GnuPG)

| Receta | Versión | Para | Fuente verificada por |
|---|---|---|---|
| `libgpg-error` | 1.62 | la biblioteca de errores de GnuPG | el SHA1 publicado por gnupg.org |
| `libgcrypt` | 1.12.5 | la criptografía de GnuPG | el SHA1 publicado por gnupg.org |
| `libassuan` | 3.0.2 | el IPC de GnuPG | el SHA1 publicado por gnupg.org |
| `libksba` | 1.9.2 | X.509 y CMS para GnuPG | el SHA1 publicado por gnupg.org |
| `npth` | 1.8 | los hilos de GnuPG | el SHA1 publicado por gnupg.org |
| `gnupg` | 2.5.24 | `gpg`, que comprueba los manifiestos de actualización | el SHA1 publicado por gnupg.org |

## Gráficos y entrada

| Receta | Versión | Para | Fuente verificada por |
|---|---|---|---|
| `libdrm` | 2.4.134 | kernel modesetting, para Mesa (solo la biblioteca principal) | firma de Simon Ser, el maintainer |
| `libffi` | 3.8.3 | llamadas cuya firma solo se conoce en tiempo de ejecución, para libwayland | no publica checksum; todos los archivos que comparte con la copia de Debian del árbol del tag son iguales, salvo los generados |
| `wayland` | 1.26.0 | libwayland-client, -server, -egl, -cursor: sobre lo que se construyen los clientes en C y el EGL de Mesa | sha256 publicado y firma de Simon Ser |
| `wayland-protocols` | 1.50 | los protocolos más allá del núcleo (xdg-shell, linux-dmabuf...), como XML | sha256 publicado y firma de Daniel Stone |
| `llvm-native` | 23.1.7 | las herramientas de LLVM para la máquina de build, nunca en una imagen: `llvm-tblgen` y `llvm-min-tblgen` para el build cruzado del propio LLVM, y un `llvm-config` que describe el LLVM x86_64, que es como lo encuentra el build de Mesa | firma de Douglas Yung, release manager de LLVM, contra las claves de releases.llvm.org; el sha256 coincide con el digest de GitHub del asset de la release |
| `llvm` | 23.1.7 | LLVM para x86_64, como una sola biblioteca compartida (`libLLVM`) con solo el target X86, para llvmpipe | el mismo tarball que `llvm-native` |
| `mesa` | 26.3.2 | GBM, EGL y OpenGL ES, con llvmpipe (y `kms_swrast` en pantallas que ningún driver de GPU reclama), y la plataforma Wayland de EGL para los clientes | firma de Dylan Baker, el release manager de Mesa |
| `libevdev` | 1.14.0 | dispositivos evdev para libinput | firma de Peter Hutterer |
| `mtdev` | 1.1.7 | dispositivos multitáctiles del protocolo A para libinput | no publica checksum; el mismo sha256 en bitmath.org y en la copia de Debian |
| `libinput` | 1.32.0 | teclados, ratones, touchpads, tabletas | tag git firmado por Peter Hutterer; el archivo contiene el árbol del tag |
| `libxkbcommon` | 1.13.1 | keymaps | tag sin firmar; el árbol del archivo coincidió con el tarball `orig` de Debian |
| `xkeyboard-config` | 2.48 | las distribuciones de teclado que lee libxkbcommon | firma de Sergey Udaltsov |
| `seatd` | 0.9.3 | libseat, solo mediante logind | tag sin firmar; el mismo commit en sr.ht y en el mirror de GitHub, y el archivo contiene su árbol |
| `eqos-desktop` | 0.1.0 | `eqos-compositor`, su unidad y su servicio PAM, y `probe-client` ([Gráficos](Graphics-es)) | construida a partir de `desktop/` en este repositorio; crates fijados por `Cargo.lock` |
| `font-inter` | 4.1 | Inter, la tipografía de la interfaz: sus TrueType estáticas Regular, Medium, SemiBold y Bold | no publica checksum; el sha256 que registran tanto el cask `font-inter` de Homebrew como el paquete `inter-font` de Arch Linux para la misma URL |
| `eqos-probes` | 1 | `probe-gl` y `probe-dmabuf`, los clientes en C de la prueba del escritorio ([Gráficos](Graphics-es#la-prueba)) | construida a partir de la carpeta de la receta |

## Configuración del kernel

`recipes/linux/equanticos.config` se fusiona sobre `x86_64_defconfig` y `kvm_guest.config`. La receta
falla si Kconfig descarta cualquiera de sus opciones:

| Grupo | Opciones |
|---|---|
| boot con initramfs en una consola serie | `BLK_DEV_INITRD`, `RD_GZIP`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `TMPFS`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` |
| máquinas virtuales | `VIRTIO_PCI`, `VIRTIO_BLK`, `VIRTIO_NET`, `VIRTIO_CONSOLE` |
| UEFI | `EFI`, `EFI_STUB` |
| lo que necesita systemd | `CGROUPS`, `MEMCG`, `FHANDLE`, `AUTOFS_FS`, `INOTIFY_USER`, `SIGNALFD`, `TIMERFD`, `EPOLL`, `UNIX`, `PROC_FS`, `SYSFS`, `TMPFS_POSIX_ACL`, `TMPFS_XATTR`, `SECCOMP`, `SECCOMP_FILTER` |
| boot desde disco | `EFI_PARTITION`, `EFIVAR_FS`, `VFAT_FS`, `NLS_CODEPAGE_437`, `NLS_ISO8859_1`, `EXT4_FS`, `EROFS_FS`, `BLK_DEV_NVME`, `SATA_AHCI` |
| credenciales de systemd por SMBIOS | `DMI_SYSFS` |
| gráficos | `DRM`, `DRM_VIRTIO_GPU` |
| entrada | `INPUT_EVDEV`, `VIRTIO_INPUT` |

## Cómo se elige un checksum

Por orden de preferencia:

1. Un checksum que el proyecto publica y firma (el `sha256sums.asc` de kernel.org, para el kernel y
   util-linux).
2. Un checksum que el proyecto publica en su sitio (busybox, zlib, OpenSSL, la lista de SHA1 de
   gnupg.org): el tarball debe coincidir con él, y se fija su sha256.
3. Una firma separada de un maintainer, comprobada con su clave.
4. Un tag de git firmado, comparando el árbol del archivo con el árbol del tag.
5. Sin ninguno de esos, dos copias independientes que coinciden (dos mirrors, o el archivo del
   proyecto y la copia de Debian), y el comentario lo dice.
