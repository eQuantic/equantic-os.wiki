# Toolbox

> 🌐 Cette page en : [English](Toolbox) · [Português](Toolbox-pt-BR) · [Español](Toolbox-es) · **Français** · [Deutsch](Toolbox-de)

La **toolbox** est le conteneur dans lequel tournent chaque build, image et démarrage, défini dans
`toolbox/Containerfile`. C'est pourquoi l'hôte n'a besoin de rien d'autre que Docker.

## Ce que c'est

Une image Debian trixie, qui tourne nativement sur l'architecture de l'hôte (arm64 sur Apple Silicon),
avec :

| Groupe | Paquets |
|---|---|
| Compilateurs croisés vers x86_64 | `gcc-x86-64-linux-gnu`, `g++-x86-64-linux-gnu`, `binutils-x86-64-linux-gnu` |
| Systèmes de build et leurs outils | `build-essential`, `meson`, `ninja-build`, `cmake`, `pkgconf`, `bison`, `flex`, `gawk`, `perl`, `python3`, `gperf`, `texinfo`, `bc` |
| Build de systemd | `python3-jinja2`, `python3-pyelftools`, `python3-pefile` |
| Build de Mesa | `python3-mako`, `python3-yaml`, `python3-packaging` |
| Génération de code Wayland | `wayland-scanner`, construit dans le Containerfile à partir du même tarball que `recipes/wayland` (avec `libexpat1-dev`) |
| Outils d'image | `systemd-repart`, `systemd-standalone-sysusers`, `erofs-utils`, `e2fsprogs`, `dosfstools`, `mtools`, `fdisk` |
| Démarrage | `qemu-system-x86`, `ovmf` |
| Clés et TLS | `gnupg`, `openssl` |
| Outils hôtes du kernel | `libelf-dev`, `libssl-dev` |
| Rust, pour forge et pour les recettes | `cargo`, `rustc`, et `libstd-rust-dev:amd64`, la bibliothèque standard pour les cibles x86_64 (amd64 est ajoutée comme architecture étrangère pour elle seule) |
| Archives et téléchargements | `cpio`, `xz-utils`, `bzip2`, `zstd`, `gzip`, `file`, `rsync`, `curl`, `ca-certificates`, `git` |

Les builds croisés qui génèrent du code Wayland (wayland lui-même, Mesa) ont besoin d'un
`wayland-scanner` de la même version que la libwayland contre laquelle ils construisent ; la toolbox
construit donc le sien à partir de la version qu'utilise la recette `wayland`, vérifiée avec le même
sha256. La recette `wayland` échoue si les deux versions divergent.

## Comment eqos l'exécute

```bash
./eqos test base
```

1. L'image de la toolbox est taguée `equanticos-toolbox:<12 premiers caractères hex du sha256 du Containerfile>`.
   Quand le Containerfile change, le tag change et `eqos` construit la nouvelle image ; rien d'autre ne
   déclenche de rebuild.
2. Le conteneur monte le dépôt sur `/eqos` et un **tmpfs de 12 Go** sur `/work` (`EQOS_WORK_SIZE` le
   change). Les builds et l'assemblage des images se font dans le tmpfs : il est rapide, sensible à la
   casse, et ne prend aucun espace disque.
3. Le home et le target de Cargo vivent sous `out/`, de sorte que forge ne se compile qu'une fois et
   reste compilé. Dans un git
   worktree, `out/` est celui du checkout principal, monté à sa place, de sorte qu'un worktree réutilise
   tous les paquets déjà construits. Son forge lui est propre, sous `out/cargo-target-worktrees/<nom>` : chaque arbre est monté sur
   `/eqos`, et un build partagé laisserait cargo prendre le forge d'un arbre pour celui d'un autre.
4. Pour `run --display` seulement, il publie le port VNC de la toolbox, 5900, sur le `127.0.0.1` de
   l'hôte, jamais sur ses autres adresses, en `EQOS_VNC_PORT` : 5901 par défaut, puisque le Partage
   d'écran du Mac lui-même écoute sur 5900. Aucune autre commande ne publie de port, de sorte que deux
   tests, ou un test et un run, ne se disputent jamais un port.
5. Il exécute `cargo build --release` pour forge, puis forge avec les arguments donnés à `eqos`.

## Compilation croisée

La toolbox n'exécute jamais un binaire cible. Les recettes se construisent avec les compilateurs croisés
x86_64 contre un sysroot fait de nos propres paquets
([Recettes](Recipes-fr#ce-que-reçoit-le-script-de-build)), et QEMU exécute le résultat en émulation
système complète. Sur un hôte x86_64, il en va de même : la toolbox y est x86_64, et les builds passent
toujours par les compilateurs croisés et le sysroot, donc le résultat est le même.

## Stage 0

Le GCC de la toolbox est celui de Debian, et `gcc-runtime` copie ses `libgcc_s` et `libstdc++` dans les images. Tant
que GCC n'est pas lui aussi construit à partir des sources, la version du compilateur fait partie de
chaque image : changer de release Debian pour la toolbox, c'est tout reconstruire, ce pour quoi
`FORGE_ABI` existe.

## Entretien

Chaque changement du Containerfile laisse derrière lui l'image précédente de la toolbox (1,5 à 2 Go).
Supprimez les anciennes :

```bash
docker images equanticos-toolbox
```

```bash
docker rmi equanticos-toolbox:<old tag>
```
