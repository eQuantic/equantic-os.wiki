# Organisation du disque

> 🌐 Cette page en : [English](DiskLayout) · [Português](DiskLayout-pt-BR) · [Español](DiskLayout-es) · **Français** · [Deutsch](DiskLayout-de)

`./eqos image disk` écrit `out/images/disk/disk.raw`, un disque GPT qui démarre comme un OS à système
scellé : l'OS est une seule image en lecture seule, et les données propres à la machine vivent à part.

| Partition | Type GPT | Système de fichiers | Taille | Contient |
|---|---|---|---|---|
| ESP (`ESP`) | `esp` | vfat | 512M | systemd-boot et une UKI par version installée |
| slot usr A (`equanticos_<version>`) | `usr-x86-64` | erofs, lecture seule | 1G | `/usr` : tout l'OS |
| slot usr B (`_empty`) | `usr-x86-64` | aucun pour l'instant | 1G | l'endroit où la prochaine version est écrite |
| racine (`equanticos-root`) | `root-x86-64` | ext4 | 512M | `/etc`, `/var`, `/home` |

## Pourquoi /usr est une partition

Tout ce que livre l'OS est sous `/usr` : programmes, bibliothèques, units, configuration par défaut, le
bundle de CA, la clé qui signe les mises à jour. En faire un système de fichiers à part, en lecture
seule et compressé, apporte :

- **Une version est un seul fichier.** Une release est l'image `/usr` plus son UKI, écrite en entier et
  vérifiée en entier. Il n'y a pas d'état de gestionnaire de paquets qui dérive.
- **Rien ne modifie l'OS dans son dos.** erofs est en lecture seule par conception ; un système en
  fonctionnement ne peut pas modifier l'image depuis laquelle il a démarré.
- **Deux versions côte à côte.** Avec deux slots, une nouvelle version est écrite dans celui qui ne
  tourne pas, et la démarrer est un choix fait au niveau du chargeur de démarrage. L'ancienne reste
  amorçable jusqu'à ce que la nouvelle ait fait ses preuves ([Mises à jour et rollback](Updates-fr)).

La partition racine ne garde que ce qui appartient à la machine : `/etc` pour la configuration locale
par-dessus les valeurs par défaut de `/usr`, `/var` pour l'état, `/home` pour les fichiers des
personnes. Une mise à jour n'y écrit jamais.

## Comment le disque est construit

Les partitions sont définies dans `images/disk/repart.d/` et écrites par **systemd-repart**, hors ligne,
sans root ni périphériques loop :

```ini
# /usr slot A: the version this image ships, read-only.
[Partition]
Type=usr-x86-64
Label=equanticos_@VERSION@
Format=erofs
CopyFiles=/usr:/
ReadOnly=yes
SizeMinBytes=1G
SizeMaxBytes=1G
```

forge remplit `@VERSION@` avec la version de l'image (`[disk] version` dans `image.toml`). Le type doit
nommer l'architecture : un `Type=usr` nu désigne celle de la machine de build (arm64 sur un hôte Apple
Silicon), et forge le refuse.

Avant l'exécution de repart, forge assemble une version de l'OS :

1. Décompresse les paquets et les overlays dans un arbre, ajoute `IMAGE_ID` et `IMAGE_VERSION` à
   `os-release`, et place la moitié publique de la clé de release dans
   `/usr/lib/systemd/import-pubring.pgp`.
2. Sort `/usr` de l'arbre : il devient le slot A. Le reste devient la partition racine, avec des points
   de montage `/usr` et `/efi` vides.
3. Construit l'initrd à partir de `[disk] initrd_packages` et de `images/disk/initrd-overlay/`.
4. Remplit l'ESP : systemd-boot en `EFI/BOOT/BOOTX64.EFI`, `images/disk/esp/` (la configuration du
   chargeur), et l'UKI construite par le `ukify` de notre systemd.

L'ESP fait 512M parce qu'un système de fichiers FAT32 a besoin d'assez de clusters pour que le firmware
le lise ; à 256M, elle sortait trop petite et OVMF l'ignorait.

## Le démarrer

```bash
./eqos test disk
```

```bash
./eqos run disk
```

Un démarrage de test utilise `-snapshot` : le disque reste tel qu'il a été construit. `run` le démarre
pour de bon, et ce qui change (la partition racine, une deuxième version dans le slot B, les compteurs
de démarrage) reste.
