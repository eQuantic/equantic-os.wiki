# Tests

> 🌐 Cette page en : [English](Testing) · [Português](Testing-pt-BR) · [Español](Testing-es) · **Français** · [Deutsch](Testing-de)

**La preuve, c'est un démarrage.** Un changement dans une recette, une image ou forge est terminé quand
`./eqos test <image>` réussit, pas quand il compile. Un test démarre l'image dans QEMU, sans affichage,
et lit sa console série ligne par ligne. Il ne réussit que lorsque l'image affiche elle-même son
marqueur de réussite, puis s'éteint.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` exécute un seul test d'une image : `boot` pour le test à un seul démarrage, ou le nom d'un
scénario.

## Le test à un seul démarrage

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Champ | Signification |
|---|---|
| `pass` | le démarrage ne réussit que lorsque ce texte atteint la console |
| `fail` | n'importe lequel de ceux-ci sur la console fait échouer le démarrage aussitôt |
| `timeout_secs` | combien de temps attendre `pass` |
| `cmdline` | ajouté à la ligne de commande du kernel pour les démarrages de test |
| `[[test.display]]` | des étapes qui vérifient l'écran de l'image et pilotent son pointeur ([ci-dessous](#vérifier-lécran)) |

Après `pass`, QEMU doit se terminer proprement : l'image s'éteint d'elle-même. Un test qui obtient son
marqueur mais laisse QEMU tourner, ou qui se termine avec une erreur, échoue. Chaque ligne de la
console est écrite dans `out/images/<image>/boot.log`.

Une image disque démarre avec `-snapshot`, de sorte que le disque reste tel qu'il a été construit, et
reçoit la ligne de commande supplémentaire via SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), parce
que sa ligne de commande est scellée dans son UKI.

## boot-check

`equanticos.test=1` sur la ligne de commande est ce qui transforme un démarrage en démarrage de test.
Dans les images systemd, `equanticos-boot-check.service` exécute `/usr/lib/equanticos/boot-check` une
fois le démarrage terminé. Il attend `systemctl is-system-running --wait`, rassemble des faits,
affiche une ligne et, dans un démarrage de test, éteint la machine :

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot bus=active logind=active activatable=yes net=10.0.2.15/24
```

ou, quand l'état n'est pas `running` ou qu'un fait est faux :

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

précédé de chaque unit en échec et des dernières lignes de son journal, pour qu'un échec puisse être
corrigé sans relancer : un test cesse de lire la console à la ligne du verdict, et ce qui viendrait
après n'atteindrait pas le journal du test.

Chaque image systemd signale son bus système et logind (`bus=active logind=active`), et si le bus
connaît les services qu'il peut démarrer à la demande (`activatable=yes`) ; un démarrage où l'un des
trois manque échoue. Ce qu'il vérifie d'autre dépend de fichiers que l'overlay de
l'image place dans `/etc/equanticos/` :

| Fichier | Vérifie |
|---|---|
| `expect-disk` | `/usr` est en erofs, monté depuis un slot usr ; `/` est en ext4 ; systemd-boot l'a démarré (sa variable EFI `LoaderInfo`) |
| `expect-network` | le DHCP a donné une adresse IPv4 en moins de 30 secondes |
| `expect-desktop` | dans un démarrage de test, le compositeur tourne dans une session logind sur seat0 et le VT 1, de type `wayland` et active, dont le bus utilisateur répond ; trois clients de sonde ont affiché leurs fenêtres, celui en GL a reçu le clic du test, l'horloge de la barre supérieure a affiché l'heure du système, celui en dma-buf a reçu la fermeture que son cadre a envoyée, et celui en logiciel a été agrandi puis restauré, ces deux derniers attendus jusqu'à trois minutes chacun pendant que les étapes d'écran s'exécutent ([Graphismes](Graphics-fr#la-preuve)) |

Un nouveau type de fait suit le même chemin : un fichier qui dit que l'image l'attend, un contrôle dans
`boot-check`, et un mot dans `problems` quand il échoue.

## Vérifier l'écran

Une ligne de console qui dit « j'ai dessiné » ne prouve rien sur l'écran. Les étapes `[[test.display]]`
relisent l'écran depuis le périphérique d'affichage de QEMU, vérifient ses pixels et pilotent le
pointeur de l'invité :

```toml
[[test.display]]
wait = "EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client"
pixels = [
    { at = [0.05, 0.05], rgb = "#0f2540" },  # the desktop
    { at = [0.30, 0.30], rgb = "#80b85c" },  # the window
]
pointer = [0.5, 0.5]

[[test.display]]
wait = "EQUANTICOS_POINTER"
pixels = [{ at = [0.5, 0.5], offset = [2, 6], rgb = "#ffffff" }]  # inside the arrow
click = "left"

[[test.display]]
wait = "EQUANTICOS_CLIENT_CLICK button=272"
```

| Champ | Signification |
|---|---|
| `wait` | l'étape s'exécute quand ce texte atteint la console |
| `pixels` | chaque pixel doit être à moins de `tolerance` de sa couleur dans chaque canal |
| `at`, `offset` | où : des fractions de l'écran, plus un nombre fixe de pixels pour ce qui est dessiné là avec une taille fixe |
| `tolerance` | par canal, 8 par défaut |
| `golden` | `{ at = [x, y], size = [w, h], file = "<path>" }` : la région à ce pixel, de cette taille, doit correspondre au fichier PPM (relatif à la racine du dépôt) à `tolerance` près ; avec `FORGE_UPDATE_GOLDENS=1`, la région est écrite dans le fichier à la place |
| `pointer` | après le contrôle, déplace le pointeur ici, en fractions de l'écran |
| `click` | après le contrôle et le déplacement, appuie sur `left`, `right` ou `middle` puis relâche |
| `clicks` | combien de fois cliquer, 1 par défaut : 2 est un double-clic |
| `drag_to` | après le déplacement, appuie sur le bouton gauche, déplace le pointeur jusqu'à ce point (en fractions de l'écran) en dix pas, et relâche le bouton ; le glissement commence à `pointer` |
| `hold` | avec `drag_to`, garde le bouton appuyé à la fin du glissement, pour que les étapes suivantes lisent l'écran pendant qu'il reste appuyé |
| `release` | après le contrôle et le déplacement de l'étape, relâche le bouton qu'un `hold` a gardé appuyé ; une étape refuse un glissement ou un clic tant qu'il reste appuyé |
| `keys_up` | après le contrôle, le déplacement et un relâchement du bouton, relâche ces touches, avec les noms de QEMU (`alt`, `shift`, `ctrl`, `esc`), qu'une étape précédente a enfoncées ; refusé pour une touche qui n'est pas enfoncée |
| `keys_down` | puis enfonce ces touches, avant le glissement ou le clic de l'étape, et les garde enfoncées jusqu'au `keys_up` d'une étape ultérieure ; refusé pour une touche déjà enfoncée. L'étape suivante peut attendre que l'invité les signale avant de lancer son glissement : un compositeur qui lit l'entrée en retard peut prendre les événements du clavier après ceux de la tablette |

Avec des étapes, QEMU démarre avec un affichage virtio-gpu (et sans VGA par défaut, qui serait sinon
l'écran lu), un clavier et une tablette virtio, et un socket QMP. Les étapes s'exécutent dans l'ordre,
chacune sur sa propre ligne de la console : forge prend un `screendump` et vérifie les pixels, en
réessayant pendant quelques secondes puisque l'hôte peut afficher une image en retard, puis envoie le
pointeur et le bouton via `input-send-event` de QMP. Un clic est maintenu 50 ms, et les deux clics
d'un double-clic sont espacés de 150 ms, comme une main les enverrait. Le test échoue si un pixel est
faux, en nommant le pixel et ce qu'il a trouvé, ou si la ligne d'une étape n'est jamais venue. Quand
la première capture et la dernière ne s'accordent pas sur ce qui est faux, les deux sont nommées :
l'invité peut terminer son démarrage et s'éteindre pendant qu'une étape attend, et la dernière capture
est alors noire, ou ne peut pas être prise du tout. La dernière capture d'écran reste dans
`out/images/<image>/screen.ppm`.

Chaque étape d'écran laisse aussi sa propre image, dans `out/images/<image>/screens/`, numérotées dans
l'ordre : l'écran tel que l'étape l'a trouvé, avant que le pointeur ne bouge, chaque pixel lu cerclé
et la région de chaque image de référence encadrée, en vert là où le contrôle a tenu et en rouge là où
il n'a pas tenu. Une étape qui échoue garde la capture sur laquelle son contrôle a échoué en premier.
`screens/index.html` parcourt les étapes : le marqueur de chacune, ce qu'elle a fait ou pourquoi elle a
échoué, ce que chaque contrôle attendait et a trouvé, et son image. Il est réécrit après chaque étape,
si bien qu'un test qui s'arrête à mi-chemin le laisse complet jusque-là, et forge indique où il se
trouve à la fin du test (`screens out/images/desktop/screens/index.html`). Les images sont en PNG, de
quelques dizaines de kilo-octets chacune.

L'étape du test du bureau qui pose le pointeur sur le côté d'une fenêtre, avec le côté éclairé, le
pointeur ↔ et les trois pixels qu'elle lit :

![L'étape d'écran 16 du test du bureau, ses trois contrôles cerclés de vert](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-passed.png)

La cinquième étape du même test avec la couleur du bureau attendue fausse exprès : le pixel lu en
64,40 est cerclé de rouge et les autres de vert, et l'image de référence de la barre inactive, que
l'étape n'a jamais atteinte, n'est pas marquée :

![L'étape d'écran 5 du test du bureau en échec, son pixel faux cerclé de rouge](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-failed.png)

Une image de référence (`golden`) tient ce qu'un contrôle de pixels ne peut pas tenir : que l'écran
montre un texte donné, dans une police et une taille données. C'est la sortie du compositeur
lui-même, écrite une fois avec `FORGE_UPDATE_GOLDENS=1 ./eqos test <image>`, regardée, et commitée à
côté de l'image (`images/desktop/golden/`). Un échec nomme combien de pixels diffèrent et le premier
d'entre eux. Ne réécrivez le fichier que si le changement le veut : la référence est la preuve que
rien d'autre n'a bougé.

C'est l'invité qui dit quand regarder. Le compositeur affiche ses marqueurs au vblank de l'image qui
montre ce qu'ils disent ([Graphismes](Graphics-fr#les-marqueurs-du-compositeur)), de sorte que la
capture prise sur la ligne le montre.

## Essayer le bureau via VNC

`./eqos run desktop --display` ([Commandes](Commands-fr#run)) est la façon dont une personne essaie le
bureau, et `scripts/check-desktop-over-vnc.py` le démarre de la même manière et le vérifie depuis
l'hôte. Il lance cette commande dans son propre terminal et lit l'adresse et le mot de passe
qu'affiche forge, puis, en tant que client VNC sur l'hôte :

1. exige que le serveur refuse un mauvais mot de passe et ne propose aucune autre authentification, que
   le port soit fermé sur l'adresse extérieure de l'hôte, et que `./eqos screen --url` donne l'adresse
   et le mot de passe affichés par forge ;
2. attend que l'écran montre la session telle qu'elle se lance hors démarrage de test : le verre de la
   barre supérieure, la fenêtre du probe logiciel, la fenêtre du probe dma-buf par-dessus, et un point
   d'exécution sous chacune des deux tuiles du dock ;
3. fait glisser la fenêtre dma-buf par sa barre jusqu'au bord gauche et l'y maintient jusqu'à ce que
   l'aperçu de la moitié gauche apparaisse, comme une personne l'attend, puis relâche : la fenêtre
   remplit la moitié gauche et l'assistant d'ancrage assombrit la moitié droite ;
4. appuie sur Échap : la moitié droite n'est plus assombrie.

Puis il tape `systemctl poweroff` sur la console et exige que `./eqos` se termine avec le statut 0. Un
contrôle qui ne correspond jamais échoue avec la couleur qu'il a lue à chaque point faux et la capture
d'écran. Chaque capture d'écran et le log de la console restent dans `out/images/desktop/vnc/`.

```bash
scripts/check-desktop-over-vnc.py
```

Il a besoin de Docker, de Python 3 et d'`openssl` : l'authentification par mot de passe de VNC chiffre
le défi du serveur avec DES, dont Python est dépourvu. La CI n'exécute que son `--self-test`, qui
vérifie ce chiffrement sur l'exemple de FIPS 81 ; c'est à l'auteur de lancer le démarrage quand `run`,
`./eqos` ou la session du bureau changent.

## Scénarios

Une image disque peut aussi avoir des `[[scenario]]` : plusieurs démarrages dans une même exécution de
QEMU, l'invité redémarrant de lui-même, chaque scénario ayant des `steps` ordonnées qui doivent toutes
atteindre la console dans l'ordre. Ils testent les mises à jour et les rollbacks, et
[Mises à jour et rollback](Updates-fr#les-scénarios) les décrit.

## Quand un test échoue

forge affiche la ligne qui l'a fait échouer, ou l'étape qu'il attendait lors du timeout, et le chemin
du log. Lire le log par la fin suffit généralement : `boot-check` affiche les units en échec avec leurs
propres mots.
