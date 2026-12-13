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

Ensambla la imagen y la arranca con la consola serie en tu terminal. Fuera de un boot de prueba, las
imágenes con systemd dan allí un shell de root. `Ctrl-A X` cierra QEMU. Una imagen de disco arranca de
verdad: lo que cambia en el disco y en las variables del firmware se queda.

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
| `FORGE_UPDATE_GOLDENS` | sin definir | `1` escribe la imagen de referencia de cada paso de pantalla a partir de la pantalla en lugar de compararla ([Pruebas](Testing-es#comprobar-la-pantalla)) |

En un git worktree, `./eqos` construye en el `out/` del checkout principal: las descargas, las claves y
los paquetes, que se guardan por sus claves de build, de modo que un worktree reutiliza todo lo ya
construido. Dos worktrees que prueban la misma imagen a la vez comparten su `out/images/<image>`.
