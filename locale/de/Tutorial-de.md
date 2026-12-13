# Tutorial: von einem Rezept zu einem Boot

> 🌐 Diese Seite auf: [English](Tutorial) · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · [Français](Tutorial-fr) · **Deutsch**

Dieses Tutorial fügt eQuanticOS ein Programm hinzu und beweist, dass es läuft, so wie hier jede
Komponente hinzugefügt wird: Ein Rezept baut sie, ein Image nimmt sie auf, und ein Test-Boot zeigt,
dass sie funktioniert. Es dauert etwa zehn Minuten, sobald `./eqos test base` bestanden hat
([Erste Schritte](GettingStarted-de)).

Das Programm ist absichtlich klein, eine C-Datei, die Hallo sagt und den Rechner nennt, auf dem sie
läuft, damit die Schritte das sind, was Sie lesen, nicht das Programm.

## 1. Das Rezept

Legen Sie `recipes/hello/hello.c` an:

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

Und `recipes/hello/recipe.toml`:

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

Was jeder Teil bewirkt:

- `depends = ["glibc"]` legt unsere glibc in den Sysroot des Builds, sodass das Programm gegen die
  C-Bibliothek kompiliert wird, die das Image haben wird, nicht gegen die der Toolbox.
- `. "$TOOLCHAIN_ENV"` setzt `CC` auf den x86_64-Cross-Compiler mit diesem Sysroot.
- `$FILES` ist der Ordner des Rezepts, in dem `hello.c` liegt. Ein im Repository gehaltenes Programm
  braucht kein `[source]`; eines, das von Upstream heruntergeladen wird, würde dort den sha256 seines
  Tarballs festlegen ([Rezepte](Recipes-de#die-quelle)).
- Es installiert nach `/usr/bin`, nie nach `/bin`: `/bin` ist ein Symlink
  ([zusammengeführtes /usr](Recipes-de#merged-usr)).
- Die letzte Zeile ist die **laute Prüfung**. Die Toolbox läuft auf der Architektur Ihres Rechners;
  hätte der Build das eigene `gcc` der Toolbox verwendet, wäre er gelungen und hätte ein arm64-Binary
  ergeben, das im Image nicht laufen kann. Die Prüfung lässt stattdessen den Build scheitern.

## 2. Bauen

```bash
./eqos build hello
```

```
  cached  glibc 2.44
  build   hello 1
          -> /eqos/out/pkgs/hello-....tar.zst
```

Das Paket ist ein Tarball dessen, was der Build installiert hat:

```bash
tar -tf out/pkgs/hello-*.tar.zst
```

```
./usr/bin/hello
```

Führen Sie den Build erneut aus, und er meldet `cached`: Nichts, wovon er abhängt, hat sich geändert.
Ändern Sie ein Zeichen in `hello.c`, und er baut erneut, weil der [Key](Recipes-de#der-build-key)
jede Datei im Ordner des Rezepts abdeckt.

## 3. Ein Image, das es ausführt

Ein Image dafür beginnt bei `base` und fügt das Paket sowie eine Unit hinzu, die es beim Boot
ausführt. Legen Sie `images/hello/overlay/etc/systemd/system/hello.service` an:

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

Units werden hier nicht durch Presets aktiviert (jedes Image [deaktiviert alles](Images-de#presets),
was ein Preset nicht nennt), also aktiviert das Overlay sie mit dem Link, den `systemctl enable`
anlegen würde:

```bash
mkdir -p images/hello/overlay/etc/systemd/system/multi-user.target.wants
```

```bash
ln -s ../hello.service images/hello/overlay/etc/systemd/system/multi-user.target.wants/hello.service
```

Dann `images/hello/image.toml`:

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

Der Pass-Marker ist die eigene Zeile des Programms mit dem Rechner, den sie nennt. Sie kann die
Konsole nur erreichen, wenn der Kernel gebootet hat, systemd die Unit gestartet hat und das Binary
auf x86_64 gelaufen ist.

## 4. Beweisen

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

Nach der Hello-Zeile meldet `boot-check` den Boot als sauber und schaltet den Rechner aus, und erst
dann sagt forge `PASS`. Wäre die Unit gescheitert, hätte der Boot mit `EQUANTICOS_BOOT_FAIL` und dem
eigenen Fehler der Unit geendet, und der Test mit ihm.

Um von Hand damit zu experimentieren, gibt Ihnen `./eqos run hello` die Konsole mit einer Root-Shell:
Tippen Sie `hello`.

## Was Sie getan haben

Dieselben vier Schritte fügen eQuanticOS alles hinzu: ein Rezept, das aus einer festgelegten Quelle
baut und sein eigenes Ergebnis prüft, ein Paket, das forge wiederverwendet, bis sich etwas ändert, ein
Image, das Pakete und Overlays kombiniert, und ein Boot, der in den eigenen Worten des Images sagt,
dass es funktioniert. Weiter:

- [Rezepte](Recipes-de) für alles, was ein Rezept sagen kann, und [Pakete](Packages-de) für echte zum
  Abschauen.
- [Tests](Testing-de) für die Prüfungen, die `boot-check` bereits vornimmt, und wie man eine
  hinzufügt.
