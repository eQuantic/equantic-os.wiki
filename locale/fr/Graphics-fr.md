# Graphismes

> 🌐 Cette page en : [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · **Français** · [Deutsch](Graphics-de)

Le bureau est construit de bas en haut, et chaque couche est prouvée par ce qui atteint l'écran.
Aujourd'hui eQuanticOS a son propre compositeur Wayland : il affiche les fenêtres des clients dans
des cadres qui sont les siens, dont les barres de titre les déplacent, les ferment, les agrandissent et
les restaurent, suit le pointeur et transmet les clics et les touches à la fenêtre qui est dessous,
dessine avec OpenGL ES via Mesa (llvmpipe là où aucun pilote GPU ne prend en charge l'affichage),
dessine du texte dans la police de l'interface, et dessine la barre supérieure avec l'application
active et l'horloge. Le reste du shell vient ensuite ([Roadmap](Roadmap-fr)).

## La pile

| Couche | Composant | Rôle |
|---|---|---|
| Affichage | le KMS du kernel, `virtio-gpu` dans QEMU | modes, connecteurs, les buffers à l'écran |
| Dessin | Mesa : GBM, EGL, OpenGL ES, et llvmpipe sur LLVM | buffers que l'affichage balaie, et le dessin dedans ; llvmpipe là où aucun pilote GPU ne prend en charge l'affichage |
| Entrée | evdev, libevdev, mtdev, libinput | claviers, souris, touchpads et tablettes |
| Keymaps | libxkbcommon, xkeyboard-config | codes de touches en symboles, dans toutes les dispositions |
| Seat | logind, via libseat ; le bus système de dbus-broker ; Linux-PAM | la session du compositeur sur seat0, et l'accès aux périphériques d'affichage et d'entrée |
| Compositeur | `eqos-compositor`, en Rust sur [Smithay](https://github.com/Smithay/smithay) | fenêtres et leurs cadres, pointeur, focus, le protocole Wayland |
| Clients | libwayland, l'EGL de Mesa sur Wayland | ce sur quoi reposent les clients C et EGL |
| Texte | cosmic-text, et Inter sous `/usr/share/fonts` | mise en forme, disposition et rastérisation, dans la police de l'interface |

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
- **Fenêtres.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, xdg-decoration, wl_seat, wl_data_device et
  wl_output. Une nouvelle fenêtre est centrée sur l'écran avec sa barre de titre, placée au premier plan
  et reçoit le clavier, et son client apprend qu'elle est active. Un clic place au premier plan la
  fenêtre sous le pointeur et lui donne le focus ; quand la fenêtre qui a le focus se ferme, la fenêtre
  du dessus prend le clavier.
- **Entrée.** libinput via le seat : mouvement relatif et absolu du pointeur, boutons, défilement et
  touches, avec une keymap de xkeyboard-config. Le pointeur est une flèche que le compositeur dessine
  lui-même.
- **Session.** Il tourne dans une session logind de type `wayland` sur seat0 et le VT 1. Son unit nomme
  un service PAM, `PAMName=eqos-compositor`, donc systemd exécute cette pile avant de le démarrer, et le
  `pam_systemd` de Linux-PAM enregistre la session ; libseat prend ensuite les périphériques d'affichage
  et d'entrée auprès de logind, via le bus système que fait tourner dbus-broker. libseat est construit
  avec le seul backend logind, de sorte qu'un compositeur qui n'obtient pas de session échoue au
  démarrage au lieu d'ouvrir les périphériques lui-même.

Il tourne comme `eqos-compositor.service`, une unit `Type=notify` : systemd la considère démarrée une
fois sa première image à l'écran, donc un démarrage qui atteint `running` a un bureau. Les clients le
trouvent dans `/run/user/0/wayland-0`, le répertoire d'exécution (runtime directory) de sa session.

Mesa est construit avec llvmpipe, son moteur de rendu logiciel : il compile les shaders en code propre
au CPU avec LLVM (construit à partir des sources, la seule cible X86, une seule `libLLVM` partagée) et
répartit le dessin sur tous les cœurs. Sur un affichage qu'aucun pilote GPU ne prend en charge, le
virtio-gpu de QEMU par exemple, GBM se rabat sur `kms_swrast`, qui dessine avec llvmpipe dans des dumb
buffers : le compositeur exécute dans chaque test le même chemin OpenGL ES que sur un GPU. Les pilotes
GPU (radeonsi en premier) viennent avec le vrai matériel.

Une image est dessinée avant d'être montrée. Quand l'affichage peut prendre la fence de l'image
(`IN_FENCE_FD`), le kernel l'attend ; quand il ne le peut pas, comme avec virtio-gpu, le compositeur
attend lui-même l'image avant de la confier à KMS, comme le demande `needs_sync()` de Smithay. llvmpipe
dessine dans des threads, et sans cette attente une fenêtre dessinée en dernier atteignait l'écran
comme ce qu'il y avait dessous. Le pointeur est dessiné dans l'image plutôt que sur un plan de curseur, parce que la capture
d'écran de QEMU ne montre pas le plan de curseur de virtio-gpu, et qu'un test qui ne peut pas voir le
pointeur ne peut pas le prouver.

## Texte

Le compositeur dessine du texte avec [cosmic-text](https://github.com/pop-os/cosmic-text), en Rust :
rustybuzz met une chaîne en forme, fontdb trouve les polices sous `/usr/share/fonts`, et swash
rastérise les glyphes. Le bureau COSMIC dessine son texte avec lui, sur la même base Smithay.
FreeType, HarfBuzz et fontconfig, que GTK et Qt utilisent, viennent avec le premier toolkit client.

L'image du bureau livre Inter (la recette `font-inter`), la police que le design system eQuantic Glass
nomme pour l'interface, dans ses TrueType statiques Regular, Medium, SemiBold et Bold. JetBrains Mono,
la police à chasse fixe du design, vient avec le premier texte à chasse fixe.

Le premier texte du compositeur est une étiquette, « eQuanticOS » en Inter SemiBold à 20 px, à 24 px
des bords gauche et bas du bureau, derrière toutes les fenêtres. Elle est rastérisée une fois, dans une
image que le moteur de rendu dessine comme le pointeur. Un système sans aucune police a quand même son
bureau : rien n'est dessiné là où serait l'étiquette, et le compositeur le dit.

## Cadres de fenêtre

Une fenêtre dont le client le demande reçoit le cadre du système, tel que le canvas de design le
dessine (les planches 02 et 03 d'eQuantic Glass). Un client le demande via le protocole xdg-decoration,
et le compositeur préfère dessiner le cadre ; un client qui ne le demande jamais dessine le sien, comme
le dit le protocole, de sorte qu'un toolkit qui dessine sa propre barre de titre n'en a jamais deux.

Le cadre est la barre de titre compacte :

- 32 px de haut au-dessus du contenu de la fenêtre, ses coins supérieurs arrondis à 12, et un bord de
  1 px autour de la fenêtre, blanc à 16 %, qui suit les coins inférieurs arrondis de la fenêtre ;
- le titre en Inter 13/600, centré sur la fenêtre et coupé par des points de suspension quand il ne
  tient pas ;
- à gauche, fermer, réduire et agrandir : des carrés de 14 px avec r 4, espacés de 24 px, chacun avec
  une cible de 24 × 24. Ils sont rouge, ambre et vert sur la fenêtre active, neutres sur les autres, où
  le titre s'estompe de moitié et la barre à 70 %. Leurs glyphes s'affichent tant que le pointeur est
  dessus.

Ce que fait la barre :

- la faire glisser déplace la fenêtre, dont la barre ne quitte jamais le haut de l'écran ;
- un double-clic agrandit la fenêtre ou la restaure ;
- fermer demande au client de se fermer (`xdg_toplevel.close`) ;
- agrandir demande au client de remplir la zone de travail, entre la barre supérieure et le dock, et
  un second appui restaure la taille et la place qu'avait la fenêtre. La fenêtre ne bouge que lorsque
  le client adopte le nouvel état, de sorte que l'écran ne la montre jamais à mi-chemin ;
- réduire retire la fenêtre de l'écran, vers la tuile de son application dans [le dock](#le-dock), où
  un clic la ramène ;
- un appui atténue un contrôle, qui agit quand on le relâche au-dessus de lui ; s'en éloigner avant de
  relâcher l'annule.

La barre est une image dessinée sur le CPU par `desktop/chrome` (la crate `eqos-chrome`) : des formes
peintes par couverture, de sorte que les bords sont lissés (antialiasing), et le titre via le même code
de texte que l'étiquette. Elle n'est redessinée que lorsque ce qu'elle montre change, et les tests de la
crate lisent ses pixels sur la machine de build.

### Coins et ombres

Une fenêtre avec cadre a une seule forme : sa barre, son contenu et son bord ensemble, avec des coins
de 12 px tout autour, le rayon de la barre compacte. Le compositeur dessine le reste de cette forme
avec des shaders, via ce que Smithay offre pour dessiner soi-même (`desktop/compositor/src/shape.rs`) :

- **les coins inférieurs** : les surfaces du client sont dessinées via un shader de texture mis à la
  place de celui de Smithay par défaut, qui les découpe à la forme à l'intérieur du bord, 11 px, de
  sorte que le contenu, le bord et l'extérieur partagent les centres de leurs coins. La découpe est
  calculée dans les pixels propres du cadre, de sorte qu'elle découpe chaque surface de la fenêtre de
  la même façon ; les popups d'une fenêtre ne sont jamais découpés ;
- **le bord** sous la barre est un anneau entre la forme et la forme en retrait de 1 px, de sorte
  qu'il suit la courbe ;
- **l'ombre** est l'élévation du design : e2, `0 40 90` noir à 55 %, sur la fenêtre active, et e1,
  `0 18 40` noir à 35 %, sur les autres. C'est la forme de la fenêtre floutée par une gaussienne de la
  moitié du rayon de flou, comme CSS lit un box-shadow, et visible seulement hors de la forme, de
  sorte que la barre translucide laisse voir le bureau à travers elle.

Une fenêtre agrandie rejoint les bords de l'écran : coins carrés, pas de découpe, pas d'ombre. Le
pointeur n'atteint une fenêtre que sur sa forme ou ses poignées (ci-dessous) ; un coin découpé se
trouve à l'intérieur de la poignée de son coin.

Le shader de l'ombre prend le flou du rectangle à coins carrés sous forme close, un produit de deux
fonctions d'erreur, et soustrait ce que les coins retranchent sur quatre lignes échantillonnées dans
chaque bande de coins. Le même modèle tourne sur le CPU dans `eqos-chrome`, dont les tests le
confrontent aux mathématiques, et le test du bureau lit les pixels du shader aux valeurs que donne ce
modèle.

### Redimensionnement

Une fenêtre avec cadre se redimensionne par ses poignées, telles que la planche 10 du canvas de design
les dessine :

- chaque côté a une bande de 8 px, 6 px hors du cadre et 2 px à l'intérieur, de sorte qu'une fenêtre
  contre le bord de l'écran peut quand même être redimensionnée ; chaque coin a un L de 16 px le long
  des deux côtés, qui l'emporte là où les côtés se rejoignent. Une poignée appartient à la fenêtre
  qu'elle encadre, au-dessus de ce qui se trouve sous elle, et une fenêtre agrandie n'en a aucune ;
- au-dessus d'une poignée, le pointeur est une flèche à double pointe, ↔ ou ↕ sur un côté et une
  diagonale à un coin, et la poignée s'allume en une ligne accent-300 de 2 px le long du cadre, qui
  suit ses coins arrondis ;
- un glissement donne à la fenêtre la taille que lui donne le pointeur : le compositeur configure le
  client avec l'état `resizing` de xdg-shell, une fois par lot d'entrées plutôt qu'à chaque
  mouvement, et garde les côtés non glissés là où ils étaient à mesure que le client valide (commit)
  chaque taille. Une fenêtre reste entre le minimum et le maximum de son client et jamais plus petite
  que 160x80, la place des contrôles de sa barre, et glisser son haut ne met jamais sa barre sous la
  barre supérieure. Un client qui dessine son propre cadre peut lancer le même glissement
  (`xdg_toplevel.resize`).

Le compositeur signale la nouvelle géométrie une fois le glissement terminé
(`EQUANTICOS_WINDOW_RESIZED`).

### Ancrage

Une fenêtre glissée par sa barre s'ancre aux bords de l'écran, comme la planche 10 le dessine. C'est le
pointeur qui décide, pas la fenêtre :

- au bord du haut (dans la barre supérieure, ou jusqu'à 2 px sous elle), la fenêtre s'agrandit ;
- au bord gauche ou droit (jusqu'à 2 px), elle remplit cette moitié de la zone de travail ;
- sur un côté, à moins de 72 px du haut ou du bas de la zone de travail, elle remplit ce quart.

Une cible s'arme dès que le pointeur y est resté 150 ms, de sorte qu'un glissement rapide qui passe
par un bord n'ancre jamais la fenêtre par accident. Un contour de verre la montre alors sous la
fenêtre glissée : la cible en retrait de 6 px, des coins de 14, accent-300 à 14 % dans un bord de 2 px
à 80 %. Relâcher ancre la fenêtre ; quitter d'abord la cible, ou relâcher avant qu'elle soit armée, ne
l'ancre pas. L'ancrage configure le client avec la taille de la cible et les états `tiled` de
xdg-shell des côtés de la zone de travail qu'elle touche, comme Mutter l'indique à une fenêtre ancrée
seule, et déplace la fenêtre là quand le client valide cette taille. Les moitiés et les quarts pavent
exactement la zone de travail.

Une fenêtre ancrée ou agrandie glissée de 3 px par sa barre reprend la taille qu'elle avait avant, et
une fois que son client l'a validée, elle passe sous le pointeur, le point de sa barre que tenait le
pointeur gardé en proportion, comme le font GNOME, KWin et COSMIC. Une fenêtre ancrée redimensionnée
par ses poignées flotte à sa nouvelle taille.

Tant qu'aucune cible n'est sous le pointeur, les côtés de la fenêtre glissée sont attirés sur les
lignes proches d'eux, les bords magnétiques de la planche : chaque côté de son cadre à moins de 8 px
d'une ligne s'y pose. Les lignes sont les côtés de la zone de travail et les côtés de toute autre
fenêtre qui n'est pas agrandie et se trouve à sa hauteur (qui la chevauche, ou en est à moins de
40 px dans le sens transversal), d'abord à l'horizontale, puis à la verticale, le plus proche des
deux côtés d'une fenêtre l'emportant. La ligne qu'un côté a prise s'affiche comme un repère tant que
dure le glissement : 1 px d'accent-300 avec une lueur de 6 px, sur le pixel le plus extérieur du
côté lui-même, d'un bout à l'autre de la zone de travail, au-dessus de toutes les fenêtres et sous
la barre supérieure et le dock. C'est une attraction, comme celles de KWin et de COSMIC, plutôt
qu'une résistance comme celle de GNOME, qui n'arrête un côté qu'au moment où il dépasse un bord ; et
aucun d'eux ne dessine de repère. Avec Alt maintenu, la fenêtre glissée n'est ni attirée ni ancrée.

### Assistant d'ancrage et bords partagés

Une fois qu'une fenêtre glissée sur une moitié s'y affiche, l'assistant d'ancrage (snap assist)
propose les autres fenêtres pour la moitié restée libre, comme la planche 10 le dessine. La moitié
libre s'assombrit, #0b1020 à 35 %, et une carte de verre en son milieu affiche « Fill the other
side », une pastille par autre fenêtre, celle du premier plan d'abord, avec le nom de son
application et la couleur de sa tuile dans le dock, et « Not now ». Relâcher sur une pastille ancre
cette fenêtre sur la moitié libre et la fait passer devant. Un nom est coupé au-delà de 320 px,
comme l'étiquette du dock, et la carte ne propose que les fenêtres du premier plan qui tiennent dans
la moitié, 14 dans la zone de travail. « Not now », Échap, un appui n'importe où hors de la carte,
un nouveau glissement ou redimensionnement, ou la fenêtre ancrée qui quitte sa moitié ou se ferme :
chacun d'eux ferme la carte. Sans autre fenêtre, ou avec une fenêtre déjà ancrée sur l'autre moitié
ou sur l'un de ses quarts, aucune carte ne s'ouvre. macOS propose le côté libre de la même façon
dans Split View, en plein écran, et Windows et le Tiling Assistant d'Ubuntu le font sur le bureau,
ce dernier avec un sélecteur d'applications ; GNOME, KWin et COSMIC ne proposent rien. Un quart
laisse libre un L de trois quarts, pas un seul rectangle, donc seule une moitié ouvre la carte.

Un côté que deux fenêtres partagent redimensionne les deux, comme le fait le séparateur de Split
View sous macOS. Quand un côté d'une fenêtre est glissé et que le côté opposé d'une autre fenêtre le
rejoint, à 2 px près (les bords de 1 px des cadres) sur plus de 40 px, l'autre côté suit celui qui
est glissé, et la ligne s'arrête là où l'une ou l'autre fenêtre atteint sa taille minimale, comme le
font le tile match de Mutter et les tiles de KWin. Cela vaut pour deux fenêtres quelconques dont les
côtés se rejoignent, pas seulement pour des fenêtres ancrées : les bords magnétiques alignent les
fenêtres, et un bord partagé est ce à quoi sert de les aligner. Les deux fenêtres flottent ensuite à
leurs nouvelles tailles, comme le fait une fenêtre ancrée redimensionnée ; Split View, Mutter, KWin
et Windows gardent la paire ensemble à la nouvelle proportion.

### Le menu de la fenêtre

Poser le pointeur 400 ms sur le contrôle d'agrandissement d'une fenêtre, le vert, ouvre le menu de la
fenêtre sous lui, comme macOS le propose depuis le même bouton depuis Sequoia, et Windows 11 depuis
son propre bouton d'agrandissement. La planche 20 le dessine : 308 px de verre Thick, sa propre
couleur à 82 %, avec son ombre. Dans l'ordre :

- **Return to previous size**, en premier, une fois la fenêtre ancrée ou agrandie.
- **Move & resize** : les moitiés gauche, droite, du haut et du bas.
- **Fill & arrange** : remplir l'écran, côte à côte, trois et quatre. Une disposition place la
  fenêtre et les fenêtres juste derrière elle, dans leur ordre d'empilement, comme macOS place ses
  « fenêtres suivantes » ; une tuile est estompée tant qu'il n'y a pas assez de fenêtres derrière.
- **Move to display**, estompé tant qu'il n'y a qu'un seul écran, ce que dit le pied.
- **Centre** : la fenêtre au milieu de la zone de travail, à sa taille, ou à la taille à laquelle
  elle revient.

Sur un choix, chaque fenêtre qu'il place est entourée d'un contour là où elle arrivera, 4 px vers
l'intérieur : sa propre fenêtre en accent, les autres en tirets et nommées. Le pied nomme le choix
et ses touches. Un clic agit au relâchement sur le même choix, et la fenêtre garde le clavier. Un
clic rapide sur le contrôle agrandit toujours : un appui met fin à l'attente. Le menu reste 300 ms
après que le pointeur l'a quitté, lui et le contrôle, et Échap, un appui hors du menu, ou sa fenêtre
glissée, redimensionnée, réduite ou fermée le ferment.

Les touches font la même chose sans le menu, sur la fenêtre qui a le clavier, et la fenêtre ne les
voit jamais :

| Touches | Ce qu'elles font |
|---|---|
| Super ← / Super → | la moitié gauche / droite |
| Super Alt ↑ / Super Alt ↓ | la moitié du haut / du bas |
| Super ↑ | remplir l'écran |
| Super ↓ | revenir à la taille précédente |
| Super Alt 2 / 3 / 4 | côte à côte / trois / quatre |
| Super C | centrer |
| Super Z | ouvrir le menu de la fenêtre |

Super est la touche que les utilisateurs de Windows et de GNOME utilisent déjà pour les moitiés ;
macOS utilise Fn ou Globe avec Control, et C pour centrer, ce qu'eQuanticOS garde. Le plein écran,
« Keep above other windows », le parcours du menu au clavier, l'appui long pour le tactile et le menu
des fenêtres qui dessinent leur propre cadre viendront plus tard.

## La barre supérieure

Le compositeur dessine la barre supérieure du canvas de design (la planche 07), haute de 28 px sur
toute la largeur du haut de l'écran, au-dessus de toutes les fenêtres. Elle est dessinée dans le
compositeur, comme GNOME Shell dessine la sienne, plutôt que par un client séparé via layer-shell
comme le font KDE Plasma et COSMIC : le verre de la barre a besoin de ce que seul le compositeur
voit, ce qu'il y a dessous.

- **Le symbole eQuantic**, de 22 px dans le coin gauche de la barre, là où s'ouvrira le menu système.
  Il est dessiné à partir du propre SVG du canvas de design : `eqos-chrome` lit les données de tracé
  qu'il utilise (`M`, `L`, `C`, `Z` absolus) et les remplit par couverture, et un test garde la copie
  de `desktop/chrome/assets/` identique au fichier du canvas.
- **Le nom de l'application active**, en Inter 13/600 : le `Name` de l'entrée de bureau (desktop
  entry) de l'app_id de la fenêtre qui a le focus (`/usr/share/applications/<app_id>.desktop`), ou à
  défaut le titre de la fenêtre. GNOME a retiré le nom de l'application de sa barre ; eQuanticOS le
  garde, comme macOS, parce que les menus de l'application viendront se placer à côté.
- **L'horloge** à droite, `Sun 13 Dec 14:32` dans le fuseau horaire du système, avec les chiffres
  tabulaires d'Inter pour qu'elle ne tremble jamais. Un `timerfd` sur l'horloge murale (wall clock),
  armé pour la prochaine minute entière, réveille le compositeur quand la minute change et quand
  l'horloge est réglée, comme le fait l'horloge murale de GNOME.

La barre réserve sa hauteur : les nouvelles fenêtres sont centrées dans la zone de travail en dessous,
agrandir remplit cette zone, et la barre propre d'une fenêtre ne peut pas être glissée sous elle.
La barre est en verre Regular (voir [Le verre](#le-verre)). Un clic sur la barre laisse le clavier
là où il est.

## Le dock

Le compositeur dessine le dock du canvas de design (la planche 07) le long du bas de l'écran,
au-dessus de toutes les fenêtres, pour la même raison qu'il dessine la barre supérieure : aucun
protocole en amont ne permet à un client à la fois de lister les fenêtres et d'agir sur elles, et le
verre a besoin de ce que seul le compositeur voit.

- **La barre** : 72 px de haut avec des coins de 24, centrée à 14 px au-dessus du bord inférieur, en
  verre Thin dans un bord de 1 px blanc à 18 %, comme son étiquette. Sans application ouverte, elle
  n'est pas dessinée.
- **Les tuiles** : une par application ouverte, les fenêtres regroupées par app_id, dans l'ordre où
  les applications se sont ouvertes, de sorte qu'une tuile ne bouge jamais sous une main qui va la
  chercher. Une tuile fait 52 px avec des coins de 14, à 10 px des extrémités du dock et de la
  suivante. Aucune application ne livre encore d'icône, donc une tuile montre la première lettre du
  nom de l'application (le `Name` de son entrée de bureau, ou le titre de sa fenêtre, comme la barre
  supérieure la nomme) sur l'une des couleurs de tuile de la planche, choisie d'après l'app_id. Une
  fenêtre qui ne nomme aucune application reçoit sa propre tuile, et une application s'en va quand sa
  dernière fenêtre se ferme.
- **Le point d'exécution** : 4 px, à 8 px sous la tuile, un par application, quel que soit son nombre
  de fenêtres.
- **Le pointeur** : la tuile sous lui s'élève de 6 px et son nom s'affiche au-dessus dans une
  étiquette. Un appui comprime la tuile ; un relâchement au-dessus d'elle fait passer au premier plan
  la fenêtre de devant de l'application et lui donne le clavier : sa fenêtre la plus haute dans la
  pile ou, quand toutes sont réduites, la dernière réduite, ramenée d'abord. Un clic ne réduit jamais,
  pas plus que le dash de GNOME : réduire a son propre contrôle.

Une fenêtre réduite quitte l'écran et garde sa place. Le clavier va à la fenêtre alors au sommet, et
la fenêtre réduite ne reçoit aucun rappel d'image (frame callback) jusqu'à son retour, ce sur quoi
xdg-shell demande à un client de régler son rythme. Un client peut réduire sa propre fenêtre
(`xdg_toplevel.set_minimized`), et le compositeur annonce désormais ce qu'il fait, agrandir et
réduire, dans `wm_capabilities`.

Le dock réserve sa place : 14 px sous lui, ses 72 px, et 14 px au-dessus, là où s'arrête une fenêtre
agrandie (la planche 09). La zone de travail est l'écran moins la barre supérieure et cette réserve,
et elle tient que le dock ait des tuiles ou non, de sorte qu'aucune fenêtre ne bouge quand la première
application s'ouvre. Les fenêtres peuvent toujours être glissées sur la bande du dock, et le dock reste
au-dessus d'elles.

## Le verre

Les contrôles du shell reposent sur du verre, comme Apple met Liquid Glass sur les contrôles et la
navigation et jamais sur le contenu : la barre supérieure, le dock et son étiquette, et la carte de
l'assistant d'ancrage. Ce qu'il y a derrière chacun est flouté et saturé, et le dessin de la surface
passe par-dessus avec son remplissage, son bord de 1 px là où elle en a un, et son liseré, un reflet
de 1 px le long du haut à l'intérieur du bord et une ombre le long du bas. Apple ne donne pas de
chiffres pour ses matériaux, donc ce sont ceux du design system qui sont repris (Foundations,
« Glass materials ») :

| Matériau | Où | Flou | Saturation | Remplissage | Liseré |
|---|---|---|---|---|---|
| Thin | le dock et son étiquette | 20 | 160 % | blanc à 8 % | blanc à 28 % en haut |
| Regular | la barre supérieure | 28 | 180 % | blanc à 12 % | blanc à 32 % en haut, ink à 18 % en bas |

La carte de l'assistant d'ancrage garde le dessin propre de la planche 10 : le flou, la saturation
et le liseré de Regular sous la couleur de la carte à 85 %.

Comment il est dessiné :

- **L'arrière-plan, redessiné hors écran.** Smithay 0.7 ne donne à un élément aucun moyen de lire ce
  qui a été dessiné derrière lui, et une copie de l'image lirait des pixels que le damage tracker n'a
  pas repeints, dont ceux du verre lui-même. Donc, avant chaque image, les éléments derrière une
  surface sont dessinés dans une texture de sa région (la surface et trois écarts types de son flou
  autour d'elle) par un damage tracker qui lui est propre.
- **Flouté seulement quand quelque chose a changé.** Ce tracker indique quand quoi que ce soit a
  changé derrière la surface ; c'est seulement alors que l'arrière-plan est de nouveau flouté et que
  le verre de la surface est redessiné.
- **Une gaussienne, comme l'est le `blur()` de CSS.** L'arrière-plan est divisé par deux trois fois,
  chaque division étant une moyenne 2x2, flouté au huitième de sa taille par une gaussienne en deux
  passes, et redessiné en pleine taille. La gaussienne n'ajoute que la variance que les divisions et
  le retour en pleine taille n'apportent pas, comme le `ClutterBlur` de GNOME réduit avant de
  flouter. KWin, Hyprland et COSMIC utilisent plutôt le dual Kawase.
- **Saturé, puis découpé.** Le retour en pleine taille sature comme le fait le `saturate()` de CSS
  et découpe selon la forme arrondie de la surface ; le remplissage et le liseré sont dans le dessin
  de la surface, que dessine `eqos-chrome`.

Là où les shaders du verre ne compilent pas, les surfaces prennent la couleur de repli unie du
design, `#232838`, avec le même bord et le même liseré, et `EQUANTICOS_COMPOSITOR_READY` se termine
par `glass=solid` au lieu de `glass=blur`.

### Teinte adaptative

La teinte des barres suit ce qu'il y a derrière elles, comme Apple adapte le verre des petits
éléments tels que les barres d'outils : leur texte et leurs symboles s'assombrissent sur un contenu
clair et s'éclaircissent sur un contenu sombre. Pour la barre supérieure, le dock et son étiquette :

- **La lecture.** Une fois que l'arrière-plan d'une barre a changé, et au plus quatre fois par
  seconde (les 4 Hz de la planche 07), le compositeur relit depuis le GPU l'arrière-plan flouté sous
  elle, au huitième de sa taille, et le mesure tel que le verre le montre, saturé : sa luminance
  relative moyenne, et son pixel le plus sombre et son pixel le plus clair.
- **L'encre.** Claire (`#EEF1F8`) ou sombre (`#0E1324`) : sombre là où la luminance moyenne dépasse
  0,178, là où les deux encres contrastent autant l'une que l'autre avec ce qu'il y a derrière, avec
  une hystérésis de 0,1 autour de cette valeur pour que l'encre ne scintille jamais.
- **Juste assez de teinte.** Le remplissage est le moindre qui garde l'encre à 4,5 : 1 sur le pire
  pixel : sous une encre sombre, du blanc, au moins celui des barres claires de la planche 07 (45 %
  sur la barre supérieure, 40 % sur le dock) ; sous une encre claire, le blanc propre au matériau,
  ou ink-950 là où ce qu'il y a derrière est trop clair pour le blanc.
- **Ce qui suit l'encre.** Le texte de la barre supérieure et son symbole eQuantic, en couleur sous
  une encre sombre (la version du logo du canvas pour les fonds clairs), les points d'exécution du
  dock, le texte de l'étiquette et, sous une encre sombre, le bord (blanc à 70 %) et l'ombre
  (ink à 6 %) de la barre claire de la planche 07.

La carte de l'assistant d'ancrage garde l'encre claire : sa propre couleur à 85 % la maintient à
8,7 : 1 même sur du blanc. La lumière qui suit le pointeur, la réfraction sur les bords et le réglage
Reduce transparency viendront plus tard.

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
via llvmpipe (`renderer=gles:llvmpipe` dans QEMU) : il n'a pas d'autre moteur de rendu, et le test s'en
assure. Le client GL doit aussi avoir dessiné avec llvmpipe : `boot-check` signale son renderer à la fin de la
dernière ligne du démarrage (`gl=llvmpipe`), et le test l'exige là. Puis il pilote le compositeur comme le ferait une personne, et relit chaque résultat depuis l'écran
([Tests](Testing-fr#vérifier-lécran)) :

1. Le compositeur signale l'étiquette et la famille que le système de polices a choisie pour elle, et
   le test exige `font=Inter`, puis compare la région de l'étiquette à l'écran avec une image de
   référence, `images/desktop/golden/label.ppm`, pixel par pixel : une autre chaîne, taille, graisse
   ou police fait échouer.
2. `boot-check` lance trois clients Wayland, l'un après l'autre, de sorte que chaque fenêtre est
   centrée au-dessus de la précédente, et chacun demande le cadre du compositeur :
   - `probe-client`, en Rust, une fenêtre de 640x400 en vert eQuantic (`#80b85c`) dans un buffer wl_shm ;
   - `probe-dmabuf`, en C, une fenêtre de 480x300 en citron vert eQuantic (`#acf27f`) dans un dumb
     buffer qu'il alloue sur le périphérique d'affichage et remet via linux-dmabuf, de sorte que le
     chemin dma-buf est prouvé dans QEMU aussi. Il dessine un nouveau buffer à chaque taille que le
     compositeur demande (`EQUANTICOS_DMABUF_RESIZED size=<w>x<h>`) ;
   - `probe-gl`, en C, une fenêtre de 320x200 effacée en bleu eQuantic (`#1f6fd1`) avec OpenGL ES via
     EGL, qui attend un clic.
3. Le compositeur signale chaque fenêtre avec le type de buffer reçu et `decoration=server`, et le
   test exige `buffer=shm` pour la première et `buffer=dmabuf` pour la deuxième. Le client GL signale
   le moteur de rendu avec lequel il a dessiné, sa config EGL (`alpha`, et `visual`, le format des
   buffers que reçoit le compositeur) et le pixel qu'il a relu de ce qu'il a dessiné (`drawn`) : quand
   l'écran n'est pas d'accord, cette ligne dit quel côté a tort.
4. Quand la fenêtre GL est à l'écran, forge prend une capture et vérifie le bureau (`#0f2540`), le
   verre de la barre supérieure par-dessus (`#1f416c` : le bleu du bureau saturé à 180 % sous du
   blanc à 12 %) et les trois fenêtres, imbriquées, et compare trois barres à des images de
   référence : celle de la fenêtre logicielle, inactive (`bar-inactive.ppm`), celle de la
   fenêtre GL, active (`bar-active.ppm`), et la partie gauche de la barre supérieure, qui nomme le
   client GL `GL Probe` d'après l'entrée de bureau que livre `probe-gl` (`top-bar.ppm`). À côté de la
   fenêtre logicielle, qui n'est pas active, il lit le bureau assombri par l'ombre e1, à la valeur que
   donne le modèle de l'ombre dans `eqos-chrome`.
5. Le dock contient les trois applications, `Software Probe, DMA-BUF Probe, GL Probe`, nommées par les
   entrées de bureau que livrent les probes. Le test le compare à une image de référence
   (`dock.ppm`), lit son verre sur le bureau (`#183860`) et le point d'exécution sous chaque tuile.
   Il pose le pointeur sur la tuile du milieu, qui s'élève avec son étiquette (`dock-hover.ppm`), et
   clique : la fenêtre dma-buf passe devant la fenêtre GL et la barre supérieure la nomme. Un clic sur
   la tuile de l'application GL ramène la fenêtre GL devant.
6. Il fait glisser la fenêtre GL par sa barre via la tablette virtio de QEMU, et quand le compositeur
   signale le déplacement, trouve la fenêtre GL à sa nouvelle place et la fenêtre du dessous là où
   elle était.
7. Il déplace le pointeur sur la fenêtre GL, y vérifie la flèche blanche, et clique. Le clic doit
   atteindre le client GL, qui affiche où il est tombé dans sa fenêtre et se termine.
8. Il fait glisser la fenêtre dma-buf jusqu'au bord gauche, lit l'aperçu et relâche : la fenêtre
   remplit la moitié gauche, la moitié droite s'assombrit, et la carte de l'assistant d'ancrage
   propose `Software Probe`, comparée à une image de référence (`snap-assist.ppm`). Échap ferme la
   carte. Ancrée de nouveau, la fenêtre l'ouvre de nouveau, et un clic sur la pastille remplit la
   moitié droite avec la fenêtre logicielle. Ressortie par glissement puis ramenée au bord droit, la
   fenêtre logicielle s'y ancre de nouveau sans carte, puisque la moitié gauche est occupée. Le test
   fait glisser le côté gauche de la fenêtre logicielle, que le côté droit de la fenêtre dma-buf
   rejoint en x=640, de 100 px vers la droite : la fenêtre dma-buf s'élargit avec lui jusqu'à 740 de
   large, ce que le test lit au-delà de x=640 sous l'ombre de la fenêtre logicielle. Puis le côté
   revient.
9. Il clique sur le contrôle de fermeture de la fenêtre dma-buf. Le client reçoit la fermeture et se
   termine. La fenêtre logicielle est ramenée à 640x400 en `320,180` par son côté bas et sa barre.
10. Il pose le pointeur juste hors du côté droit de la fenêtre logicielle : le côté s'allume en
    accent-300 et le pointeur est ↔. Il fait glisser le côté de 100 px vers l'extérieur, et la
    fenêtre fait 740x400 avec son côté gauche là où il était, puis le ramène ; puis le coin
    supérieur gauche de (-50, -30), et la fenêtre fait 690x430 en 270,150, ses côtés droit et bas là
    où ils étaient, puis le ramène.
11. Il fait glisser la fenêtre logicielle par sa barre jusqu'au bord gauche et y garde le bouton
    appuyé : après 150 ms, l'aperçu de la moitié gauche s'affiche, et le test lit son bord, son
    remplissage et l'autre moitié unie. Au relâchement, la fenêtre remplit la moitié gauche en
    `0,60,640x640`. Quand il la fait glisser hors de la moitié jusqu'au bord droit près du haut et l'y
    maintient, l'aperçu du quart supérieur droit s'affiche ; au relâchement, la fenêtre remplit le
    quart en `640,60,640x304`. Glissée hors du quart depuis le milieu de sa barre jusqu'à (640, 164),
    elle revient à sa propre taille, le milieu de sa barre sous le pointeur, en `320,180`, là où elle
    était.
12. Il fait glisser la fenêtre à 5 px du côté gauche de la zone de travail et l'y maintient : son
    côté est attiré sur celui de la zone de travail, et le repère s'affiche le long du côté, où le
    test le lit sous la fenêtre et sous la barre supérieure. Au relâchement, la fenêtre est en
    `1,180`, contre le côté. Alt est enfoncé, et une fois que le compositeur le signale
    (`EQUANTICOS_MODIFIERS alt=down`), la fenêtre est ramenée de 4 px vers la droite par
    glissement : elle reste en `5,180`, là où le pointeur l'a laissée. Alt est relâché, et la
    fenêtre est replacée par glissement en `320,180`. Puis elle est déplacée par glissement de 500 px
    vers le bas, son vert sous le dock : le dock le lit et passe à une encre sombre sur du blanc à
    40 % (`EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40`), ce que le test compare à une
    image de référence (`dock-tint.ppm`), et la fenêtre remonte.
13. Il pose le pointeur sur le contrôle d'agrandissement de la fenêtre logicielle : le menu de la
    fenêtre s'ouvre sous lui, ce que le test compare à une image de référence (`window-menu.ppm`).
    Sur la tuile de la moitié gauche, la moitié gauche de la zone de travail est entourée d'un
    contour en accent, lu sur ses deux côtés, et un clic y ancre la fenêtre. Poser le pointeur sur le
    contrôle de la fenêtre ancrée ouvre le menu avec « Return to previous size » en premier, et un
    clic dessus ramène la fenêtre en `320,180`. Puis Super est enfoncé, et une fois que le
    compositeur le signale (`logo=down`), ← ancre la fenêtre à gauche et ↓ la ramène.
14. Il clique sur le contrôle de réduction de la fenêtre logicielle : le bureau est uni là où était la
    fenêtre, et le dock garde la tuile de son application, la seule (`dock-minimised.ppm`). Un clic sur
    la tuile ramène la fenêtre là où elle était.
15. Il clique sur le contrôle d'agrandissement de la fenêtre : le client se redessine en 1280x640, et
    l'écran est vert depuis le dessous de la barre supérieure et de celle de la fenêtre jusqu'à 14 px
    au-dessus du dock, jusqu'à ses coins carrés, avec son bord en dessous. Le verre du dock floute le
    vert de la fenêtre dans sa partie haute, ce que le test compare à une image de référence
    (`dock-glass.ppm`). À son bord droit, le pointeur reste la flèche : une fenêtre agrandie n'a pas
    de poignées. Un double-clic sur la barre de la fenêtre la restaure en 640x400 à sa place.
16. Restaurée et seule, la fenêtre est active : le test lit ses coins découpés, en haut et en bas, le
    contenu à l'intérieur de la courbe, l'ombre e2 à côté et en dessous d'elle et aucune sous la
    barre, le tout aux valeurs du modèle, et compare son coin inférieur gauche, bord et ombre compris,
    à une image de référence (`corner.ppm`).
17. `boot-check` relit la session du compositeur depuis logind
    (`seat=seat0 vt=1 type=wayland session-state=active`), vérifie que le bus utilisateur de la
    session répond et que l'horloge de la barre supérieure est à l'heure du système
    (`clock=system`), et signale ce que les clients ont reçu, `close=received` et
    `maximise=restored` (une fois que le compositeur a aussi montré la fenêtre restaurée), et déclare
    le démarrage propre.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1 glass=blur
  screen 1/58  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/58  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps=""
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,180,640x400 buffer=shm decoration=server
  screen 3/58  pointer to 0.05,0.5
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,230,480x300 buffer=dmabuf decoration=server
  screen 4/58  seen
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,280,320x200 buffer=shm decoration=server
  screen 5/58  1280x800, 9 pixels as expected (...), 642x32 at 319,148 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 6/58  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe, GL Probe"
  screen 7/58  1280x800, 4 pixels as expected (...), 196x72 at 542,714 as images/desktop/golden/dock.ppm, pointer to 0.5,0.98
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
  screen 8/58  196x110 at 542,672 as images/desktop/golden/dock-hover.ppm, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
  screen 9/58  1280x800, 1 pixels as expected (...), pointer to 0.5484375,0.9375, left click
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 10/58  1280x800, 1 pixels as expected (...), pointer to 0.05,0.5
  screen 11/58  322x32 at 479,248 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.33, drag to 0.75,0.455
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,380,320x200
  screen 12/58  1280x800, 3 pixels as expected (...), pointer to 0.65,0.5875
  screen 13/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 14/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.2675, drag to 0,0.4, held
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 15/58  1280x800, 1 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
  screen 16/58  1280x800, 2 pixels as expected (...)
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 17/58  1280x800, 1 pixels as expected (...), 200x150 at 860,290 as images/desktop/golden/snap-assist.ppm, esc down
          | EQUANTICOS_SNAP_ASSIST closed
  screen 18/58  1280x800, 1 pixels as expected (...), pointer to 0.25,0.055, esc up, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 19/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 20/58  pointer to 0.7265625,0.44625, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_SNAP_ASSIST closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 21/58  1280x800, 3 pixels as expected (...), pointer to 0.75,0.055, drag to 0.9999,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=right geometry=640,28,640x672
  screen 22/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 23/58  1280x800, 2 pixels as expected (...), pointer to 0.49921875,0.5, drag to 0.57734375,0.5
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=640,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,740x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=740,60,540x640
  screen 24/58  1280x800, 3 pixels as expected (...), pointer to 0.57734375,0.5, drag to 0.49921875,0.5
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x640
  screen 25/58  1280x800, 2 pixels as expected (...), pointer to 0.01484375,0.055, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 26/58  pointer to 0.78125,0.8775, drag to 0.78125,0.5775
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x400
  screen 27/58  pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 28/58  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.475
  screen 29/58  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.475, drag to 0.83125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,740x400
  screen 30/58  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.475, drag to 0.753125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 31/58  pointer to 0.246875,0.18125, drag to 0.2078125,0.14375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,150,690x430
  screen 32/58  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.14375, drag to 0.246875,0.18125
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 33/58  pointer to 0.5,0.205, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 34/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=-320,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 35/58  1280x800, 3 pixels as expected (...), pointer to 0.25,0.055, drag to 0.9999,0.075, held
          | EQUANTICOS_SNAP_PREVIEW target=top-right geometry=640,28,640x336
  screen 36/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,76,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=top-right geometry=640,60,640x304
  screen 37/58  1280x800, 2 pixels as expected (...), pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 38/58  1280x800, 2 pixels as expected (...), pointer to 0.5,0.205, drag to 0.25390625,0.205, held
          | EQUANTICOS_GUIDES x=0 y=none
  screen 39/58  1280x800, 2 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=1,180,640x400
  screen 40/58  1280x800, 1 pixels as expected (...), alt down
          | EQUANTICOS_MODIFIERS alt=down ctrl=up shift=up logo=up
  screen 41/58  pointer to 0.25078125,0.205, drag to 0.25390625,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=5,180,640x400
  screen 42/58  pointer to 0.25390625,0.205, alt up, drag to 0.5,0.205
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 43/58  pointer to 0.5,0.205, drag to 0.5,0.83
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,680,640x400
          | EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40
  screen 44/58  72x72 at 604,714 as images/desktop/golden/dock-tint.ppm, pointer to 0.5,0.83, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 45/58  pointer to 0.3023,0.205
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 46/58  308x260 at 354,177 as images/desktop/golden/window-menu.ppm, pointer to 0.3109375,0.28875
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=left
  screen 47/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 48/58  pointer to 0.05234375,0.055
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 49/58  pointer to 0.146875,0.1, left click
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=restore
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 50/58  meta_l down
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=down
  screen 51/58  left down
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 52/58  left up, down down
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 53/58  pointer to 0.28359375,0.205, down up, meta_l up, left click
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 54/58  1280x800, 2 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-minimised.ppm, pointer to 0.5,0.9375, left click
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_UNMINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 55/58  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.205, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x640
  screen 56/58  1280x800, 6 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-glass.ppm, pointer to 0.9999,0.5
  screen 57/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,180,640x400
  screen 58/58  1280x800, 14 pixels as expected (...), 64x64 at 289,550 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_SHOWN size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=740x640
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_SHOWN size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=540x640
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=690x430
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x304
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=1280x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | ...
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers clock=system desktop=click-received close=received maximise=restored gl=llvmpipe
  PASS
```

Le contrôle échoue bruyamment : si on lui demande de trouver du noir sous la flèche, le même test
s'arrête à l'étape du pointeur avec `(642,406) is #ffffff, expected #000000` ; avec l'étiquette
dessinée en Bold au lieu de SemiBold, il s'arrête à l'étape de l'étiquette avec `748 of 8448 pixels
differ` ; et sans Inter dans l'image, il nomme l'étape d'écran qui n'est jamais venue, pendant que le
compositeur signale `font=none`. Sans l'attente d'une image dessinée par le compositeur, l'étape de la
fenêtre GL s'arrête avec `(512,320) is #acf27f, expected #1f6fd1` : le client a dessiné son bleu
(`drawn=#1f6fd1ff`), et l'écran a gardé la fenêtre qui était dessous. Avec le titre des barres en
Inter Medium au lieu de SemiBold, l'étape de la fenêtre GL s'arrête sur `636 of 20544 pixels differ
from images/desktop/golden/bar-inactive.ppm` ; avec le contrôle d'agrandissement sans effet, le
démarrage échoue avec `problems: maximise` et `maximise=none`. Son premier double-clic a échoué de la
même façon : libinput appliquait l'anti-rebond aux boutons de la tablette virtio et perdait le second
clic chaque fois que le compositeur lisait l'entrée en retard, jusqu'à ce que la tablette soit marquée
comme virtuelle. Sa première version, au jalon 5a, a détecté que la capture lisait le VGA par défaut de q35 au lieu de virtio-gpu ; les
démarrages de test avec affichage n'ont plus de VGA par défaut depuis.

Les coins et les ombres échouent tout aussi bruyamment. Avec le contenu non découpé et toutes les
ombres en e1, la dernière étape nomme les pixels : `(309,380) is #0d2139, expected #0c1d31` à côté
de la fenêtre, et
`(320,579) is #80b85c, expected #0c1c31` dans le coin du contenu. Cette étape lit l'écran pendant que
`boot-check` termine le démarrage, et forge ne signalait d'abord que la disparition du socket de
QEMU : un contrôle d'écran donne désormais l'écart de la première capture en plus de celui de la
dernière, qui est alors un écran noir. Un shader qui ne compile pas arrête aussitôt le compositeur
(`shaders: Failed to compile Shader`), comme l'a fait la première ombre à cause d'un mot que GLSL
réserve, `cast`.

Le redimensionnement aussi. Sans l'ancre au commit, le glissement du coin laisse la fenêtre en
`320,180` et l'étape qui attend `geometry=270,150,690x430` ne s'exécute jamais ; avec des poignées sur
une fenêtre agrandie, l'étape à son bord s'arrête avec `(1273,400) is #ffffff, expected #80b85c`, le
pointeur ↔ là où devrait être la flèche. Ce contrôle passait d'abord dans les deux cas : son pointeur
s'arrêtait 0,02 px avant l'endroit où serait la bande. Le premier glissement a carrément bloqué le
compositeur : la fin de la saisie (grab) demandait au pointeur où il était depuis l'intérieur de la
propre saisie du pointeur, et s'attendait elle-même.

L'ancrage aussi. Avec l'aperçu en retrait de 8 px au lieu de 6, l'étape qui maintient le glissement
au bord gauche s'arrête avec `(320,34) is #0f2540, expected #558fc8`, là où devrait être le bord de
l'aperçu. Sa première exécution a calé après le quart : la fenêtre était signalée comme désancrée
alors qu'elle s'affichait encore à la taille du quart, de sorte que l'étape qui l'attendait de retour
en `320,180,640x400` ne s'est jamais exécutée.

Les bords magnétiques aussi. Avec l'attraction à 3 px au lieu de 8, aucun repère ne s'affiche et le
test s'arrête après le glissement à 5 px du côté. Les premières exécutions de l'étape d'Alt se sont
arrêtées aussi : le compositeur voyait Alt appuyé puis relâché après tout le glissement, alors que
forge l'envoyait d'abord. Le clavier et la tablette sont deux périphériques, et un compositeur qui
lit l'entrée en retard prend tour à tour les événements en attente de l'un puis de l'autre. Une
avance de 600 ms a tenu un temps puis a de nouveau perdu la course quand le test a grandi, de sorte
que le test attend désormais que le compositeur signale lui-même qu'Alt est enfoncé avant de faire
glisser.

L'assistant d'ancrage et le bord partagé aussi. Avec l'appariement désactivé, l'étape qui suit le
glissement du bord partagé s'arrête avec `(700,400) is #0d2139, expected #99d771` : le bureau, là où
la fenêtre dma-buf aurait dû s'élargir. Avec la carte qui s'ouvre sur une moitié occupée, l'étape
qui ancre de nouveau la fenêtre logicielle s'arrête avec `(320,400) is #29353c, expected #acf27f` :
la carte, au-dessus de la fenêtre dma-buf. La première exécution a calé après le glissement : chaque
fenêtre est signalée comme désancrée, sur sa moitié, avant d'être signalée comme redimensionnée, et
l'étape attendait la mauvaise ligne. Une exécution ultérieure s'est arrêtée avec la fenêtre dma-buf
large de 650 : une taille demandée pendant que la sonde dessinait la précédente attendait
l'événement suivant pour être dessinée.

Le verre aussi. Avec son flou réduit à un écart type de 0,3, l'étape qui compare le dock et son
étiquette s'arrête avec `711 of 21560 pixels differ from images/desktop/golden/dock-hover.ppm` :
l'étiquette montre nettes les tuiles qui sont dessous.

Sa teinte aussi. Avec l'encre maintenue claire, le dock ne passe jamais à l'encre sombre au-dessus de
la fenêtre : il garde l'encre claire et assombrit plutôt son verre avec ink-950
(`fill=#0b1020@0.40`), et le test s'arrête là. Ses premières exécutions ont trouvé deux défauts. La
découpe arrondie d'une fenêtre avec cadre était lue selon la position d'un pixel dans l'image, de
sorte que dans l'arrière-plan du verre, dessiné hors écran à l'origine de sa région, la fenêtre sous
le dock était découpée : la découpe suit désormais l'endroit où la fenêtre est dessinée. Et l'étape
du bord partagé calait avec la fenêtre sur son ancien côté : le configure de l'appui, qui retire à
une fenêtre ancrée ses états tiled, était acquitté (ack) après le relâchement, et le compositeur
lâchait alors l'ancre du redimensionnement ; il la garde désormais jusqu'à ce que le client ait
acquitté chaque configure.

Le dock aussi. Avec le point d'exécution dessiné 1 px plus haut, l'étape du dock s'arrête avec
`48 of 14112 pixels differ from images/desktop/golden/dock.ppm (the first at 576,779: #606572 where the reference has #232838)`.
Sa première exécution s'est arrêtée à la fenêtre agrandie avec `(0,700) is #36485f, expected #0f2540` :
le bord de 1 px de la fenêtre, que le bas de l'écran cachait jusque-là, apparaît désormais au-dessus de
la réserve du dock, et l'étape l'y lit.

Le menu de la fenêtre aussi. Avec les contours dessinés 8 px vers l'intérieur au lieu de 4, l'étape
sur la tuile de la moitié gauche s'arrête avec
`(5,500) is #0f2540, expected #66a9ea; (634,650) is #0d2037, expected #66a9ea` : le bureau et la
fenêtre, là où devraient être les côtés du contour. Ses premières exécutions lisaient le côté droit
du contour sous le menu lui-même, puis sous l'ombre du menu, d'une nuance plus sombre : le contrôle
le lit 150 px plus bas.

## Les marqueurs du compositeur

Dans un démarrage de test (`equanticos.test=1`), le compositeur affiche une ligne par fait que le test
vérifie ; hors des tests, il n'affiche rien :

| Ligne | Quand |
|---|---|
| `EQUANTICOS_GLASS surface=<top-bar\|dock\|dock-label> ink=<light\|dark> fill=<#rrggbb>@<alpha>` | une image montrant la barre avec une autre teinte est à l'écran |
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id> glass=<blur\|solid>` | sa première image est à l'écran ; la session est la session logind dans laquelle il tourne, et `glass` dit si les surfaces du shell reposent sur du verre ou sur la couleur de repli unie |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | avec sa première image : l'étiquette, la famille que le système de polices a choisie (`none` sans polices) et où elle est |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | une image montrant une nouvelle fenêtre est à l'écran ; la géométrie est celle du contenu, la barre est au-dessus |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | une image montrant la fenêtre à une nouvelle place est à l'écran, une fois un glissement terminé |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | une image montrant la fenêtre agrandie, à la taille que son client a dessinée, est à l'écran |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | la même chose, au retour de l'agrandissement |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | une image montrant la fenêtre à une autre taille, dans le même état, est à l'écran |
| `EQUANTICOS_WINDOW_SNAPPED app_id=<id> target=<target> geometry=...` | une image montrant la fenêtre ancrée sur une moitié ou un quart (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`), ou sur un autre, est à l'écran |
| `EQUANTICOS_WINDOW_UNSNAPPED app_id=<id> geometry=...` | une image montrant la fenêtre de nouveau flottante est à l'écran |
| `EQUANTICOS_GUIDES x=<x\|none> y=<y\|none>` | une image montrant les repères des côtés attirés d'une fenêtre glissée est à l'écran ; chaque valeur est la colonne ou la rangée sur laquelle le repère est dessiné |
| `EQUANTICOS_SNAP_PREVIEW target=<target> geometry=<x>,<y>,<w>x<h>` | une image montrant l'aperçu d'une cible d'ancrage est à l'écran ; la géométrie est celle de la cible, celle de la fenêtre avec cadre, barre comprise |
| `EQUANTICOS_SNAP_ASSIST side=<left\|right> apps="<name>, <name>, ..."` | une image montrant la carte de l'assistant d'ancrage pour cette moitié, qui propose ces fenêtres, est à l'écran |
| `EQUANTICOS_SNAP_ASSIST closed` | une image sans la carte est à l'écran |
| `EQUANTICOS_WINDOW_MENU app_id=<id> shown` | une image montrant le menu de la fenêtre sur cette fenêtre est à l'écran |
| `EQUANTICOS_WINDOW_MENU app_id=<id> hover=<choice>` | une image montrant ce choix allumé est à l'écran : `restore`, `left`, `right`, `top`, `bottom`, `fill`, `two`, `three`, `four`, `display` ou `centre` |
| `EQUANTICOS_WINDOW_MENU closed` | une image sans le menu est à l'écran |
| `EQUANTICOS_MODIFIERS alt=<down\|up> ctrl=<down\|up> shift=<down\|up> logo=<down\|up>` | les modificateurs du clavier ont changé ; elle est affichée quand le compositeur lit la touche, et non à un vblank |
| `EQUANTICOS_WINDOW_MINIMISED app_id=<id> geometry=...` | une image sans la fenêtre réduite est à l'écran ; la géométrie est là où elle était, et où elle revient |
| `EQUANTICOS_WINDOW_UNMINIMISED app_id=<id> geometry=...` | une image montrant la fenêtre revenue du dock est à l'écran |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | une image sans la fenêtre est à l'écran |
| `EQUANTICOS_POINTER x=<x> y=<y>` | une image montrant le pointeur là où l'entrée l'a déplacé est à l'écran |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | une image montrant la barre supérieure avec le nom d'une autre application ou une autre minute est à l'écran ; `app=""` quand aucune fenêtre n'est active |
| `EQUANTICOS_DOCK apps="<name>, <name>, ..."` | une image montrant le dock avec d'autres applications est à l'écran ; `apps=""` quand aucune application n'est ouverte |

Chacune est affichée au vblank de l'image qui la montre, et non quand l'image est dessinée, de sorte
qu'une capture prise sur la ligne montre ce qu'elle dit. Une fenêtre est comparée avec ce qui a été
affiché d'elle en dernier, de sorte qu'une ligne signifie toujours que l'écran a changé. Les mêmes
lignes vont dans `/run/user/0/marks`, où `boot-check`, qui ne peut pas lire la console,
trouve ce que l'écran a déjà montré.
