# Roadmap du projet

> 🌐 Cette page en : [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · **Français** · [Deutsch](Roadmap-de)

Ce qui est **devant nous**. Ce que le système fait déjà est documenté dans les autres pages, et ce
qu'a apporté chaque jalon est dans le [Changelog](Changelog-fr).

## Maintenant : le compositeur (jalon 5b)

Le compositeur Wayland propre à eQuanticOS, en Rust sur [Smithay](https://github.com/Smithay/smithay).
La première étape est un compositeur qui tourne sur les interfaces brutes du kernel et qui est prouvé de
bout en bout dans un démarrage de test :

- l'affichage via KMS, dessiné en logiciel avec pixman sur des dumb buffers ;
- l'entrée via libinput, les keymaps via xkbcommon et xkeyboard-config, les périphériques via libseat ;
- un vrai client Wayland qui dessine une fenêtre ;
- un test qui relit la fenêtre depuis l'écran, déplace le pointeur et clique via QEMU, et vérifie que le
  curseur a bougé et que le clic a atteint le client.

Les bibliothèques en dessous sont déjà construites : pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config et seatd. forge gagne des recettes Rust, compilées en croisé contre la bibliothèque
standard de la cible.

## Ensuite : le bureau

- **Rendu GPU** : Mesa, avec radeonsi pour le matériel AMD et llvmpipe comme repli logiciel.
- **Polices et texte** : FreeType, HarfBuzz, fontconfig.
- **D-Bus et logind** : sessions, seats et les services qu'attendent les bureaux.
- **Le shell** : le design system eQuantic Glass appliqué au compositeur, aux panneaux, au lanceur et
  aux notifications.
- **Onboarding** : l'expérience du premier démarrage à la place de `systemd-firstboot`.
- **Une connexion** : `agetty` et un vrai login, à la place du shell de développement sur la console.

## Matériel

- **Matériel de référence** : portables et PC courants d'abord, AMD d'abord, pour valider l'idée ; puis
  une petite liste fixe sur laquelle la qualité est promise.
- **Vrai GPU, Wi-Fi, audio et gestion de l'énergie** : amdgpu avec son firmware, puis le reste, chacun
  avec un test sur le matériel qu'il prend en charge.
- **Installation sur disque** : d'une image live vers un disque interne, et agrandissement de la
  partition racine au premier démarrage avec systemd-repart.

## Releases

- **Une clé de release conservée hors des machines de développement**, qui signe dans le pipeline de
  release ; les images livrent sa moitié publique à la place de la clé de développement.
- **`updates.equantic.tech`** : le vrai serveur de mise à jour.
- **Quand les mises à jour s'exécutent** : comment une personne est informée, et sollicitée, avant que
  la machine installe une version et redémarre.
- **Secure Boot** : UKI et systemd-boot signés.

## La toolchain

- **GCC construit à partir des sources**, remplaçant le compilateur de la toolbox et `gcc-runtime` (la
  fin du [stage 0](Toolbox-fr#stage-0)).
- **Un initrd plus petit** : seulement ce dont a besoin la recherche et le montage de la racine et de
  `/usr`.
- **Les programmes d'util-linux**, remplaçant ceux de busybox.
