# Vue d'ensemble de l'architecture

> 🌐 Cette page en : [English](Architecture) · [Português](Architecture-pt-BR) · [Español](Architecture-es) · **Français** · [Deutsch](Architecture-de)

## L'idée

eQuanticOS vise la qualité que l'on attend de macOS sur du matériel que les gens ont déjà. Deux choix
découlent de cet objectif, et la plus grande partie de ce wiki les concerne :

- **Une base à nous, construite à partir des sources.** Chaque composant est construit ici à partir
  d'une source épinglée et vérifiée, avec les options choisies pour ce système, et rien n'est hérité des
  décisions d'une autre distribution. Quand quelque chose se comporte mal, la cause est dans ce dépôt.
- **Un système scellé, mis à jour en entier.** L'OS est une seule image en lecture seule qui est
  remplacée, jamais corrigée sur place. Une machine fait tourner une version qui a été construite et
  testée comme un tout, et peut toujours revenir à la précédente.

Le travail commence sur des portables et des PC courants (AMD d'abord), pour valider l'idée, et se
resserre sur un petit ensemble de matériel de référence, ce qui rend le niveau de qualité atteignable.

## Les pièces

```
recipes/   ──forge build──▶  out/pkgs/*.tar.zst  ──forge image──▶  out/images/<image>/
  one folder                    one package per                    initramfs, or a GPT
  per component                 recipe and key                     disk with A/B /usr
                                                                         │
                                                                   forge test
                                                                         ▼
                                                          QEMU boot: serial markers,
                                                          screenshots, update scenarios
```

| Partie | Où | Page |
|---|---|---|
| **Recettes** : comment chaque composant est construit | `recipes/<name>/` | [Recettes](Recipes-fr) |
| **Images** : quels paquets forment un système, et ses fichiers par-dessus | `images/<name>/` | [Images](Images-fr) |
| **forge** : construit les recettes, assemble les images, les démarre et les teste | `forge/` (Rust) | [Forge](Forge-fr) |
| **La toolbox** : le conteneur dans lequel tourne chaque build | `toolbox/Containerfile` | [Toolbox](Toolbox-fr) |
| **`eqos`** : exécute forge dans la toolbox depuis l'hôte | `eqos` | [Commandes](Commands-fr) |

## Le système qu'il construit

| Couche | Composant | Page |
|---|---|---|
| Du firmware au kernel | UEFI, systemd-boot, une UKI par version | [Processus de démarrage](BootProcess-fr) |
| Stockage | GPT : ESP, deux slots `/usr` erofs, racine ext4 | [Organisation du disque](DiskLayout-fr) |
| Kernel | Linux 7.3, notre configuration par-dessus le defconfig x86_64 | [Paquets](Packages-fr) |
| Bibliothèque C | glibc 2.44 | [Paquets](Packages-fr) |
| Init et services | systemd 262 | [Processus de démarrage](BootProcess-fr) |
| Mises à jour | systemd-sysupdate, manifestes signés, comptage des démarrages | [Mises à jour et rollback](Updates-fr) |
| Réseau | systemd-networkd, systemd-resolved, curl et OpenSSL | [Réseau et confiance](NetworkAndTrust-fr) |
| Affichage et entrée | KMS, Mesa (GBM, EGL, OpenGL ES), libinput, xkbcommon, libseat via logind ; `eqos-compositor`, le nôtre, en Rust, dans une session logind | [Graphismes](Graphics-fr) |

## Principes

**La preuve, c'est un démarrage.** Compiler prouve peu de choses sur un OS. Chaque image a un test qui
la démarre et ne réussit que sur ce que l'image rapporte d'elle-même : que systemd a atteint `running`
sans unit en échec, que `/usr` est le slot erofs qu'il doit être, que l'écran montre ce qui a été
dessiné. Un changement est terminé quand le test de son image réussit.

**Échouer bruyamment.** Les défauts qui coûtent le plus sont ceux qui se construisent sans problème :
une option que Kconfig a abandonnée, une fonctionnalité que configure a désactivée faute de trouver une
bibliothèque, un binaire lié aux bibliothèques de la machine de build. Les recettes les vérifient à la
fin du build, et les tests vérifient des faits, pas des codes de sortie.

**Sources vérifiées.** Chaque source est épinglée par sha256, et la recette dit d'où vient ce checksum :
un checksum signé ou publié, un tag signé, ou deux miroirs qui concordent.

**Compilé en croisé, jamais émulé.** Les builds tournent nativement sur l'architecture de l'hôte et
compilent en croisé vers x86_64. Un build n'exécute jamais un binaire cible, ce qui le garde rapide sur
un portable arm64 et honnête sur ce qui est construit pour quoi.

**À nous là où cela compte.** Là où une couche définit le ressenti du système (le compositeur, le
shell, l'onboarding), elle est à nous. Là où une couche est de l'infrastructure bien faite ailleurs (le
kernel, systemd, libinput), nous la construisons à partir des sources et la configurons, sans la forker.

## Stage 0

Deux choses viennent encore de la toolbox plutôt que de recettes :

- **Le compilateur.** Le GCC croisé est celui de Debian, et `gcc-runtime` copie ses `libgcc_s` et
  `libstdc++` dans l'image au lieu de les construire.
- **Les outils d'image.** systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat et systemd-sysusers écrivent
  des systèmes de fichiers sur la machine de build. Aucun n'est livré dans l'image.

Les deux figurent dans la [Roadmap](Roadmap-fr) : la toolchain sera construite à partir des sources comme
tout le reste.
