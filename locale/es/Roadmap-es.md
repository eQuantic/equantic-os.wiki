# Hoja de ruta del proyecto

> 🌐 Esta página en: [English](Roadmap) · [Português](Roadmap-pt-BR) · **Español** · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

Lo que está **por delante**. Lo que el sistema ya hace está documentado en las demás páginas, y lo que
trajo cada hito está en el [Changelog](Changelog-es).

## Ahora: el compositor (hito 5b)

El compositor Wayland propio de eQuanticOS, en Rust sobre [Smithay](https://github.com/Smithay/smithay).
El primer paso es un compositor que corre sobre las interfaces desnudas del kernel y se demuestra de
principio a fin en un boot de prueba:

- la pantalla mediante KMS, dibujada por software con pixman sobre dumb buffers;
- entrada mediante libinput, keymaps mediante xkbcommon y xkeyboard-config, dispositivos mediante
  libseat;
- un cliente Wayland real dibujando una ventana;
- una prueba que lee la ventana de vuelta desde la pantalla, mueve el puntero y hace clic mediante
  QEMU, y comprueba que el cursor se movió y que el clic llegó al cliente.

Las bibliotecas que hay debajo ya están construidas: pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config y seatd. forge está ganando recetas de Rust, compiladas de forma cruzada contra la
biblioteca estándar del destino.

## Después: el escritorio

- **Renderizado por GPU**: Mesa, con radeonsi para hardware AMD y llvmpipe como alternativa por
  software.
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
