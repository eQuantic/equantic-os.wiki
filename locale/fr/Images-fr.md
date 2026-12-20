# Images

> 🌐 Cette page en : [English](Images) · [Português](Images-pt-BR) · [Español](Images-es) · **Français** · [Deutsch](Images-de)

Une **image** est un système amorçable fait de paquets : `images/<name>/image.toml` dit quelles
recettes y entrent, dans quel ordre, avec quels fichiers par-dessus et quelle ligne de commande du
kernel, et comment son démarrage est testé.

## Les images

| Image | PID 1 | Démarre depuis | Son test réussit quand |
|---|---|---|---|
| `minimal` | un script shell busybox | initramfs | `/init` exécute glibc lui-même |
| `base` | systemd | initramfs | `systemctl is-system-running --wait` dit `running` : aucune unit en échec, et le bus système et logind tournent |
| `disk` | systemd | un disque GPT, via UEFI | comme `base`, plus `/usr` est en erofs depuis un slot usr, la racine est en ext4, systemd-boot l'a démarré et le DHCP a donné une adresse ; puis ses [scénarios de mise à jour](Updates-fr#les-scénarios) |
| `desktop` | systemd | initramfs | comme `base`, plus [le compositeur](Graphics-fr) dans une session logind sur seat0 et le VT 1, qui dessine avec OpenGL ES, sa barre supérieure et son dock sur du verre, leur teinte suivant ce qu'il y a derrière eux, les fenêtres de trois clients (wl_shm, linux-dmabuf, EGL) dans ses cadres, le pointeur et le clic, le passage d'une application à l'autre depuis le dock, deux fenêtres côte à côte depuis l'assistant d'ancrage, redimensionnées ensemble par le côté qu'elles partagent, et une fenêtre déplacée, fermée, ancrée sur une moitié et un quart puis ressortie par glissement, attirée contre un côté avec son repère puis écartée par glissement avec Alt maintenu, réduite dans le dock puis ramenée, agrandie et restaurée, placée depuis le menu de la fenêtre sur son contrôle d'agrandissement et avec les touches de Super, chacun vérifié sur l'écran |

Chacune s'appuie sur celle du dessus, et chacune existe parce qu'elle prouve quelque chose que les
autres ne prouvent pas.

## image.toml

```toml
name = "base"
kernel = "linux"
# busybox before systemd: where both ship a tool (init, poweroff, halt...)
# systemd's must win.
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Champ | Signification |
|---|---|
| `name` | doit être le nom du dossier |
| `kernel` | la recette qui installe `/boot/vmlinuz` |
| `packages` | recettes décompressées dans le système de fichiers racine, **dans cet ordre** : un paquet plus tardif écrase les fichiers d'un précédent |
| `cmdline` | la ligne de commande du kernel ; dans une image disque, `@VERSION@` devient la version de l'image |
| `overlays` | dossiers, relatifs à `images/`, copiés par-dessus le système de fichiers racine dans l'ordre ; par défaut, l'`overlay/` propre à l'image |
| `strip_dev` | retire les en-têtes, les bibliothèques statiques et les fichiers objet, les pages man et info, et la documentation |
| `[disk]` | présent pour une [image disque GPT](DiskLayout-fr) ; absent pour un kernel et un initramfs |
| `[test]` | le test à un seul démarrage ([Tests](Testing-fr)) |
| `[[scenario]]` | tests à plusieurs démarrages d'une image disque ([Mises à jour et rollback](Updates-fr#les-scénarios)) |

Chaque dépendance d'un paquet listé est construite, mais seuls les paquets listés entrent dans l'image.
Une bibliothèque dont un paquet a besoin à l'exécution doit être listée aussi : l'image `disk` liste
zlib, xz, OpenSSL et curl parce que systemd-sysupdate les charge.

## Overlays

Un overlay est un arbre de fichiers copié par-dessus le système de fichiers racine après les paquets :
units, presets, scripts, configuration. Les images les partagent : `disk` et `desktop` partent toutes
deux de `base/overlay` et ajoutent le leur.

forge vérifie chaque script shell d'un overlay avec `sh -n` avant de le copier : un script qui ne se
parse pas fait échouer le build, au lieu d'échouer au démarrage et de laisser un test attendre la fin de
son délai.

Une image ne contient que du code x86_64. Une fois ses paquets et ses overlays en place, forge lit
l'en-tête de chaque fichier du système de fichiers racine et échoue quand un fichier ELF est construit
pour une autre machine, en le nommant : un outil construit pour la machine de build (`llvm-native`) ou
une bibliothèque de la toolbox arriverait sinon dans l'image et n'échouerait que quand quelque chose
l'exécute. Le firmware des périphériques, sous `/usr/lib/firmware`, est laissé de côté : c'est du code
pour les processeurs des périphériques eux-mêmes.

Ce que contient `base/overlay` :

| Fichier | Pourquoi |
|---|---|
| `/init` | un lien vers systemd, pour démarrer depuis un initramfs |
| `etc/systemd/system/default.target` | `multi-user.target` |
| `getty.target`, `systemd-firstboot.service` | masqués : il n'y a pas encore d'`agetty`, et les questions du premier démarrage seront l'onboarding d'eQuanticOS |
| `equanticos-console.service` | un shell root sur la console série, hors démarrages de test |
| `equanticos-boot-check.service` et `usr/lib/equanticos/boot-check` | rapporte l'état du démarrage sur la console ([Tests](Testing-fr#boot-check)) |
| `usr/lib/systemd/system-preset/` | quelles units sont activées ([ci-dessous](#presets)) |
| `usr/lib/systemd/network/89-equanticos-ethernet.network` | DHCP sur les réseaux filaires ([Réseau et confiance](NetworkAndTrust-fr)) |
| `etc/nsswitch.conf` | résolution de noms via systemd-resolved |

Ce qu'ajoute `desktop/overlay` :

| Fichier | Pourquoi |
|---|---|
| `etc/equanticos/expect-desktop` | les faits de bureau de `boot-check`, dans un démarrage de test ([Tests](Testing-fr#boot-check)) |
| `multi-user.target.wants/eqos-compositor.service` | le compositeur se lance à chaque démarrage |
| `equanticos-session.service` | hors démarrage de test, une fois le compositeur prêt, remet son socket Wayland au gestionnaire utilisateur de la session et y démarre `equanticos-session.target` |
| `etc/systemd/user/equanticos-session.target` | la target propre à la session : elle se lie à `graphical-session.target` et veut `xdg-desktop-autostart.target` |
| `etc/xdg/autostart/eqos-probe-client.desktop`, `eqos-probe-dmabuf.desktop` | les fenêtres qu'ouvre un démarrage interactif, transformées en units utilisateur par le générateur d'autostart XDG de systemd : celle du probe logiciel, puis celle du probe dma-buf |
| `etc/systemd/user/app-eqos\x2dprobe\x2ddmabuf@autostart.service.d/` | ouvre la fenêtre dma-buf une fois la fenêtre logicielle dessinée, pour qu'elle arrive au-dessus de la plus grande |

Ainsi, `./eqos run desktop --display` ([Commandes](Commands-fr#run)) montre la barre supérieure, le
dock avec deux applications et leurs deux fenêtres. Un démarrage de test n'en lance aucune : ses
propres clients, lancés par `boot-check`, sont les seules fenêtres, dans l'ordre où le test les pilote.

### Presets

systemd active les units au premier démarrage à partir des presets, et il ne livre aucun `disable *`
final : sans lui, le premier démarrage activerait chaque unit qui a une section `[Install]`, y compris
les timers de mise à jour automatique et de redémarrage. `99-equanticos-default.preset` est ce
`disable *`, de sorte qu'une unit ne tourne que si un preset ou un overlay l'active.
`10-equanticos.preset` désactive `systemd-networkd-wait-online`, pour que le démarrage n'attende jamais
le réseau.

## Comment une image est assemblée

`./eqos image <name>` construit chaque paquet dont elle a besoin, puis :

- **Kernel et initramfs** (`minimal`, `base`, `desktop`) : les paquets et les overlays sont décompressés
  dans un arbre, qui devient `out/images/<name>/initramfs.cpio.gz` à côté de `vmlinuz`.
- **Disque** (`disk`) : le même arbre est séparé en `/usr` et le reste, `/usr` devient une image erofs,
  un initrd systemd et une UKI sont construits, et systemd-repart écrit un disque GPT,
  `out/images/disk/disk.raw`. [Organisation du disque](DiskLayout-fr) raconte tout.

Les outils qui écrivent des systèmes de fichiers (systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat,
systemd-sysusers) viennent de la toolbox. Ils ne font qu'écrire des fichiers ; aucun n'est livré dans
l'image.
