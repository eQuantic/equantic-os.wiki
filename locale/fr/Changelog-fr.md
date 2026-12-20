# Changelog

> 🌐 Cette page en : [English](Changelog) · [Português](Changelog-pt-BR) · [Español](Changelog-es) · **Français** · [Deutsch](Changelog-de)

Chaque jalon d'eQuanticOS, du plus récent au plus ancien : ce qu'il a apporté, et où lire le reste. Il
n'y a pas encore de releases numérotées ; chaque jalon est un commit sur `main`, et son test est ce qui
le prouve. Ce qui vient ensuite est dans la [Roadmap](Roadmap-fr).

## Jalon 8l : le menu de la fenêtre

*20 décembre 2026* · [`f177ae4`](https://github.com/eQuantic/equantic-os/commit/f177ae4)

Poser le pointeur sur le contrôle d'agrandissement d'une fenêtre ouvre le menu de la fenêtre, comme
macOS le fait depuis le même bouton et comme la planche 20 le dessine : sur du verre Thick,
« Return to previous size » une fois la fenêtre placée, les quatre moitiés, puis remplir, côte à
côte, trois et quatre, qui placent les fenêtres juste derrière elle dans leur ordre d'empilement,
puis « Move to display » et « Centre ». Sur un choix, chaque fenêtre qu'il place est entourée d'un
contour là où elle arrivera, et le pied nomme ses touches, qui fonctionnent aussi sans le menu :
Super avec les flèches, Alt pour les moitiés du haut et du bas, Alt et un chiffre pour les
dispositions, C pour centrer et Z pour le menu. Un clic sur le contrôle agrandit toujours. Le test
du bureau ouvre le menu, le compare à une image de référence, ancre la fenêtre à gauche depuis le
menu et la ramène, puis fait de même avec Super ← et Super ↓. Voir
[Graphismes](Graphics-fr#le-menu-de-la-fenêtre).

## Jalon 8k : la teinte adaptative du verre

*20 décembre 2026* · [`6dc5ecc`](https://github.com/eQuantic/equantic-os/commit/6dc5ecc)

La teinte des barres suit ce qu'il y a derrière elles, comme Apple adapte le verre des barres
d'outils et comme la planche 07 la dessine : au plus quatre fois par seconde, le compositeur relit
l'arrière-plan flouté sous la barre supérieure, le dock et son étiquette, et leur encre devient
sombre sur un contenu clair et claire sur un contenu sombre, avec une hystérésis de 0,1 pour qu'elle
ne scintille jamais. Le remplissage en dessous est le moindre qui garde l'encre à 4,5 : 1 sur le pire
pixel, et le symbole de la barre supérieure passe en couleur sous une encre sombre. Le test du bureau
fait glisser une fenêtre sous le dock et lit le dock passer à l'encre sombre. En chemin, deux défauts
ont été corrigés : l'arrière-plan du verre découpait les fenêtres avec cadre au mauvais endroit, et
un redimensionnement pouvait oublier son ancre quand le client acquittait un configure en retard.
Voir [Graphismes](Graphics-fr#teinte-adaptative).

## Jalon 8j : le verre

*20 décembre 2026* · [`819dd8f`](https://github.com/eQuantic/equantic-os/commit/819dd8f)

Les contrôles du shell reposent sur du verre : la barre supérieure, le dock et son étiquette, et la
carte de l'assistant d'ancrage floutent et saturent ce qu'il y a derrière eux, sous leur remplissage
et un liseré de 1 px, dans les matériaux du design system, Thin pour le dock et Regular pour la barre
supérieure. Smithay 0.7 ne laisse aucun élément lire ce qu'il y a derrière lui, donc chaque
arrière-plan est redessiné hors écran par un damage tracker qui lui est propre, et de nouveau flouté
seulement quand quelque chose derrière lui a changé : divisé par deux trois fois et flouté par une
gaussienne au huitième de sa taille. Là où les shaders du flou ne compilent pas, les surfaces gardent
la couleur de repli unie du design. Le test du bureau lit le verre de la barre supérieure sur le
bureau à la couleur de son modèle, et le dock qui floute le bord d'une fenêtre agrandie. Voir
[Graphismes](Graphics-fr#le-verre).

## Jalon 8i : l'assistant d'ancrage et les bords partagés

*20 décembre 2026* · [`c572e26`](https://github.com/eQuantic/equantic-os/commit/c572e26)

Après qu'une fenêtre a été ancrée sur une moitié, l'assistant d'ancrage (snap assist) assombrit la
moitié restée libre et propose les autres fenêtres sur une carte de verre, comme la planche 10 du
canvas de design le dessine : un clic sur l'une d'elles remplit cette moitié avec elle, et
« Not now », Échap ou un appui à l'extérieur ferment la carte. Un côté que deux fenêtres partagent
redimensionne les deux, la ligne s'arrêtant là où l'une ou l'autre atteint sa taille minimale. La
sonde dma-buf dessine à chaque taille que le compositeur demande, de sorte que le test du bureau
place deux fenêtres côte à côte depuis la carte et fait glisser leur bord partagé. Les étapes de
test enfoncent et relâchent désormais les touches dans des étapes séparées (`keys_down`,
`keys_up`), et le compositeur signale les modificateurs du clavier, de sorte que le test attend
qu'Alt soit vu avant de faire glisser. Voir
[Graphismes](Graphics-fr#assistant-dancrage-et-bords-partagés).

## Jalon 8h : les bords magnétiques, et Alt pour glisser librement

*19 décembre 2026* · [`4e09aa3`](https://github.com/eQuantic/equantic-os/commit/4e09aa3)

Tant qu'aucune cible d'ancrage n'est sous le pointeur, les côtés d'une fenêtre glissée sont attirés
sur les lignes proches d'eux, comme la planche 10 du canvas de design le dessine : à moins de 8 px
des côtés de la zone de travail ou des côtés d'une fenêtre à sa hauteur, le côté le plus proche
l'emportant. La ligne qu'un côté a prise s'affiche comme un repère, 1 px d'accent-300 avec une
lueur, au-dessus de toutes les fenêtres. Avec Alt maintenu, la fenêtre glissée n'est ni attirée ni
ancrée. Une étape de test peut maintenir des touches pendant son glissement (`keys`), 600 ms avant
lui, pour qu'un compositeur qui lit l'entrée en retard les voie quand même d'abord, et le test du
bureau attire une fenêtre contre le côté gauche, lit son repère, puis l'en écarte par glissement
avec Alt maintenu. Voir [Graphismes](Graphics-fr#ancrage).

## Jalon 8g : l'ancrage aux bords de l'écran

*19 décembre 2026* · [`7562d48`](https://github.com/eQuantic/equantic-os/commit/7562d48)

Une fenêtre glissée par sa barre s'ancre aux bords de l'écran, comme la planche 10 du canvas de design
le dessine : le bord du haut l'agrandit, un côté lui fait remplir cette moitié de la zone de travail,
et un côté à moins de 72 px du haut ou du bas de la zone de travail, ce quart. C'est le pointeur qui
décide, et une cible s'arme après 150 ms, quand un contour de verre la montre sous la fenêtre. Le
client reçoit la taille de la cible et les états `tiled` des côtés qu'elle touche. Glissée de 3 px,
une fenêtre ancrée ou agrandie ressort à sa propre taille sous le pointeur. Une étape de test peut
désormais maintenir un glissement (`hold`, `release`), et le test du bureau lit les deux aperçus,
ancre la fenêtre sur la moitié gauche et le quart supérieur droit, puis l'en ressort par glissement.
Voir [Graphismes](Graphics-fr#ancrage).

## Jalon 8f : le dock

*16 décembre 2026* · [`ea9e729`](https://github.com/eQuantic/equantic-os/commit/ea9e729)

Le compositeur dessine le dock de la planche 07 du canvas de design le long du bas de l'écran,
au-dessus de toutes les fenêtres : une tuile par application ouverte, les fenêtres regroupées par
app_id dans l'ordre où les applications se sont ouvertes, avec la première lettre du nom de
l'application tant que les applications ne livrent pas d'icônes, et un point d'exécution. La tuile
sous le pointeur s'élève avec son nom au-dessus d'elle, et un clic fait passer au premier plan la
fenêtre de devant de l'application, réduite ou non. Le contrôle de réduction de la barre de titre
fonctionne : une fenêtre réduite quitte l'écran et sa tuile la ramène, et le clavier va à la fenêtre
alors au sommet. La zone de travail s'arrête à 14 px au-dessus du dock, comme la planche 09 dessine
une fenêtre agrandie. Le test du bureau lit le dock, passe d'une application à l'autre depuis lui, et
réduit une fenêtre puis la ramène. Voir [Graphismes](Graphics-fr#le-dock).

## Jalon 8e : redimensionnement par les bords

*16 décembre 2026* · [`e03da10`](https://github.com/eQuantic/equantic-os/commit/e03da10)

Une fenêtre avec cadre se redimensionne par ses poignées, telles que la planche 10 du canvas de design
les dessine : une bande de 8 px sur chaque côté, 6 px hors du cadre et 2 px dedans, et un L de 16 px à
chaque coin, qui l'emporte là où les côtés se rejoignent et contient le coin découpé. La poignée sous
le pointeur s'allume en accent-300 le long du cadre, et le pointeur devient la flèche à double pointe
de sa direction. Un glissement configure le client avec l'état `resizing` de xdg-shell une fois par
lot d'entrées, dans ses limites et sans descendre sous 160x80, et garde en place les côtés non glissés
à mesure que le client valide (commit) chaque taille ; un client qui dessine son propre cadre peut
lancer le même glissement. Le test du bureau allume un côté, le fait glisser vers l'extérieur et le
ramène, fait glisser un coin vers l'extérieur et le ramène, et ne trouve aucune poignée sur une
fenêtre agrandie. Voir [Graphismes](Graphics-fr#redimensionnement).

## Jalon 8d : coins et ombres

*15 décembre 2026* · [`bda602c`](https://github.com/eQuantic/equantic-os/commit/bda602c)

Une fenêtre avec cadre a des coins de 12 px tout autour, le rayon de la barre compacte : le compositeur
découpe les surfaces du client selon la courbe avec un shader de texture à la place de celui de
Smithay par défaut, en travaillant dans les pixels propres du cadre, et dessine le bord comme un
anneau qui la suit. Chaque fenêtre projette l'ombre du design, e2 quand elle est active et e1 quand
elle ne l'est pas, visible seulement hors de sa forme ; une fenêtre agrandie a des coins carrés et pas
d'ombre. Le pointeur n'atteint une fenêtre que sur sa forme. Le shader de l'ombre est exact le long
des bords et n'échantillonne que ce que les coins retranchent, et eqos-chrome exécute le même modèle
sur le CPU, que ses tests confrontent aux mathématiques ; le test du bureau lit les coins et l'ombre à
l'écran aux valeurs de ce modèle, et un clic dans un coin découpé doit atteindre le bureau. Voir
[Graphismes](Graphics-fr#coins-et-ombres).

## Jalon 8c : la barre supérieure

*15 décembre 2026* · [`9b7a950`](https://github.com/eQuantic/equantic-os/commit/9b7a950)

Le compositeur dessine la barre supérieure du design eQuantic Glass en haut de l'écran : le symbole
eQuantic, le nom de l'application active, tiré de son entrée de bureau (desktop entry) ou à défaut du
titre de la fenêtre, et l'horloge dans le fuseau horaire du système, réveillée à chaque changement de
minute et quand l'horloge est réglée. Les fenêtres sont placées, agrandies et déplacées dans la zone
en dessous. La barre est dessinée dans le compositeur, comme GNOME Shell dessine la sienne, et unie
jusqu'à l'arrivée du verre. eqos-chrome a appris à remplir des tracés vectoriels, et dessine le
symbole à partir du propre SVG du canvas de design. Le test du bureau compare la partie gauche de la
barre à une image de référence et exige que l'horloge soit à l'heure du système. C'est le premier
design qui s'est ouvert sur une section Prior art, comme le projet le demande désormais. Voir
[Graphismes](Graphics-fr#la-barre-supérieure).

## Jalon 8b : les sessions via logind

*15 décembre 2026* · [`b934e04`](https://github.com/eQuantic/equantic-os/commit/b934e04)

Chaque image avec systemd a un bus système D-Bus, que fait tourner dbus-broker, et logind dessus ; le
rapport de démarrage nomme les deux, et un démarrage sans eux échoue. Le compositeur tourne dans une
session logind de type `wayland` sur seat0 et le VT 1 : son unit ouvre la session via un service PAM
qui lui est propre, le `pam_systemd` de Linux-PAM l'enregistre, et libseat, désormais construit avec le
seul backend logind, prend les périphériques d'affichage et d'entrée auprès de logind. Le test du bureau
relit la session depuis logind et exige que le bus utilisateur de la session réponde. Linux-PAM est
construit sans `pam_unix`, puisque personne ne se connecte encore avec un mot de passe, et son build a
besoin de libcrypt, que fournit libxcrypt maintenant que glibc ne la livre plus ; expat vient avec le
bus. Les démarrages de l'image `disk` sont « blessed » par le propre contrôle de santé de systemd,
`systemd-boot-check-no-failures`, qui avait besoin du bus, à la place du script qui en tenait lieu.
Voir [Graphismes](Graphics-fr#le-compositeur) et
[Mises à jour et rollback](Updates-fr#comptage-des-démarrages).

## Jalon 8a : les cadres de fenêtre

*14 décembre 2026* · [`cfd2bb3`](https://github.com/eQuantic/equantic-os/commit/cfd2bb3)

Les fenêtres reçoivent le cadre du système : la barre de titre compacte du design eQuantic Glass,
dessinée par le compositeur pour chaque client qui le demande via xdg-decoration. Le titre est en
Inter, centré sur la fenêtre, et fermer, réduire et agrandir sont à gauche, en couleur sur la fenêtre
active et neutres sur les autres. Faire glisser la barre déplace la fenêtre, fermer demande au client
de se fermer, et agrandir ou un double-clic remplit l'écran et restaure la fenêtre ; réduire attend le
dock. Le cadre est dessiné par une nouvelle crate, `eqos-chrome`, dont les tests s'exécutent sur la
machine de build. Le test du bureau compare une barre active et une barre inactive à des images de
référence, fait glisser, ferme, agrandit et restaure des fenêtres, et exige que chaque client dise ce
qu'il a reçu ; les étapes d'écran de forge ont appris à faire glisser et à double-cliquer. Le premier
double-clic a révélé que libinput appliquait un anti-rebond (debounce) aux boutons de la tablette
virtuelle de QEMU et perdait le second clic chaque fois que le compositeur lisait l'entrée en retard ;
la tablette est désormais marquée virtuelle, comme celle de spice. Voir
[Graphismes](Graphics-fr#cadres-de-fenêtre).

## Jalon 7b : llvmpipe

*14 décembre 2026* · [`e0300be`](https://github.com/eQuantic/equantic-os/commit/e0300be)

Mesa dessine avec llvmpipe à la place de softpipe : les shaders sont compilés en code x86_64 avec
LLVM 23, construit à partir des sources comme une seule bibliothèque partagée avec la seule cible X86,
et le dessin est réparti sur tous les cœurs. Le compositeur signale `renderer=gles:llvmpipe` dans QEMU
et le client GL dessine avec lui aussi. Le build croisé de LLVM demande des outils qui s'exécutent sur
la machine de build, donc une nouvelle recette `llvm-native` les construit, avec un `llvm-config` qui
décrit le LLVM x86_64 pour le build de Mesa ; forge donne désormais un fichier de toolchain aux projets
CMake, et refuse d'assembler une image qui contient du code pour une autre machine. Le premier démarrage
avec llvmpipe a trouvé un défaut du compositeur : il mettait des images en file sans attendre qu'elles
soient dessinées quand KMS ne sait pas attendre lui-même, ce que le dessin synchrone de softpipe avait
caché ; il attend désormais. Voir [Graphismes](Graphics-fr#le-compositeur).

## Jalon 7a : du texte sur le bureau

*13 décembre 2026* · [`bb5a8ef`](https://github.com/eQuantic/equantic-os/commit/bb5a8ef)

Le compositeur dessine du texte, avec cosmic-text en Rust, à partir des polices sous
`/usr/share/fonts`, et l'image du bureau livre Inter, la police que le design system nomme pour
l'interface. Son premier texte est une étiquette, « eQuanticOS » en Inter SemiBold, en bas à gauche du
bureau, derrière toutes les fenêtres. Le test `desktop` exige que le système de polices ait choisi
Inter et compare la région de l'étiquette à une image de référence, de sorte qu'une autre chaîne,
taille, graisse ou police le fait échouer ; une étape d'écran peut désormais nommer un tel `golden`.
Un système sans aucune police ne fait plus tomber le compositeur. Dans un git worktree, `./eqos`
construit dans le `out/` du checkout principal. Voir [Graphismes](Graphics-fr#texte).

## Jalon 6b : les clients sur le chemin GPU

*13 décembre 2026* · [`017873b`](https://github.com/eQuantic/equantic-os/commit/017873b)

Les clients peuvent dessiner avec EGL et OpenGL ES dans leurs propres fenêtres, via la plateforme
Wayland de Mesa sur libwayland 1.26, et transmettre des dma-bufs, que le compositeur importe dans
OpenGL ES via linux-dmabuf. Le test `desktop` empile désormais trois fenêtres : une en wl_shm, une en
dma-buf venant d'un client qui alloue son propre buffer sur le périphérique d'affichage, et une dessinée
avec OpenGL ES, et relit les trois depuis l'écran avant que le clic n'aille au client GL. Le
compositeur signale le type de buffer envoyé par chaque fenêtre. Nouvelles recettes : libffi, wayland,
wayland-protocols et `eqos-probes` ; la toolbox construit son propre `wayland-scanner`. forge vérifie
maintenant les scripts shell des overlays avec `sh -n`, après qu'un `boot-check` cassé a coûté à un
test tout son délai. Voir [Graphismes](Graphics-fr#clients).

## Jalon 6a : dessiner avec OpenGL ES

*13 décembre 2026* · [`ae50e3d`](https://github.com/eQuantic/equantic-os/commit/ae50e3d)

Le compositeur dessine avec OpenGL ES via Mesa 26.3.2 : GBM alloue les buffers que l'affichage
balaie, EGL et le `GlesRenderer` de Smithay dessinent dedans, et le `DrmCompositor` de Smithay les
affiche. Mesa est construit avec softpipe seulement, donc sur le virtio-gpu de QEMU GBM se rabat sur
`kms_swrast` et le même chemin tourne dans chaque test. Le compositeur signale son moteur de rendu, et
le test `desktop` exige `renderer=gles:` avant de relire la fenêtre, le pointeur et le clic comme
avant ; les couleurs sortent exactes. `gcc-runtime` livre désormais aussi `libstdc++`, et pixman est
parti avec le rendu logiciel. Voir [Graphismes](Graphics-fr).

## Jalon 5b : notre propre compositeur

*13 décembre 2026* · [`07341ba`](https://github.com/eQuantic/equantic-os/commit/07341ba)

`eqos-compositor`, le compositeur Wayland propre à eQuanticOS, en Rust sur Smithay, pilote l'affichage
via KMS et dessine en logiciel (pixman sur des dumb buffers, pas encore de Mesa), avec l'entrée via
libinput, les keymaps via xkbcommon et les périphériques via libseat. Il affiche les fenêtres centrées,
suit le pointeur et donne le clavier à la fenêtre cliquée. Le test `desktop` le pilote comme une
personne : un client Wayland affiche une fenêtre, forge la relit depuis l'écran, déplace le pointeur
via la tablette de QEMU et relit la flèche, puis clique, et le clic doit atteindre le client. Nouvelles
recettes : pixman, libevdev, mtdev, libinput, libxkbcommon, xkeyboard-config, seatd et `eqos-desktop`,
la première construite à partir de ce dépôt (`local`) et la première en Rust. `kms-probe` a cédé la
place au compositeur. Voir [Graphismes](Graphics-fr) et [Tests](Testing-fr#vérifier-lécran).

## Jalon 5a : pixels à l'écran

*13 décembre 2026* · [`3a22b3a`](https://github.com/eQuantic/equantic-os/commit/3a22b3a)

Le kernel pilote l'affichage via le modesetting, avec DRM et virtio-gpu, et libdrm 2.4.134 est
construit. `kms-probe` règle le mode préféré de l'affichage et peint quatre quadrants, et le test de la
nouvelle image `desktop` relit l'écran depuis QEMU via QMP et échoue sauf si chaque quadrant montre sa
couleur. Sa première exécution a détecté que la capture lisait le VGA par défaut de q35 au lieu de
virtio-gpu. Voir [Graphismes](Graphics-fr) et [Tests](Testing-fr#vérifier-lécran).

## Jalon 4 : mises à jour signées via HTTPS

*13 décembre 2026* · [`810c577`](https://github.com/eQuantic/equantic-os/commit/810c577)

systemd-sysupdate télécharge les releases en HTTPS et n'installe rien à moins que le manifeste
`SHA256SUMS` porte une signature valide de la clé de release et que chaque fichier lui corresponde. Le
système gagne networkd avec DHCP, resolved sans DNS de repli intégré, GnuPG 2.5.24 et ses cinq
bibliothèques, et l'ensemble de CA de Mozilla dans `/usr`. forge fabrique les clés de développement et
la CA de test, signe les manifestes, et exécute les scénarios contre un vrai serveur HTTPS, en donnant à
l'invité son URL et sa CA comme credentials systemd via SMBIOS. Nouveaux scénarios :
`untrusted-signature` et `corrupt-download`. Voir [Mises à jour et rollback](Updates-fr) et
[Réseau et confiance](NetworkAndTrust-fr).

## Jalon 3b : mises à jour A/B atomiques avec rollback automatique

*13 décembre 2026* · [`555e892`](https://github.com/eQuantic/equantic-os/commit/555e892)

systemd-sysupdate installe une nouvelle version dans le slot `/usr` libre et son UKI avec trois essais.
Une version qui démarre proprement est « blessed » et conservée ; une qui échoue trois fois est abandonnée, et
systemd-boot revient à la version précédente. `equanticos-health-check` décide de ce que veut dire
proprement sans D-Bus, et un preset `disable *` final empêche systemd d'activer des units que personne
n'a choisies. Les premiers scénarios : `update` et `rollback`. Voir
[Mises à jour et rollback](Updates-fr#comptage-des-démarrages).

## Jalon 3a : un disque GPT via UEFI

*13 décembre 2026* · [`082b311`](https://github.com/eQuantic/equantic-os/commit/082b311)

L'image `disk` : un disque GPT fait par systemd-repart, avec une ESP, deux slots `/usr` (erofs, lecture
seule) et une racine ext4. Il démarre via OVMF, systemd-boot et une UKI construite par le `ukify` de
notre systemd, avec un initrd systemd qui monte `/usr` depuis le slot que l'UKI nomme. Voir
[Processus de démarrage](BootProcess-fr) et [Organisation du disque](DiskLayout-fr).

## Jalon 2 : systemd comme PID 1

*13 décembre 2026* · [`8425336`](https://github.com/eQuantic/equantic-os/commit/8425336)

systemd 262 démarre proprement l'image `base`, avec les bibliothèques d'util-linux en dessous.
`boot-check` attend `systemctl is-system-running --wait` et rapporte `running` ou chaque unit en échec
avec son journal. Voir [Tests](Testing-fr#boot-check).

## Jalon 1 : une base amorçable construite à partir des sources

*11 décembre 2026* · [`2f5d8df`](https://github.com/eQuantic/equantic-os/commit/2f5d8df)

forge, la toolbox, et les premières recettes : Linux 7.3.8, glibc 2.44 et busybox, compilés en croisé
depuis un hôte arm64 vers x86_64 et démarrés dans QEMU par l'image `minimal`, dont le test réussit sur le
marqueur qu'affiche son `/init`. Chaque source épinglée par sha256, `/usr` fusionné imposé. Voir
[Premiers pas](GettingStarted-fr) et [Recettes](Recipes-fr).
