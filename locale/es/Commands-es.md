# Comandos

> 🌐 Esta página en: [English](Commands) · [Português](Commands-pt-BR) · **Español** · [Français](Commands-fr) · [Deutsch](Commands-de)

Todos los comandos pasan por `./eqos`, desde la raíz del repositorio. Ejecuta forge dentro de la
[toolbox](Toolbox-es) con los mismos argumentos.

## list

```bash
./eqos list
```

Cada receta con su versión, y `built` cuando existe el paquete de su clave actual.

## build

```bash
./eqos build <recipe>...
```

Construye las recetas y todo aquello de lo que dependen, en orden de dependencias. Una receta cuyo
paquete existe para su clave actual dice `cached` y se omite. Un fallo imprime las últimas 60 líneas
del log; el log completo es `out/logs/<recipe>.log`.

## image

```bash
./eqos image <image>
```

Construye todos los paquetes que necesita la imagen y la ensambla en `out/images/<image>/`: `vmlinuz`
e `initramfs.cpio.gz`, o `disk.raw` para una imagen de disco.

## run

```bash
./eqos run <image>
```

```bash
./eqos run <image> --display
```

Ensambla la imagen y la arranca con la consola serie en tu terminal. Fuera de un boot de prueba, las
imágenes con systemd dan allí un shell de root. `Ctrl-A X` cierra QEMU. Una imagen de disco arranca de
verdad: lo que cambia en el disco y en las variables del firmware se queda.

Con `--display`, la imagen recibe además una pantalla, un teclado y una tableta (virtio-gpu, un
teclado virtio y una tableta virtio), y QEMU sirve la pantalla por VNC. Antes del boot, forge imprime
la dirección y una contraseña creada para este boot:

```text
  screen  vnc://localhost:5901  password k7mq2xae
          macOS: open 'vnc://:k7mq2xae@localhost:5901'
          later, from another terminal: ./eqos screen
```

En un Mac, la línea `open` abre la pantalla en Compartir pantalla; sirve cualquier visor VNC. `./eqos`
publica el puerto únicamente en el `127.0.0.1` del host, y solo para `run --display`
([Toolbox](Toolbox-es#cómo-la-ejecuta-eqos)). La consola se queda en el terminal, y `Ctrl-A X` sigue
cerrando QEMU.

## screen

```bash
./eqos screen
```

```bash
./eqos screen --url
```

Abre la pantalla del boot que `run --display` está sirviendo, desde otra terminal, cuando el log del
boot ya ha desplazado fuera de la vista la dirección que imprimió forge. Se ejecuta solo en el host:
encuentra el contenedor de la toolbox que publica `EQOS_VNC_PORT`, lee allí la contraseña del boot y
abre `vnc://:<password>@localhost:<port>` en Compartir pantalla. Con `--url`, o en un host sin el
`open` de macOS, imprime la dirección en su lugar. Si no hay un boot así en marcha, lo dice y sale con
estado 1.

## test

```bash
./eqos test <image>
```

```bash
./eqos test <image> --only <boot|scenario>
```

Ensambla la imagen, la arranca sin pantalla y solo pasa cuando imprime su marcador de éxito y se
apaga; después ejecuta cada uno de sus escenarios. `--only boot` ejecuta la prueba de un solo boot,
`--only <name>` un escenario. Los logs y las capturas de pantalla van a `out/images/<image>/`
([Pruebas](Testing-es)).

## Variables de entorno

| Variable | Valor por defecto | Significado |
|---|---|---|
| `EQOS_WORK_SIZE` | `12g` | el tamaño del tmpfs de build |
| `EQOS_VNC_PORT` | `5901` | el puerto del host para la pantalla de `run --display`, en `127.0.0.1` |
| `FORGE_UPDATE_GOLDENS` | sin definir | `1` escribe la imagen de referencia de cada paso de pantalla a partir de la pantalla en lugar de compararla ([Pruebas](Testing-es#comprobar-la-pantalla)) |

En un git worktree, `./eqos` construye en el `out/` del checkout principal: las descargas, las claves y
los paquetes, que se guardan por sus claves de build, de modo que un worktree reutiliza todo lo ya
construido. Dos worktrees que prueban la misma imagen a la vez comparten su `out/images/<image>`.
