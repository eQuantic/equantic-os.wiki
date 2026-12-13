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
| `[test.display]` | vérifie ce que l'image dessine sur son écran ([ci-dessous](#vérifier-lécran)) |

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
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot net=10.0.2.15/24
```

ou, quand l'état n'est pas `running` ou qu'un fait est faux :

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

suivi de chaque unit en échec et des dernières lignes de son journal, pour qu'un échec puisse être
corrigé sans relancer.

Ce qu'il vérifie dépend de fichiers que l'overlay de l'image place dans `/etc/equanticos/` :

| Fichier | Vérifie |
|---|---|
| `expect-disk` | `/usr` est en erofs, monté depuis un slot usr ; `/` est en ext4 ; systemd-boot l'a démarré (sa variable EFI `LoaderInfo`) |
| `expect-network` | le DHCP a donné une adresse IPv4 en moins de 30 secondes |
| `expect-display` | `kms-probe` a réglé un mode et dessiné ([Graphismes](Graphics-fr)) |

Un nouveau type de fait suit le même chemin : un fichier qui dit que l'image l'attend, un contrôle dans
`boot-check`, et un mot dans `problems` quand il échoue.

## Vérifier l'écran

Une ligne de console qui dit « j'ai dessiné » ne prouve rien sur l'écran. `[test.display]` relit
l'écran depuis le périphérique d'affichage de QEMU et vérifie ses pixels :

```toml
[test.display]
after = "EQUANTICOS_KMS_OK"
pixels = [
    { at = [0.25, 0.25], rgb = "#e0352b" },
    { at = [0.75, 0.25], rgb = "#2bb24c" },
    { at = [0.25, 0.75], rgb = "#1e5eff" },
    { at = [0.75, 0.75], rgb = "#f5f5f7" },
]
```

Avec lui, QEMU démarre avec un affichage virtio-gpu (et sans VGA par défaut, qui serait sinon l'écran
lu) et un socket QMP. Quand `after` atteint la console, forge prend un `screendump`, et le test échoue
sauf si chaque pixel est à moins de `tolerance` (8 par défaut) de sa couleur dans chaque canal. Les
positions sont des fractions de l'écran, de sorte que le contrôle tient quel que soit le mode choisi
par l'invité. Il réessaie pendant quelques secondes, puisque l'hôte peut afficher une image en retard,
et le test échoue aussi si `after` n'est jamais venu. La capture d'écran reste dans
`out/images/<image>/screen.ppm`.

## Scénarios

Une image disque peut aussi avoir des `[[scenario]]` : plusieurs démarrages dans une même exécution de
QEMU, l'invité redémarrant de lui-même, chaque scénario ayant des `steps` ordonnées qui doivent toutes
atteindre la console dans l'ordre. Ils testent les mises à jour et les rollbacks, et
[Mises à jour et rollback](Updates-fr#les-scénarios) les décrit.

## Quand un test échoue

forge affiche la ligne qui l'a fait échouer, ou l'étape qu'il attendait lors du timeout, et le chemin
du log. Lire le log par la fin suffit généralement : `boot-check` affiche les units en échec avec leurs
propres mots.
