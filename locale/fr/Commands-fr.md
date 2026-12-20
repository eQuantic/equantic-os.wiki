# Commandes

> 🌐 Cette page en : [English](Commands) · [Português](Commands-pt-BR) · [Español](Commands-es) · **Français** · [Deutsch](Commands-de)

Chaque commande passe par `./eqos`, depuis la racine du dépôt. Il exécute forge dans la
[toolbox](Toolbox-fr) avec les mêmes arguments.

## list

```bash
./eqos list
```

Chaque recette avec sa version, et `built` quand le paquet de sa clé actuelle existe.

## build

```bash
./eqos build <recipe>...
```

Construit les recettes et tout ce dont elles dépendent, dans l'ordre des dépendances. Une recette dont
le paquet existe pour sa clé actuelle dit `cached` et est ignorée. Un échec affiche les 60 dernières
lignes du log ; le log complet est `out/logs/<recipe>.log`.

## image

```bash
./eqos image <image>
```

Construit chaque paquet dont l'image a besoin et l'assemble dans `out/images/<image>/` : `vmlinuz` et
`initramfs.cpio.gz`, ou `disk.raw` pour une image disque.

## run

```bash
./eqos run <image>
```

```bash
./eqos run <image> --display
```

Assemble l'image et la démarre avec la console série dans votre terminal. En dehors d'un démarrage de
test, les images systemd y donnent un shell root. `Ctrl-A X` quitte QEMU. Une image disque démarre pour
de bon : ce qui change sur le disque et dans les variables du firmware reste.

Avec `--display`, l'image reçoit aussi un écran, un clavier et une tablette (virtio-gpu, un clavier
virtio et une tablette virtio), et QEMU sert l'écran en VNC. Avant le démarrage, forge affiche
l'adresse et un mot de passe créé pour ce démarrage :

```text
  screen  vnc://localhost:5901  password k7mq2xae
          macOS: open 'vnc://:k7mq2xae@localhost:5901'
          later, from another terminal: ./eqos screen
```

Sur un Mac, la ligne `open` ouvre l'écran dans Partage d'écran ; n'importe quelle visionneuse VNC fait
l'affaire. `./eqos` publie le port sur le `127.0.0.1` de l'hôte seulement, et uniquement pour
`run --display` ([Toolbox](Toolbox-fr#comment-eqos-lexécute)). La console reste dans le terminal, et
`Ctrl-A X` quitte toujours QEMU.

## screen

```bash
./eqos screen
```

```bash
./eqos screen --url
```

Ouvre l'écran du démarrage que `run --display` sert, depuis un autre terminal, une fois que le journal
du démarrage a fait défiler hors de vue l'adresse affichée par forge. Elle s'exécute sur l'hôte
seulement : elle trouve le conteneur de la toolbox qui publie `EQOS_VNC_PORT`, y lit le mot de passe
du démarrage et ouvre `vnc://:<password>@localhost:<port>` dans Partage d'écran. Avec `--url`, ou sur
un hôte sans le `open` de macOS, elle affiche l'adresse à la place. Sans un tel démarrage en cours,
elle le dit et se termine avec le statut 1.

## test

```bash
./eqos test <image>
```

```bash
./eqos test <image> --only <boot|scenario>
```

Assemble l'image, la démarre sans affichage et ne réussit que lorsqu'elle affiche son marqueur de
réussite et s'éteint ; puis exécute chacun de ses scénarios. `--only boot` exécute le test à un seul
démarrage, `--only <name>` un scénario. Les logs et captures d'écran vont dans `out/images/<image>/`
([Tests](Testing-fr)).

## Environnement

| Variable | Défaut | Signification |
|---|---|---|
| `EQOS_WORK_SIZE` | `12g` | la taille du tmpfs de build |
| `EQOS_VNC_PORT` | `5901` | le port de l'hôte pour l'écran de `run --display`, sur `127.0.0.1` |
| `FORGE_UPDATE_GOLDENS` | non défini | `1` écrit l'image de référence de chaque étape d'écran à partir de l'écran au lieu de comparer ([Tests](Testing-fr#vérifier-lécran)) |

Dans un git worktree, `./eqos` construit dans le `out/` du checkout principal : les téléchargements,
les clés et les paquets, qui sont rangés par leurs clés de build, de sorte qu'un worktree réutilise
tout ce qui est déjà construit. Deux worktrees qui testent la même image en même temps partagent son
`out/images/<image>`.
