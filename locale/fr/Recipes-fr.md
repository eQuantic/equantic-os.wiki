# Recettes

> 🌐 Cette page en : [English](Recipes) · [Português](Recipes-pt-BR) · [Español](Recipes-es) · **Français** · [Deutsch](Recipes-de)

Une **recette** construit un composant à partir des sources. C'est un dossier, `recipes/<name>/`, qui
contient un `recipe.toml` et tout fichier que lit le build (une config du kernel, un patch, un fichier
C). forge la transforme en **paquet** : un tarball de ce que le build a installé, réutilisé tant que la
recette ne change pas.

## recipe.toml

```toml
name = "xz"
version = "5.8.5"
depends = ["glibc"]
build = '''
. "$TOOLCHAIN_ENV"
./configure $HOST_ARGS --build="$(gcc -dumpmachine)" \
    --disable-static --disable-doc --disable-nls
make -j"$JOBS"
make install DESTDIR="$DESTDIR"
find "$DESTDIR" -name '*.la' -delete
test -e "$DESTDIR/usr/lib/liblzma.so.5"
'''

# xz publishes only GPG signatures; this sha256 was the same on GitHub's
# release and on SourceForge.
[source]
url = "https://github.com/tukaani-project/xz/releases/download/v5.8.5/xz-5.8.5.tar.xz"
sha256 = "753b33d20371fc0765e202763ef7771000b255fcb0b73951cf8c2baa86be47d2"
```

| Champ | Signification |
|---|---|
| `name` | doit être le nom du dossier |
| `version` | la version amont, affichée dans la sortie du build ; elle ne décide pas des rebuilds, c'est la [clé](#la-clé-de-build) qui le fait |
| `depends` | les recettes dont ce build compile et lie les paquets |
| `build` | un script bash, exécuté avec `-e -u -o pipefail` : la première commande qui échoue fait échouer le build |
| `[source]` | ce qu'il faut télécharger : `url`, `sha256`, et éventuellement `file` et `unpack` |
| `local` | à la place de `[source]` : un dossier de ce dépôt à construire, p. ex. `"desktop"` |

`build` va **avant** `[source]` : en TOML, tout ce qui suit un en-tête de table appartient à cette
table.

### La source

forge télécharge le fichier une seule fois dans `out/sources/` et le refuse si son sha256 ne
correspond pas. Une source est décompressée dans le dossier de sources du build, son répertoire racine
retiré, de sorte que le script démarre là où se trouve `./configure` ou `meson.build`.

- `file` nomme le téléchargement quand le dernier segment de l'URL est un mauvais nom : les archives de
  tags GitHub s'appellent toutes `v<version>.tar.gz`.
- `unpack = false` copie un fichier unique au lieu de le décompresser (`ca-certificates` est un seul
  `.pem`).
- `local = "<dossier>"` construit du code conservé dans ce dépôt plutôt que téléchargé : le dossier est
  copié comme source (sans `target/`), et chacun de ses fichiers fait partie de la
  [clé](#la-clé-de-build). `eqos-desktop` construit ainsi le workspace Cargo `desktop/`.
- Ni `[source]` ni `local` : c'est une recette qui ne construit qu'à partir de son propre dossier.
  `filesystem` crée la disposition racine à partir de rien.

Le commentaire au-dessus de `[source]` dit d'où vient le checksum. C'est une règle, pas une habitude :
un sha256 pris dans le checksum signé ou publié du projet, ou, quand le projet n'en publie aucun,
comment le fichier a été vérifié à la place (une signature, un tag signé, deux miroirs qui concordent).
[Paquets](Packages-fr) les liste tous.

## Ce que reçoit le script de build

Le script s'exécute dans un dossier neuf du tmpfs de la toolbox, avec la source décompressée comme
répertoire de travail et ces variables définies :

| Variable | Valeur |
|---|---|
| `SRC` | le dossier de sources (le répertoire de travail) |
| `SYSROOT` | le paquet de chaque dépendance décompressé : ce contre quoi le build compile et lie |
| `DESTDIR` | où installer ; cela devient le paquet |
| `FILES` | le dossier propre de la recette, pour ses patchs, configs et fichiers sources |
| `TARGET` | `x86_64-linux-gnu` |
| `CROSS_COMPILE` | `x86_64-linux-gnu-` |
| `JOBS` | le nombre de CPU |
| `PKG_NAME`, `PKG_VERSION` | le nom et la version de la recette |
| `TOOLCHAIN_ENV` | un fichier à sourcer pour autotools et les makefiles simples |
| `MESON_CROSS_FILE` | un fichier croisé meson |
| `CMAKE_CROSS_TOOLCHAIN` | un fichier de toolchain CMake |

Les builds compilent en croisé : la machine de build n'exécute jamais un binaire cible. Deux fichiers
optionnels orientent un système de build vers la cible et le sysroot :

- `. "$TOOLCHAIN_ENV"` définit `CC` et `CXX` (les compilateurs croisés avec `--sysroot`), les binutils,
  pkg-config pointé sur le sysroot uniquement, et `HOST_ARGS` pour autotools (`--host`,
  `--prefix=/usr`, `--libdir=/usr/lib`, `--sbindir=/usr/bin`...).
- `meson setup build --cross-file "$MESON_CROSS_FILE"` fait de même pour meson.
- `cmake -DCMAKE_TOOLCHAIN_FILE="$CMAKE_CROSS_TOOLCHAIN"` fait de même pour CMake : les compilateurs
  x86_64, le sysroot, et des recherches de bibliothèques et d'en-têtes dans le sysroot uniquement. Il
  est exporté sous son propre nom, et non comme `CMAKE_TOOLCHAIN_FILE`, que CMake lirait de lui-même
  dans l'environnement et appliquerait aussi à un outil construit pour la machine de build.
- Pour Rust, `TOOLCHAIN_ENV` définit aussi `CARGO_BUILD_TARGET=x86_64-unknown-linux-gnu`, le gcc croisé
  comme éditeur de liens avec `--sysroot`, `CARGO_TARGET_DIR` dans le dossier de travail du build et
  `PKG_CONFIG_ALLOW_CROSS=1`, de sorte que `cargo build --release --locked` construise pour la cible et
  lie contre le sysroot. Les crates viennent de crates.io telles que `Cargo.lock` les épingle, chacune
  vérifiée par cargo contre son sha256.

Ils sont optionnels parce que certains builds ont aussi besoin du compilateur propre à la machine de
build : les outils hôtes du kernel, par exemple, doivent trouver les bibliothèques de la toolbox.

## Échouer bruyamment

Un build peut réussir et pourtant être faux : Kconfig abandonne une option dont une dépendance manque,
un script configure désactive en silence une fonctionnalité qu'il n'a pas trouvée, un éditeur de liens
choisit la bibliothèque de la machine de build. Partout où cela peut arriver, la recette se termine par
un contrôle qui fait échouer le build :

```bash
test -e "$DESTDIR/usr/lib/libinput.so.10"
```

La recette `linux` compare le `.config` final avec chaque option qu'elle a demandée. `busybox` vérifie
que son binaire est x86_64 et charge notre chargeur dynamique. `curl` vérifie que HTTPS est présent. Un
échec là est bon marché ; le même défaut découvert au démarrage ne l'est pas.

## /usr fusionné

`/bin`, `/sbin`, `/lib` et `/lib64` sont des liens symboliques vers `/usr`, et `/usr/sbin` et
`/usr/lib64` n'existent pas. Seule la recette `filesystem` les crée. forge retire ces chemins de tout
autre paquet quand ils sont vides, et fait échouer le build quand ils contiennent quelque chose :
installez plutôt dans `/usr/bin` et `/usr/lib` (`HOST_ARGS` le dit déjà à autotools).

## La clé de build

Un paquet est stocké sous `out/pkgs/<name>-<key>.tar.zst`. La clé est un sha256 de :

- chaque fichier du dossier de la recette et de son dossier `local` (sauf `.DS_Store` et `target/`),
- les clés de ses dépendances,
- `FORGE_ABI`, une constante de forge incrémentée quand l'environnement de build change d'une manière
  que les recettes ne peuvent pas voir.

Ainsi, modifier une recette, ou n'importe quel fichier de son dossier, la reconstruit ainsi que tout ce
qui en dépend, et rien d'autre.

## Écrire une nouvelle recette

1. Copiez une recette qui utilise le même système de build : `xz` (autotools), `libdrm` (meson), `zlib`
   (configure simple), `eqos-desktop` (Rust, depuis ce dépôt).
2. Épinglez la source. Téléchargez-la, trouvez le checksum ou la signature publiés par le projet, et
   écrivez dans le commentaire comment vous l'avez vérifiée.
3. Installez uniquement dans `/usr`, sans bibliothèques statiques ni documentation (`strip_dev` dans
   l'image retire ce qui passe à travers).
4. Terminez par un contrôle de ce dont le système aura besoin dans le paquet.
5. `./eqos build <name>`, puis mettez-la dans une image et lancez `./eqos test`. Le
   [Tutoriel](Tutorial-fr) parcourt tout cela.
