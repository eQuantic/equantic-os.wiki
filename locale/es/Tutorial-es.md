# Tutorial: de una receta a un boot

> 🌐 Esta página en: [English](Tutorial) · [Português](Tutorial-pt-BR) · **Español** · [Français](Tutorial-fr) · [Deutsch](Tutorial-de)

Este tutorial añade un programa a eQuanticOS y demuestra que funciona, de la misma manera en que se
añade cada componente aquí: una receta lo construye, una imagen lo incluye y un boot de prueba lo
muestra funcionando. Lleva unos diez minutos una vez que `./eqos test base` ha pasado
([Primeros pasos](GettingStarted-es)).

El programa es pequeño a propósito, un archivo C que dice hola y nombra la máquina en la que corre,
de modo que lo que se lee sean los pasos y no el programa.

## 1. La receta

Crea `recipes/hello/hello.c`:

```c
#include <stdio.h>
#include <sys/utsname.h>

int main(void)
{
    struct utsname u;
    uname(&u);
    printf("EQUANTICOS_HELLO from %s on %s\n", u.sysname, u.machine);
    return 0;
}
```

Y `recipes/hello/recipe.toml`:

```toml
name = "hello"
version = "1"
depends = ["glibc"]
build = '''
. "$TOOLCHAIN_ENV"
$CC -O2 -Wall -Werror -o hello "$FILES/hello.c"
install -Dm755 hello "$DESTDIR/usr/bin/hello"
# Fail loudly: a binary for the build machine would build fine and never run.
file "$DESTDIR/usr/bin/hello" | grep -q 'x86-64'
'''
```

Qué hace cada parte:

- `depends = ["glibc"]` pone nuestra glibc en el sysroot del build, de modo que el programa compila
  contra la biblioteca de C que tendrá la imagen, no la de la toolbox.
- `. "$TOOLCHAIN_ENV"` fija `CC` al compilador cruzado x86_64 con ese sysroot.
- `$FILES` es la carpeta de la receta, donde está `hello.c`. Un programa guardado en el repositorio no
  necesita `[source]`; uno descargado de upstream fijaría ahí el sha256 de su tarball
  ([Recetas](Recipes-es#la-fuente)).
- Instala en `/usr/bin`, nunca en `/bin`: `/bin` es un enlace simbólico
  ([/usr unificado](Recipes-es#usr-unificado)).
- La última línea es la **comprobación ruidosa**. La toolbox corre en la arquitectura de tu máquina;
  si el build hubiera usado el `gcc` propio de la toolbox, tendría éxito y daría un binario arm64 que
  no puede correr en la imagen. La comprobación hace fallar el build en su lugar.

## 2. Constrúyela

```bash
./eqos build hello
```

```
  cached  glibc 2.44
  build   hello 1
          -> /eqos/out/pkgs/hello-....tar.zst
```

El paquete es un tarball de lo que instaló el build:

```bash
tar -tf out/pkgs/hello-*.tar.zst
```

```
./usr/bin/hello
```

Vuelve a ejecutar el build y dice `cached`: nada de lo que depende ha cambiado. Cambia un carácter en
`hello.c` y se construye otra vez, porque la [clave](Recipes-es#la-clave-de-build) cubre cada archivo
de la carpeta de la receta.

## 3. Una imagen que la ejecute

Una imagen para ella parte de `base` y añade el paquete y una unidad que lo ejecuta en el boot. Crea
`images/hello/overlay/etc/systemd/system/hello.service`:

```ini
[Unit]
Description=Say hello on the console

[Service]
Type=oneshot
ExecStart=/usr/bin/hello
StandardOutput=tty
TTYPath=/dev/console

[Install]
WantedBy=multi-user.target
```

Aquí los presets no habilitan las unidades (cada imagen [deshabilita todo](Images-es#presets) lo que
un preset no nombra), así que el overlay la habilita con el enlace que haría `systemctl enable`:

```bash
mkdir -p images/hello/overlay/etc/systemd/system/multi-user.target.wants
```

```bash
ln -s ../hello.service images/hello/overlay/etc/systemd/system/multi-user.target.wants/hello.service
```

Después `images/hello/image.toml`:

```toml
name = "hello"
kernel = "linux"
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd", "hello"]
overlays = ["base/overlay", "hello/overlay"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_HELLO from Linux on x86_64"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

El marcador de éxito es la línea del propio programa, con la máquina que nombra. Solo puede llegar a
la consola si el kernel arrancó, systemd inició la unidad y el binario corrió en x86_64.

## 4. Demuéstralo

```bash
./eqos test hello
```

```
  test    equanticos.test=1
          | EQUANTICOS_HELLO from Linux on x86_64
  step 1/1  EQUANTICOS_HELLO from Linux on x86_64
          | EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running
  PASS
```

Tras la línea hello, `boot-check` informa de que el boot fue limpio y apaga la máquina, y solo
entonces forge dice `PASS`. Si la unidad hubiera fallado, el boot habría terminado con
`EQUANTICOS_BOOT_FAIL` y el error de la propia unidad, y la prueba con él.

Para investigar a mano, `./eqos run hello` te da la consola con un shell de root: escribe `hello`.

## Lo que hiciste

Los mismos cuatro pasos añaden cualquier cosa a eQuanticOS: una receta que construye desde una fuente
fijada y comprueba su propio resultado, un paquete que forge reutiliza hasta que algo cambia, una
imagen que combina paquetes y overlays, y un boot que dice, con las palabras de la propia imagen, que
funciona. Siguiente:

- [Recetas](Recipes-es) para todo lo que puede decir una receta, y [Paquetes](Packages-es) para
  recetas reales que copiar.
- [Pruebas](Testing-es) para las comprobaciones que `boot-check` ya hace y cómo añadir una.
