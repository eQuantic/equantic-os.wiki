# Roadmap du projet

> 🌐 Cette page en : [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · **Français** · [Deutsch](Roadmap-de)

Ce qui est **devant nous**. Ce que le système fait déjà est documenté dans les autres pages, et ce
qu'a apporté chaque jalon est dans le [Changelog](Changelog-fr).

## Maintenant : les clients sur le GPU (jalon 6b)

Le compositeur dessine avec OpenGL ES via Mesa ([Graphismes](Graphics-fr)). Ensuite, ses clients :

- **La plateforme Wayland de Mesa** (wayland, wayland-protocols), pour qu'un client puisse dessiner
  avec EGL dans sa propre fenêtre, et **linux-dmabuf** dans le compositeur, pour qu'il affiche ces
  buffers sans les copier.
- **llvmpipe**, le moteur de rendu logiciel plus rapide de Mesa, comme repli sur les machines sans GPU
  pris en charge ; il demande LLVM, construit à partir des sources.
- **Un test** avec un client qui dessine via EGL, relu depuis l'écran.

## Ensuite : le bureau

- **Polices et texte** : FreeType, HarfBuzz, fontconfig.
- **D-Bus et logind** : sessions, seats et les services qu'attendent les bureaux.
- **Le shell** : le design system eQuantic Glass appliqué au compositeur, aux panneaux, au lanceur et
  aux notifications.
- **Onboarding** : l'expérience du premier démarrage à la place de `systemd-firstboot`.
- **Une connexion** : `agetty` et un vrai login, à la place du shell de développement sur la console.

## Matériel

- **Matériel de référence** : portables et PC courants d'abord, AMD d'abord, pour valider l'idée ; puis
  une petite liste fixe sur laquelle la qualité est promise.
- **Vrai GPU, Wi-Fi, audio et gestion de l'énergie** : amdgpu avec son firmware et le radeonsi de Mesa,
  puis le reste, chacun avec un test sur le matériel qu'il prend en charge.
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
