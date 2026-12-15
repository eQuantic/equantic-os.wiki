# Wiki de documentación de eQuanticOS

> 🌐 Esta página en: [English](Home) · [Português](Home-pt-BR) · **Español** · [Français](Home-fr) · [Deutsch](Home-de)

**eQuanticOS** es una distribución de Linux construida desde el código fuente, que aspira a una
calidad al nivel de macOS sobre un conjunto pequeño de hardware de referencia. Cada componente, del
kernel y la biblioteca de C al agente de actualización y la pila gráfica, se construye aquí a partir
de una fuente fijada y verificada, con una herramienta de build propia, [forge](Forge-es), escrita en
Rust.

El sistema está pensado para estar **sellado** y **actualizarse de forma atómica**:

- `/usr`, todo el sistema operativo, es una imagen erofs de solo lectura en su propia partición. Hay
  dos de esas particiones, A y B: una versión nueva se escribe en la que no está en uso, y cambiar de
  versión es arrancar otra imagen del kernel.
- Las actualizaciones llegan por HTTPS con un manifiesto firmado. Una versión que no arranca bien
  tres veces se abandona, y la máquina vuelve sola a la anterior.
- Cada cambio se demuestra con un **boot**: forge arranca la imagen en QEMU y solo da el visto bueno
  cuando la propia imagen informa, por su consola serie, de que llegó al estado esperado. Una pantalla
  se demuestra leyendo sus píxeles de vuelta.

Todo se construye en un portátil con nada más que Docker:

```bash
./eqos test disk
```

Eso construye todos los componentes que necesita la imagen `disk`, ensambla un disco GPT arrancable,
lo arranca mediante el firmware UEFI y después ejecuta sus escenarios de actualización: instalación,
rollback, una firma falsificada y una descarga manipulada.

## Por dónde empezar

La primera vez, léelas en este orden. Cada página parte de la anterior:

1. [Primeros pasos](GettingStarted-es): lo que necesitas, el primer build y el primer boot.
2. [Tutorial](Tutorial-es): añade un componente, ponlo en una imagen y demuéstralo con un boot.
3. [Recetas](Recipes-es): cómo se construye un componente.
4. [Imágenes](Images-es): cómo los componentes se convierten en un sistema arrancable.
5. [Pruebas](Testing-es): qué comprueba un boot de prueba y cómo escribir uno.
6. [Proceso de arranque](BootProcess-es): lo que ocurre desde el firmware hasta un sistema en
   ejecución.
7. [Disposición del disco](DiskLayout-es): las particiones, y por qué `/usr` tiene dos.
8. [Actualizaciones y rollback](Updates-es): cómo llega una versión nueva y cómo se va una mala.

La barra lateral mantiene ese orden y después las secciones que se abren cuando hacen falta: **El
sistema en ejecución** (red, confianza y gráficos), **Cómo funciona** (la arquitectura, forge y el
contenedor de build), **Referencia** (cada comando y cada paquete) y **Proyecto** (qué trajo cada hito,
qué viene después y cómo contribuir).

## Estado

Hoy eQuanticOS arranca, se actualiza y hace rollback en QEMU, y tiene su propio compositor Wayland, que
muestra las ventanas de sus clientes en marcos propios, con esquinas redondeadas y sombras, cuyas
barras de título las mueven, cierran, maximizan y restauran y cuyos bordes las redimensionan,
sigue al puntero y dibuja con OpenGL ES mediante el llvmpipe de Mesa; los
clientes dibujan con EGL o entregan dma-bufs, y el compositor dibuja texto en Inter y una barra
superior con la aplicación activa y el reloj. Corre en una sesión de logind, sobre el bus del sistema que ahora tiene cada imagen con systemd. Todavía no tiene un
escritorio que la gente usaría: el resto del shell viene después. El
[Changelog](Changelog-es) lista lo que trajo cada hito, y la [Hoja de ruta](Roadmap-es) lo que viene
después, incluido el primer hardware de referencia.

## Reglas que sigue el proyecto

Vienen del `CLAUDE.md` del repositorio, y todas las páginas de aquí las dan por supuestas:

- **La prueba es un boot.** Un cambio en una receta, una imagen o forge está terminado cuando `./eqos
  test <image>` pasa, no cuando compila.
- **Fallar en voz alta.** Tras un paso de build que puede descartar algo en silencio, una receta
  lo comprueba y hace fallar el build.
- **Cada fuente se fija con sha256**, tomado del checksum firmado o publicado por el propio proyecto.
  Cuando no hay ninguno, la página explica cómo se comprobó la fuente (mira [Paquetes](Packages-es)).
- **Solo la receta `filesystem`** escribe `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr/sbin` o
  `/usr/lib64`: con un `/usr` unificado son enlaces simbólicos.
- **El material de claves nunca se commitea ni se imprime.**

## Para colaboradores

La wiki sigue la rama main de
[eQuantic/equantic-os](https://github.com/eQuantic/equantic-os). Un cambio que notaría quien construye
o ejecuta el sistema actualiza la página que lo describe en el mismo pull request, en una rama de
esta wiki con exactamente el nombre de la del pull request, que se fusiona en master cuando el pull
request se fusiona; un hito añade su entrada al [Changelog](Changelog-es).
[Contribuir](Contributing-es) cuenta el camino completo de un cambio, desde el issue en el tablero
hasta el merge.

Las páginas se escriben primero en inglés. Cada traducción vive en `locale/<language>/` como
`<Page>-<language>.md`, con los mismos encabezados en el mismo orden, y cada página empieza con la
línea de idiomas de arriba.
