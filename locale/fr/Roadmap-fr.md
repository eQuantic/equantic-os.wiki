# Roadmap du projet

> 🌐 Cette page en : [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · **Français** · [Deutsch](Roadmap-de)

Ce qui est **devant nous**. Ce que le système fait déjà est documenté dans les autres pages, et ce
qu'a apporté chaque jalon est dans le [Changelog](Changelog-fr).

## Maintenant : le bureau

- **Du texte pour les clients** : FreeType, HarfBuzz et fontconfig, avec le premier toolkit client, et
  JetBrains Mono avec le premier texte à chasse fixe.
- **Le shell** : le reste du design system eQuantic Glass dans le compositeur, après les cadres de
  fenêtre, la barre supérieure, les coins et les ombres des fenêtres, le redimensionnement par les
  bords, le dock, et l'ancrage aux bords de l'écran avec les bords magnétiques, l'assistant d'ancrage
  (snap assist) et les bords partagés, le verre avec sa teinte adaptative, et le menu de la fenêtre :
  les autres effets du verre, le HiDPI (échelles 2x et fractionnaires), le plein écran et le clavier
  du menu de la fenêtre, le menu système, les menus des applications et les icônes d'état, les
  applications épinglées et les icônes des applications dans le dock, le lanceur et les
  notifications.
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
