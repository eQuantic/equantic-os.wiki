# Graphismes

> 🌐 Cette page en : [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · **Français** · [Deutsch](Graphics-de)

Le bureau est construit de bas en haut, et chaque couche est prouvée par ce qui atteint l'écran.
Aujourd'hui la couche du bas est terminée : les pixels atteignent l'affichage via le modesetting du
kernel. Le compositeur est le travail en cours ([Roadmap](Roadmap-fr)).

## Kernel modesetting

Le kernel pilote lui-même les affichages (**KMS**, kernel modesetting) : il connaît les connecteurs,
leurs modes et les buffers qu'ils affichent. `libdrm` est la seule bibliothèque entre un programme et
lui.

Le kernel est construit avec `CONFIG_DRM` et `CONFIG_DRM_VIRTIO_GPU`, l'affichage de QEMU. Les pilotes
des vrais GPU, amdgpu en premier, viennent avec le jalon matériel, avec leur firmware. La recette
`linux` fait échouer le build si Kconfig abandonne l'une ou l'autre option.

## La preuve : kms-probe

`kms-probe` (`recipes/eqos-kms-probe`) est un programme C d'environ 150 lignes qui n'utilise que libdrm :

1. Il ouvre le premier `/dev/dri/card*` qui a un affichage connecté avec un mode.
2. Il choisit le mode préféré du connecteur et un CRTC capable de le piloter.
3. Il crée un dumb buffer de cette taille, peint ses quatre quadrants de couleurs fixes, et règle le
   mode avec lui.
4. Il affiche `EQUANTICOS_KMS_OK card=card0 connector=Virtual-1 mode=1280x800@75`, garde l'image
   affichée pendant le nombre de secondes qu'on lui a donné, et restaure ce qui s'y trouvait.

| Quadrant | Couleur |
|---|---|
| en haut à gauche | `#e0352b` |
| en haut à droite | `#2bb24c` |
| en bas à gauche | `#1e5eff` |
| en bas à droite | `#f5f5f7` |

L'image `desktop` l'exécute depuis `boot-check` (`/etc/equanticos/expect-display`), et son test relit
l'écran : quand `EQUANTICOS_KMS_OK` atteint la console, forge prend une capture de l'affichage
virtio-gpu via QMP et échoue sauf si chaque quadrant montre sa couleur
([Tests](Testing-fr#vérifier-lécran)).

```bash
./eqos test desktop
```

```
  screen  1280x800, 4 pixels as expected (/eqos/out/images/desktop/screen.ppm)
  step 1/1  EQUANTICOS_BOOT_OK ... display=Virtual-1:1280x800@75
  PASS
```

Le contrôle a déjà mérité sa place : sa première exécution a trouvé la capture noire et en 720x400,
parce que le VGA par défaut de q35 était l'écran que QEMU montrait, pas le virtio-gpu sur lequel la
sonde dessinait. Les démarrages de test avec affichage n'ont désormais plus de VGA par défaut.

## Ce qui vient ensuite

Le compositeur est celui d'eQuanticOS, écrit en Rust sur [Smithay](https://github.com/Smithay/smithay) :
l'écran, les fenêtres, l'entrée et l'animation sont là où se ressent la qualité du système, et les
posséder est ce qui permet au design system eQuantic Glass d'être plus qu'un thème. Il commence par un
rendu logiciel (pixman sur des dumb buffers), l'entrée via libinput, les keymaps via xkbcommon et
l'accès au seat via libseat, de sorte que tout le chemin puisse être prouvé avant l'arrivée de
l'accélération GPU (Mesa). Son test dessinera une fenêtre depuis un vrai client Wayland, déplacera le
pointeur via QEMU et cliquera, et relira chaque résultat depuis l'écran.
