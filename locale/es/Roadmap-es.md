# Hoja de ruta del proyecto

> 🌐 Esta página en: [English](Roadmap) · [Português](Roadmap-pt-BR) · **Español** · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

Lo que está **por delante**. Lo que el sistema ya hace está documentado en las demás páginas, y lo que
trajo cada hito está en el [Changelog](Changelog-es).

## Ahora: renderizado por GPU (hito 6)

Hoy el compositor dibuja por software ([Gráficos](Graphics-es)). Lo siguiente, Mesa:

- **GBM y EGL**, para que el compositor pase al `DrmCompositor` de Smithay con un renderer GLES, y los
  clientes puedan dibujar con la GPU (linux-dmabuf).
- **llvmpipe** como alternativa por software, para que el mismo camino corra en QEMU y en una máquina
  sin una GPU compatible; **radeonsi** para el hardware AMD.
- **Una prueba** que siga leyendo la pantalla de vuelta, ahora con un cliente que dibuja mediante EGL.

## Después: el escritorio

- **Fuentes y texto**: FreeType, HarfBuzz, fontconfig.
- **D-Bus y logind**: sesiones, seats y los servicios que esperan los escritorios.
- **El shell**: el sistema de diseño eQuantic Glass aplicado al compositor, los paneles, el launcher y
  las notificaciones.
- **Onboarding**: la experiencia del primer boot en lugar de `systemd-firstboot`.
- **Un login**: `agetty` y un login real, en lugar del shell de desarrollo en la consola.

## Hardware

- **Hardware de referencia**: primero portátiles y PC comunes, AMD primero, para validar la idea; luego
  una lista pequeña y fija sobre la que se promete la calidad.
- **GPU real, Wi-Fi, audio y gestión de energía**: amdgpu con su firmware, luego el resto, cada uno con
  una prueba en el hardware que soporta.
- **Instalación en disco**: de una imagen live a un disco interno, y ampliación de la partición raíz en
  el primer boot con systemd-repart.

## Releases

- **Una clave de release guardada fuera de las máquinas de desarrollo**, que firma en el pipeline de
  release; las imágenes distribuyen su mitad pública en lugar de la clave de desarrollo.
- **`updates.equantic.tech`**: el servidor de actualizaciones real.
- **Cuándo se ejecutan las actualizaciones**: cómo se informa a una persona, y se le pregunta, antes de
  que la máquina instale una versión y reinicie.
- **Secure Boot**: UKI y systemd-boot firmados.

## La toolchain

- **GCC construido desde el código fuente**, que reemplaza el compilador de la toolbox y `gcc-runtime`
  (el fin del [stage 0](Toolbox-es#stage-0)).
- **Un initrd más pequeño**: solo lo que hace falta para encontrar y montar la raíz y `/usr`.
- **Los programas de util-linux**, que reemplazan los de busybox.
