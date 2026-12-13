# Tutoriel : d'une recette à un démarrage

> 🌐 Cette page en : [English](Tutorial) · [Português](Tutorial-pt-BR) · [Español](Tutorial-es) · **Français** · [Deutsch](Tutorial-de)

Ce tutoriel ajoute un programme à eQuanticOS et prouve qu'il tourne, de la manière dont chaque
composant est ajouté ici : une recette le construit, une image l'inclut, et un démarrage de test le
montre en fonctionnement. Il prend une dizaine de minutes une fois que `./eqos test base` a réussi
([Premiers pas](GettingStarted-fr)).

Le programme est petit exprès, un fichier C qui dit bonjour et nomme la machine sur laquelle il
tourne, pour que ce soient les étapes que vous lisiez, pas le programme.

## 1. La recette

Créez `recipes/hello/hello.c` :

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

Et `recipes/hello/recipe.toml` :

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

Ce que fait chaque partie :

- `depends = ["glibc"]` met notre glibc dans le sysroot du build, pour que le programme se compile
  contre la bibliothèque C qu'aura l'image, pas celle de la toolbox.
- `. "$TOOLCHAIN_ENV"` définit `CC` sur le compilateur croisé x86_64 avec ce sysroot.
- `$FILES` est le dossier de la recette, là où se trouve `hello.c`. Un programme conservé dans le dépôt
  n'a pas besoin de `[source]` ; un programme téléchargé depuis l'amont y épinglerait le sha256 de son
  tarball ([Recettes](Recipes-fr#la-source)).
- Il s'installe dans `/usr/bin`, jamais dans `/bin` : `/bin` est un lien symbolique
  ([/usr fusionné](Recipes-fr#usr-fusionné)).
- La dernière ligne est le **contrôle bruyant**. La toolbox tourne sur l'architecture de votre machine ;
  si le build avait utilisé le `gcc` propre à la toolbox, il aurait réussi et donné un binaire arm64
  incapable de tourner dans l'image. Le contrôle fait échouer le build à la place.

## 2. Le construire

```bash
./eqos build hello
```

```
  cached  glibc 2.44
  build   hello 1
          -> /eqos/out/pkgs/hello-....tar.zst
```

Le paquet est un tarball de ce que le build a installé :

```bash
tar -tf out/pkgs/hello-*.tar.zst
```

```
./usr/bin/hello
```

Relancez le build et il dit `cached` : rien de ce dont il dépend n'a changé. Changez un caractère dans
`hello.c` et il se reconstruit, parce que la [clé](Recipes-fr#la-clé-de-build) couvre chaque fichier du
dossier de la recette.

## 3. Une image qui l'exécute

Une image pour lui part de `base` et ajoute le paquet et une unit qui l'exécute au démarrage. Créez
`images/hello/overlay/etc/systemd/system/hello.service` :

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

Les units ne sont pas activées par les presets ici (chaque image [désactive tout](Images-fr#presets) ce
qu'un preset ne nomme pas), donc l'overlay l'active avec le lien que ferait `systemctl enable` :

```bash
mkdir -p images/hello/overlay/etc/systemd/system/multi-user.target.wants
```

```bash
ln -s ../hello.service images/hello/overlay/etc/systemd/system/multi-user.target.wants/hello.service
```

Puis `images/hello/image.toml` :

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

Le marqueur de réussite est la ligne du programme lui-même, avec la machine qu'elle nomme. Elle ne peut
atteindre la console que si le kernel a démarré, si systemd a lancé l'unit, et si le binaire a tourné
sur x86_64.

## 4. Le prouver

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

Après la ligne hello, `boot-check` déclare le démarrage propre et éteint la machine, et ce n'est qu'alors
que forge dit `PASS`. Si l'unit avait échoué, le démarrage se serait terminé par `EQUANTICOS_BOOT_FAIL`
avec l'erreur propre de l'unit, et le test avec lui.

Pour la manipuler à la main, `./eqos run hello` vous donne la console avec un shell root : tapez `hello`.

## Ce que vous avez fait

Les mêmes quatre étapes ajoutent n'importe quoi à eQuanticOS : une recette qui construit à partir d'une
source épinglée et vérifie son propre résultat, un paquet que forge réutilise jusqu'à ce que quelque
chose change, une image qui combine paquets et overlays, et un démarrage qui dit, avec les propres mots
de l'image, que cela fonctionne. Ensuite :

- [Recettes](Recipes-fr) pour tout ce qu'une recette peut dire, et [Paquets](Packages-fr) pour de vraies
  recettes à copier.
- [Tests](Testing-fr) pour les contrôles que `boot-check` fait déjà et comment en ajouter un.
