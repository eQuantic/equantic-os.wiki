# Graphismes

> 🌐 Cette page en : [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · **Français** · [Deutsch](Graphics-de)

Le bureau est construit de bas en haut, et chaque couche est prouvée par ce qui atteint l'écran.
Aujourd'hui eQuanticOS a son propre compositeur Wayland : il affiche la fenêtre d'un client, suit le
pointeur et transmet les clics et les touches à la fenêtre qui est dessous, et dessine avec OpenGL ES
via Mesa. Les clients qui dessinent eux-mêmes avec le GPU viennent ensuite ([Roadmap](Roadmap-fr)).

## La pile

| Couche | Composant | Rôle |
|---|---|---|
| Affichage | le KMS du kernel, `virtio-gpu` dans QEMU | modes, connecteurs, les buffers à l'écran |
| Dessin | Mesa : GBM, EGL, OpenGL ES | buffers que l'affichage balaie, et le dessin dedans ; softpipe dessous pour l'instant |
| Entrée | evdev, libevdev, mtdev, libinput | claviers, souris, touchpads et tablettes |
| Keymaps | libxkbcommon, xkeyboard-config | codes de touches en symboles, dans toutes les dispositions |
| Seat | libseat (le backend intégré de seatd) | accès aux périphériques d'affichage et d'entrée |
| Compositeur | `eqos-compositor`, en Rust sur [Smithay](https://github.com/Smithay/smithay) | fenêtres, pointeur, focus, le protocole Wayland |
| Clients | libwayland, l'EGL de Mesa sur Wayland | ce sur quoi reposent les clients C et EGL |

Le kernel est construit avec `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` et
`CONFIG_VIRTIO_INPUT`. Les pilotes des vrais GPU, amdgpu en premier, viennent avec le jalon matériel,
avec leur firmware.

## Le compositeur

`eqos-compositor` est celui d'eQuanticOS, dans `desktop/compositor` : l'écran, les fenêtres, l'entrée
et l'animation sont là où se ressent la qualité du système, et les posséder est ce qui permet au design
system eQuantic Glass d'être plus qu'un thème. Il est construit par la recette `eqos-desktop`, qui
compile pour x86_64 le workspace Cargo `desktop/` de ce dépôt.

Ce qu'il fait aujourd'hui :

- **Écran.** Il prend le premier affichage connecté via libseat et règle son mode préféré. GBM
  alloue des buffers que l'affichage sait balayer, EGL et OpenGL ES dessinent dedans, et le
  `DrmCompositor` de Smithay tient la chaîne d'échange (swapchain), ne redessine que ce qui a changé et
  fait les flips. Une image attend le vblank de la précédente, et les clients reçoivent leurs callbacks
  de frame quand il arrive.
- **Fenêtres.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, wl_seat, wl_data_device et wl_output. Une nouvelle
  fenêtre est centrée sur l'écran, placée au premier plan et reçoit le clavier. Un clic place au premier
  plan la fenêtre sous le pointeur et lui donne le focus.
- **Entrée.** libinput via le seat : mouvement relatif et absolu du pointeur, boutons, défilement et
  touches, avec une keymap de xkeyboard-config. Le pointeur est une flèche que le compositeur dessine
  lui-même.

Il tourne comme `eqos-compositor.service`, une unit `Type=notify` : systemd la considère démarrée une
fois sa première image à l'écran, donc un démarrage qui atteint `running` a un bureau. Les clients le
trouvent dans `/run/equanticos-desktop/wayland-0`.

Mesa n'est construit qu'avec softpipe, pour l'instant. Sur un affichage qu'aucun pilote GPU ne prend en
charge, le virtio-gpu de QEMU par exemple, GBM se rabat sur `kms_swrast`, qui dessine avec softpipe
dans des dumb buffers : le compositeur exécute dans chaque test le même chemin OpenGL ES que sur un
GPU. Le pointeur est dessiné dans l'image plutôt que sur un plan de curseur, parce que la capture
d'écran de QEMU ne montre pas le plan de curseur de virtio-gpu, et qu'un test qui ne peut pas voir le
pointeur ne peut pas le prouver.

## Clients

Un client Wayland remet au compositeur le contenu de sa fenêtre dans un buffer, de deux façons, et le
compositeur accepte les deux :

- **wl_shm** : des pixels en mémoire partagée, dessinés par le CPU. Le compositeur les téléverse dans
  OpenGL ES.
- **linux-dmabuf** : un buffer sur le GPU, remis comme descripteur de fichier dma-buf, que le
  compositeur importe dans OpenGL ES sans copie. Le compositeur annonce les formats que son moteur de
  rendu sait lire et le périphérique sur lequel les allouer (le render node).

Les clients qui dessinent avec OpenGL ES le font via l'EGL de Mesa et sa plateforme Wayland, sur
libwayland. Dans QEMU, Mesa n'a pas de pilote pour le render node de virtio-gpu, donc un client EGL se
rabat sur le logiciel et envoie des buffers wl_shm (Mesa affiche `failed to create dri2 screen` sur la
console, comme ici). Sur un GPU, il envoie des dma-bufs.

## La preuve

Le test de l'image `desktop` exige d'abord que le compositeur signale qu'il dessine avec OpenGL ES
(`renderer=gles:softpipe` dans QEMU) : il n'a pas d'autre moteur de rendu, et le test s'en assure.
Puis il pilote le compositeur comme le ferait une personne, et relit chaque résultat depuis l'écran
([Tests](Testing-fr#vérifier-lécran)) :

1. `boot-check` lance trois clients Wayland, l'un après l'autre, de sorte que chaque fenêtre est
   centrée au-dessus de la précédente :
   - `probe-client`, en Rust, une fenêtre de 640x400 en vert eQuantic (`#80b85c`) dans un buffer wl_shm ;
   - `probe-dmabuf`, en C, une fenêtre de 480x300 en citron vert eQuantic (`#acf27f`) dans un dumb
     buffer qu'il alloue sur le périphérique d'affichage et remet via linux-dmabuf, de sorte que le
     chemin dma-buf est prouvé dans QEMU aussi ;
   - `probe-gl`, en C, une fenêtre de 320x200 effacée en bleu eQuantic (`#1f6fd1`) avec OpenGL ES via
     EGL, qui attend un clic.
2. Le compositeur signale chaque fenêtre avec le type de buffer reçu, et le test exige `buffer=shm`
   pour la première et `buffer=dmabuf` pour la deuxième.
3. Quand la fenêtre GL est à l'écran, forge prend une capture et vérifie le bureau (`#0f2540`) et les
   trois fenêtres, imbriquées. Puis il déplace le pointeur au milieu de l'écran via la tablette virtio
   de QEMU.
4. Quand le compositeur signale que le pointeur a bougé, forge vérifie la flèche blanche à cet endroit
   et la fenêtre GL à côté, et clique.
5. Le clic doit atteindre le client GL, qui affiche où il est tombé dans sa fenêtre, et `boot-check`
   déclare le démarrage propre.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:softpipe
  screen 1/6  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 2/6  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 3/6  seen
          | EQUANTICOS_GL_SHOWN renderer=softpipe linux-dmabuf=yes
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 4/6  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 5/6  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 6/6  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

Le contrôle échoue bruyamment : si on lui demande de trouver du noir sous la flèche, le même test
s'arrête à l'étape du pointeur avec `(642,406) is #ffffff, expected #000000`. Sa première version, au
jalon 5a, a détecté que la capture lisait le VGA par défaut de q35 au lieu de virtio-gpu ; les
démarrages de test avec affichage n'ont plus de VGA par défaut depuis.

## Les marqueurs du compositeur

Dans un démarrage de test (`equanticos.test=1`), le compositeur affiche une ligne par fait que le test
vérifie ; hors des tests, il n'affiche rien :

| Ligne | Quand |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | sa première image est à l'écran |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | une image montrant une nouvelle fenêtre est à l'écran |
| `EQUANTICOS_POINTER x=<x> y=<y>` | une image montrant le pointeur là où l'entrée l'a déplacé est à l'écran |

Chacune est affichée au vblank de l'image qui la montre, et non quand l'image est dessinée, de sorte
qu'une capture prise sur la ligne montre ce qu'elle dit.
