# Visión general de la arquitectura

> 🌐 Esta página en: [English](Architecture) · [Português](Architecture-pt-BR) · **Español** · [Français](Architecture-fr) · [Deutsch](Architecture-de)

## La idea

eQuanticOS aspira a la calidad que la gente espera de macOS sobre hardware que ya tiene. De esa
aspiración se derivan dos decisiones, y la mayor parte de esta wiki trata de ellas:

- **Una base propia, construida desde el código fuente.** Cada componente se construye aquí a partir
  de una fuente fijada y verificada, con las opciones elegidas para este sistema, y sin heredar nada de
  las decisiones de otra distribución. Cuando algo se comporta mal, la causa está en este repositorio.
- **Un sistema sellado, actualizado entero.** El sistema operativo es una única imagen de solo lectura
  que se reemplaza, nunca se parchea en su sitio. Una máquina ejecuta una versión que se construyó y
  probó como un todo, y siempre puede volver a la anterior.

El trabajo empieza en portátiles y PC comunes (AMD primero), para validar la idea, y se va acotando a
un conjunto pequeño de hardware de referencia, que es como el nivel de calidad se vuelve alcanzable.

## Las piezas

```
recipes/   ──forge build──▶  out/pkgs/*.tar.zst  ──forge image──▶  out/images/<image>/
  one folder                    one package per                    initramfs, or a GPT
  per component                 recipe and key                     disk with A/B /usr
                                                                         │
                                                                   forge test
                                                                         ▼
                                                          QEMU boot: serial markers,
                                                          screenshots, update scenarios
```

| Parte | Dónde | Página |
|---|---|---|
| **Recetas**: cómo se construye cada componente | `recipes/<name>/` | [Recetas](Recipes-es) |
| **Imágenes**: qué paquetes forman un sistema, y sus archivos encima | `images/<name>/` | [Imágenes](Images-es) |
| **forge**: construye recetas, ensambla imágenes, las arranca y las prueba | `forge/` (Rust) | [Forge](Forge-es) |
| **La toolbox**: el contenedor en el que corre cada build | `toolbox/Containerfile` | [Toolbox](Toolbox-es) |
| **`eqos`**: ejecuta forge en la toolbox desde el host | `eqos` | [Comandos](Commands-es) |

## El sistema que construye

| Capa | Componente | Página |
|---|---|---|
| Del firmware al kernel | UEFI, systemd-boot, una UKI por versión | [Proceso de arranque](BootProcess-es) |
| Almacenamiento | GPT: ESP, dos slots erofs de `/usr`, raíz ext4 | [Disposición del disco](DiskLayout-es) |
| Kernel | Linux 7.3, nuestra configuración sobre el defconfig de x86_64 | [Paquetes](Packages-es) |
| Biblioteca de C | glibc 2.44 | [Paquetes](Packages-es) |
| Init y servicios | systemd 262 | [Proceso de arranque](BootProcess-es) |
| Actualizaciones | systemd-sysupdate, manifiestos firmados, conteo de boots | [Actualizaciones y rollback](Updates-es) |
| Red | systemd-networkd, systemd-resolved, curl y OpenSSL | [Red y confianza](NetworkAndTrust-es) |
| Pantalla y entrada | KMS, Mesa (GBM, EGL, OpenGL ES), libinput, xkbcommon, libseat mediante logind; `eqos-compositor`, el nuestro, en Rust, en una sesión de logind | [Gráficos](Graphics-es) |

## Principios

**La prueba es un boot.** Compilar demuestra poco sobre un sistema operativo. Cada imagen tiene una
prueba que la arranca y pasa solo con lo que la imagen informa de sí misma: que systemd llegó a
`running` sin ninguna unidad fallida, que `/usr` es el slot erofs que debe ser, que la pantalla muestra
lo que se dibujó. Un cambio está terminado cuando pasa la prueba de su imagen.

**Fallar en voz alta.** Los defectos que más cuestan son los que compilan sin problema: una opción que
Kconfig descartó, una funcionalidad que configure desactivó porque no encontró una biblioteca, un
binario enlazado contra las bibliotecas de la máquina de build. Las recetas los comprueban al final del
build, y las pruebas comprueban hechos, no códigos de salida.

**Fuentes verificadas.** Cada fuente se fija con sha256, y la receta dice de dónde salió ese checksum:
un checksum firmado o publicado, un tag firmado, o dos mirrors que coinciden.

**Compilado de forma cruzada, nunca emulado.** Los builds corren de forma nativa en la arquitectura del
host y compilan de forma cruzada a x86_64. Un build nunca ejecuta un binario del destino, lo que lo
mantiene rápido en un portátil arm64 y honesto sobre qué se construye para dónde.

**Propio donde importa.** Donde una capa define cómo se siente el sistema (el compositor, el shell, el
onboarding), es nuestra. Donde una capa es infraestructura bien resuelta en otra parte (el kernel,
systemd, libinput), la construimos desde el código fuente y la configuramos, y no la bifurcamos.

## Stage 0

Dos cosas todavía vienen de la toolbox en lugar de venir de recetas:

- **El compilador.** El GCC cruzado es el de Debian, y `gcc-runtime` copia su `libgcc_s` y
  `libstdc++` en la imagen en lugar de construirlas.
- **Las herramientas de imagen.** systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat y
  systemd-sysusers escriben sistemas de archivos en la máquina de build. Ninguna viaja en la imagen.

Ambas están en la [Hoja de ruta](Roadmap-es): la toolchain se construirá desde el código fuente como
todo lo demás.
