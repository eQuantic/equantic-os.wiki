# Forge

> 🌐 Cette page en : [English](Forge) · [Português](Forge-pt-BR) · [Español](Forge-es) · **Français** · [Deutsch](Forge-de)

**forge** est l'outil de build d'eQuanticOS, écrit en Rust, dans `forge/`. Il construit les recettes en
paquets, assemble les paquets en images, démarre les images dans QEMU et juge le résultat. `./eqos` le
construit et l'exécute dans la [toolbox](Toolbox-fr) ; cette page explique comment il est construit en
interne.

## Modules

| Fichier | Rôle |
|---|---|
| `main.rs` | la ligne de commande : `list`, `build`, `image`, `run`, `test` |
| `recipe.rs` | charge `recipes/*/recipe.toml`, vérifie les dépendances, les ordonne, calcule les clés de build |
| `build.rs` | construit une recette : fetch, sysroot, fichiers de toolchain, le script de build, le contrôle du `/usr` fusionné, le paquet |
| `image.rs` | charge `image.toml`, assemble les images initramfs et disque, construit les releases de mise à jour |
| `boot.rs` | exécute QEMU : interactif, tests à un seul démarrage, scénarios avec le serveur de mise à jour |
| `display.rs` | exécute les étapes d'écran via QMP : relit l'écran et vérifie les pixels, déplace le pointeur, clique |
| `keys.rs` | clés de signature de développement, signatures de manifestes, la CA de test |
| `util.rs` | petits utilitaires partagés : exécution de commandes, hachage, décompression |

## Où il travaille

forge s'exécute depuis la racine du dépôt (ou `FORGE_ROOT`). Il écrit :

| Chemin | Quoi |
|---|---|
| `out/sources/` | téléchargements, vérifiés une fois |
| `out/pkgs/` | paquets, `<name>-<key>.tar.zst` |
| `out/logs/` | le dernier log de build de chaque recette |
| `out/images/` | images assemblées, logs de démarrage, captures d'écran, releases de mise à jour |
| `out/keys/` | clés ([Mises à jour et rollback](Updates-fr#clés)) |
| `FORGE_WORK` | espace de travail pour les builds et l'assemblage d'images ; `eqos` le pointe vers un tmpfs |

Les paquets sont des tarballs zstd plutôt que des dossiers parce que le volume de l'hôte peut être
insensible à la casse (le défaut de macOS), et que les en-têtes du kernel contiennent des fichiers dont
les noms ne diffèrent que par la casse. Tout ce qui a besoin de noms sensibles à la casse reste dans le
tmpfs ou dans un tarball.

## Construire une recette

Pour chaque recette dans l'ordre des dépendances, sauf si son paquet existe déjà :

1. **Fetch.** Télécharger la source une fois dans `out/sources/`, la refuser si son sha256 ne
   correspond pas, et la décompresser en retirant son répertoire racine (ou la copier, quand
   `unpack = false`). Une source `local` est copiée depuis le dépôt à la place.
2. **Sysroot.** Décompresser le paquet de chaque dépendance, récursivement, dans un dossier sysroot.
3. **Fichiers de toolchain.** Écrire `toolchain.env` et `meson-cross.ini`, tous deux pointant vers les
   compilateurs croisés et le sysroot.
4. **Build.** Exécuter le script de la recette sous `bash -e -u -o pipefail` avec les
   [variables](Recipes-fr#ce-que-reçoit-le-script-de-build), toute la sortie dans `out/logs/<name>.log`.
   En cas d'échec, afficher les 60 dernières lignes.
5. **Contrôle.** Refuser les chemins réservés (`bin`, `sbin`, `lib`, `lib64`, `usr/sbin`, `usr/lib64`)
   sauf si la recette est `filesystem` : les retirer quand ils sont vides, échouer quand ils contiennent
   quelque chose.
6. **Paquet.** Tar et zstd de `DESTDIR` dans le paquet.

La clé est un sha256 des fichiers de la recette, des clés de ses dépendances et de `FORGE_ABI`
([Recettes](Recipes-fr#la-clé-de-build)).

## Assembler une image

[Images](Images-fr#comment-une-image-est-assemblée) et
[Organisation du disque](DiskLayout-fr#comment-le-disque-est-construit) décrivent les étapes. Trois
détails comptent quand on les modifie :

- Une image disque refuse les définitions repart avec un `Type=usr` ou `Type=root` nu, qui désignerait
  l'architecture de la machine de build.
- `systemd-repart` s'exécute avec `TMPDIR` dans le tmpfs de travail ; par défaut, il écrirait ses
  fichiers temporaires dans la couche propre du conteneur.
- Les scripts shell (`#!/bin/sh`) de chaque overlay sont vérifiés avec `sh -n` avant d'être copiés : un
  script qui ne se parse pas fait échouer l'image, pas le démarrage.

## Démarrer et juger

`boot.rs` construit une seule ligne de commande QEMU pour tous les usages : q35, `-cpu max`, 1 GiB, deux
CPU, `-nographic` avec la console série sur stdio. Une image disque ajoute le code d'OVMF et une copie de
son stockage de variables, le disque en virtio, des chaînes SMBIOS pour les credentials et la ligne de
commande supplémentaire, et `-snapshot` pour les tests. Un test avec des étapes d'écran ajoute virtio-gpu,
`-vga none`, une tablette et un clavier virtio, et un socket QMP.

`watch` lit stdout et stderr ligne par ligne, écrit chacune dans le log, échoue aussitôt sur un texte
`fail`, avance à travers les étapes attendues dans l'ordre, exécute chaque étape d'écran quand sa
ligne apparaît, et exige que QEMU se termine proprement après la dernière étape, toutes les étapes
d'écran étant faites. Un timeout nomme l'étape qu'il attendait.

Pour les scénarios, forge construit d'abord chaque release (un `/usr` erofs avec les overlays de la
release et son UKI), écrit `SHA256SUMS`, le signe avec la clé du scénario, corrompt éventuellement chaque
image `/usr`, et sert le dossier en HTTPS depuis un petit serveur Python sur le port 8443 pendant la
durée du scénario.

## Clés

`keys.rs` crée les clés à la première utilisation et garde leurs moitiés secrètes dans `out/keys/` avec
le mode 0600. gpg s'exécute avec un home dans le tmpfs de travail, recréé à neuf à partir de la clé
exportée à chaque fois, de sorte qu'aucun socket d'agent ni trousseau ne reste sur le disque de l'hôte.
Il signe avec des clés ed25519 et exporte des trousseaux publics pour les images. La CA de test et le
certificat du serveur sont en P-256, faits avec openssl, le certificat étant valide pour l'IP
`10.0.2.2`.
