# Premiers pas

> 🌐 Cette page en : [English](GettingStarted) · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · **Français** · [Deutsch](GettingStarted-de)

## Ce dont vous avez besoin

- **Docker.** Tout le reste (les compilateurs croisés, Rust, meson, QEMU, le firmware UEFI) tourne
  dans le conteneur de build, la [toolbox](Toolbox-fr).
- Environ **20 Go** libres pour les téléchargements, les paquets et les images, et une machine avec au
  moins 16 Go de mémoire : les builds tournent dans un tmpfs de 12 Go à l'intérieur du conteneur.

L'hôte peut être un Mac Apple Silicon. La toolbox tourne nativement sur l'architecture de l'hôte et
compile en croisé vers x86_64, ce qui est bien plus rapide que d'émuler x86_64.

## Récupérer les sources

```bash
git clone git@github.com:eQuantic/equantic-os.git
```

```bash
cd equantic-os
```

## Le premier build

```bash
./eqos test minimal
```

La première exécution construit l'image de la toolbox, puis chaque composant dont l'image `minimal` a
besoin : le kernel Linux, glibc et busybox. Cela prend du temps la première fois (le kernel et glibc en
sont l'essentiel). Ensuite forge les empaquette dans un initramfs, le démarre dans QEMU et surveille la
console série :

```
  test    equanticos.test=1
          | EQUANTICOS_BOOT_OK ...
  step 1/1  EQUANTICOS_BOOT_OK ...
  PASS
```

`PASS` signifie que l'image a affiché son marqueur de réussite puis s'est éteinte d'elle-même. Tout le
reste (un kernel panic, un marqueur d'échec, un timeout) fait échouer la commande avec la ligne qui
l'a fait échouer.

Une deuxième exécution prend quelques secondes : un composant n'est reconstruit que lorsque sa recette
ou quelque chose dont il dépend change ([comment cela est décidé](Recipes-fr#la-clé-de-build)).

## Les autres images

| Image | Ce qu'elle démarre | Première exécution |
|---|---|---|
| `minimal` | un script shell busybox comme PID 1, depuis un initramfs | kernel, glibc, busybox |
| `base` | systemd comme PID 1, depuis un initramfs | ajoute util-linux, systemd et dbus-broker |
| `disk` | un disque GPT via UEFI, avec des slots `/usr` A/B, puis les scénarios de mise à jour | ajoute TLS, curl, GnuPG ; environ 5 minutes de démarrages |
| `desktop` | `base` plus le compositeur et un client Wayland, pilotés au pointeur et vérifiés sur l'écran | ajoute Mesa, libinput, xkbcommon, seatd et le compositeur (Rust) |

```bash
./eqos test base
```

```bash
./eqos test disk
```

[Images](Images-fr) décrit chacune d'elles, et [Tests](Testing-fr) ce que vérifie chaque test.

## En démarrer une vous-même

```bash
./eqos run base
```

La console série arrive dans votre terminal. En dehors d'un démarrage de test, il y a un shell root
dessus. `Ctrl-A X` quitte QEMU.

`./eqos run disk` démarre l'image disque pour de bon : contrairement à un démarrage de test, ce qui
change sur le disque reste.

### Essayer le bureau

```bash
./eqos run desktop --display
```

Avant le démarrage, la commande affiche l'adresse de l'écran et un mot de passe créé pour ce
démarrage. Sur un Mac, lancez la ligne `open` qu'elle affiche : l'écran s'ouvre dans Partage d'écran.
Ailleurs, n'importe quelle visionneuse VNC fait l'affaire. Une fois que le journal du démarrage a fait
défiler ces lignes hors de vue, `./eqos screen` dans un autre terminal rouvre l'écran.

Le bureau montre sa barre supérieure, son dock et deux fenêtres à essayer : faites-en glisser une par
sa barre, ancrez-la sur un côté ou dans un coin, redimensionnez-la depuis un bord, réduisez-la dans le
dock et ramenez-la. Fermer une fenêtre met fin à son application jusqu'au prochain démarrage. La
console reste dans le terminal, avec son shell root, et `Ctrl-A X` quitte QEMU.

## Où les choses atterrissent

Tout ce que fait forge va dans `out/`, qui n'est jamais commité :

| Chemin | Quoi |
|---|---|
| `out/sources/` | les tarballs de sources téléchargés, conservés après le premier téléchargement |
| `out/pkgs/` | les paquets construits, `<name>-<key>.tar.zst` |
| `out/logs/` | la sortie complète du dernier build de chaque recette |
| `out/images/<image>/` | le kernel, l'initramfs ou le disque, les logs de démarrage et les captures d'écran |
| `out/keys/` | les clés de signature de développement et la CA de test ([Mises à jour et rollback](Updates-fr#clés)) |

Quand une recette échoue, forge affiche les dernières lignes de son log, et le log complet se trouve
dans `out/logs/<recipe>.log`.

## Ensuite

Le [Tutoriel](Tutorial-fr) ajoute un composant au système et le prouve par un démarrage.
