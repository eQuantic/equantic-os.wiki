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

Assemble l'image et la démarre avec la console série dans votre terminal. En dehors d'un démarrage de
test, les images systemd y donnent un shell root. `Ctrl-A X` quitte QEMU. Une image disque démarre pour
de bon : ce qui change sur le disque et dans les variables du firmware reste.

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
