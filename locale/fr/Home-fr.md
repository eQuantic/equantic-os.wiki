# Wiki de documentation d'eQuanticOS

> 🌐 Cette page en : [English](Home) · [Português](Home-pt-BR) · [Español](Home-es) · **Français** · [Deutsch](Home-de)

**eQuanticOS** est une distribution Linux construite à partir des sources, qui vise une qualité de
niveau macOS sur un petit ensemble de matériel de référence. Chaque composant, du kernel et de la
bibliothèque C jusqu'à l'agent de mise à jour et à la pile d'affichage, est construit ici à partir
d'une source épinglée et vérifiée, par un outil de build à nous, [forge](Forge-fr), écrit en Rust.

Le système est conçu pour être **scellé** et **mis à jour de façon atomique** :

- `/usr`, tout l'OS, est une image erofs en lecture seule sur sa propre partition. Il y a deux
  partitions de ce genre, A et B : une nouvelle version est écrite dans celle qui ne tourne pas, et
  changer de version, c'est démarrer une autre image du kernel.
- Les mises à jour arrivent en HTTPS avec un manifeste signé. Une version qui ne démarre pas
  proprement trois fois est abandonnée, et la machine revient seule à la précédente.
- Chaque changement est prouvé par un **démarrage** : forge démarre l'image dans QEMU et ne réussit que
  lorsque l'image elle-même indique, sur sa console série, qu'elle a atteint l'état attendu. Un écran
  est prouvé en relisant ses pixels.

Le tout se construit sur un portable avec seulement Docker :

```bash
./eqos test disk
```

Cela construit chaque composant dont l'image `disk` a besoin, assemble un disque GPT amorçable, le
démarre via le firmware UEFI, puis exécute ses scénarios de mise à jour : installation, rollback,
signature falsifiée et téléchargement altéré.

## Par où commencer

Lisez ces pages dans l'ordre la première fois. Chacune s'appuie sur la précédente :

1. [Premiers pas](GettingStarted-fr) : ce dont vous avez besoin, le premier build et le premier
   démarrage.
2. [Tutoriel](Tutorial-fr) : ajouter un composant, le mettre dans une image et le prouver par un
   démarrage.
3. [Recettes](Recipes-fr) : comment un composant est construit.
4. [Images](Images-fr) : comment les composants deviennent un système amorçable.
5. [Tests](Testing-fr) : ce que vérifie un démarrage de test, et comment en écrire un.
6. [Processus de démarrage](BootProcess-fr) : ce qui se passe du firmware jusqu'à un système en
   fonctionnement.
7. [Organisation du disque](DiskLayout-fr) : les partitions, et pourquoi `/usr` en a deux.
8. [Mises à jour et rollback](Updates-fr) : comment une nouvelle version arrive, et comment une
   mauvaise repart.

La barre latérale garde cet ordre, puis viennent les sections à ouvrir quand vous en avez besoin :
**Le système en fonctionnement** (réseau, confiance et graphismes), **Fonctionnement** (l'architecture,
forge et le conteneur de build), **Référence** (chaque commande et chaque paquet) et **Projet** (ce
qu'a apporté chaque jalon, ce qui vient ensuite, et comment contribuer).

## État

eQuanticOS démarre, se met à jour et revient en arrière dans QEMU aujourd'hui, et a son propre
compositeur Wayland, qui affiche les fenêtres de ses clients dans ses propres cadres, avec des coins
arrondis et des ombres, dont les barres de titre les déplacent, les ferment, les agrandissent et les
restaurent et dont les bords les redimensionnent, suit le pointeur et dessine
avec OpenGL ES via le llvmpipe de Mesa ; les clients dessinent avec EGL ou transmettent des dma-bufs,
et il dessine du texte en Inter et une barre supérieure avec l'application active et l'horloge. Il
tourne dans une session logind, sur le bus système que toute image avec systemd a désormais. Il n'a pas encore de bureau que des gens utiliseraient : le reste du shell
vient ensuite. Le [Changelog](Changelog-fr) liste ce qu'a apporté chaque jalon, et la
[Roadmap](Roadmap-fr) ce qui vient ensuite, y compris le premier matériel de référence.

## Règles que le projet respecte

Elles viennent du `CLAUDE.md` du dépôt, et chaque page ici les suppose :

- **La preuve, c'est un démarrage.** Un changement dans une recette, une image ou forge est terminé
  quand `./eqos test <image>` réussit, pas quand il compile.
- **Échouer bruyamment.** Après une étape de build qui peut perdre quelque chose en silence, une recette
  le vérifie et fait échouer le build.
- **Chaque source est épinglée par sha256**, pris dans le checksum signé ou publié du projet. Quand il
  n'y en a pas, la page dit comment la source a été vérifiée à la place (voir [Paquets](Packages-fr)).
- **Seule la recette `filesystem`** écrit `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr/sbin` ou
  `/usr/lib64` : avec un `/usr` fusionné, ce sont des liens symboliques.
- **Le matériel de clés n'est jamais commité ni affiché.**

## Pour les contributeurs

Le wiki suit la branche principale de
[eQuantic/equantic-os](https://github.com/eQuantic/equantic-os). Un changement que remarquerait
quelqu'un qui construit ou fait tourner l'OS met à jour la page qui le décrit dans la même pull request,
sur une branche de ce wiki nommée exactement comme celle de la pull request, fusionnée dans master quand
la pull request est fusionnée ; un jalon ajoute son entrée au [Changelog](Changelog-fr).
[Contribuer](Contributing-fr) décrit tout le chemin d'un changement, de l'issue sur le tableau jusqu'à la
fusion.

Les pages sont d'abord écrites en anglais. Chaque traduction vit dans `locale/<language>/` sous la forme
`<Page>-<language>.md`, avec les mêmes titres dans le même ordre, et chaque page commence par la ligne
de langues ci-dessus.
