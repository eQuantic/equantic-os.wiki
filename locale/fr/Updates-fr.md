# Mises à jour et rollback

> 🌐 Cette page en : [English](Updates) · [Português](Updates-pt-BR) · [Español](Updates-es) · **Français** · [Deutsch](Updates-de)

eQuanticOS met à jour tout l'OS d'un coup. Une nouvelle version est écrite à côté de celle qui tourne,
démarrée, et conservée seulement si elle démarre proprement. Sinon, la machine revient seule à la
version précédente, sans personne au clavier.

## Une release

Une release est constituée de deux fichiers pour une version, servis en HTTPS à côté d'un manifeste signé :

| Fichier | Quoi |
|---|---|
| `equanticos_<version>.usr-x86-64.raw` | l'image erofs de `/usr` |
| `equanticos_<version>.efi` | l'UKI qui la démarre |
| `SHA256SUMS` | le sha256 de chaque fichier du dossier |
| `SHA256SUMS.gpg` | une signature OpenPGP détachée de `SHA256SUMS` |

L'emplacement de production est `https://updates.equantic.tech/os/x86-64/`.

## Installer une version

**systemd-sysupdate** fait le travail, piloté par deux fichiers de transfert dans
`/usr/lib/sysupdate.d/` :

- `10-usr.transfer` écrit l'image `/usr` dans une partition usr : celle qui porte le label `_empty`, ou
  la plus ancienne version, **jamais** celle qui tourne (`ProtectVersion=%A`).
- `20-uki.transfer` écrit l'UKI dans `EFI/Linux/` de l'ESP, sous le nom `equanticos_<version>+3-0.efi` :
  trois essais restants, aucun dépensé. Il garde deux UKI, cette version et la précédente.

Les deux ont `Verify=yes`. Avant de télécharger quoi que ce soit d'autre, sysupdate récupère
`SHA256SUMS` et sa signature et vérifie la signature avec gpg contre
`/usr/lib/systemd/import-pubring.pgp`, les clés de la version qui tourne. Ensuite chaque fichier qu'il
télécharge doit correspondre au manifeste. Une mauvaise signature l'arrête avant qu'une image soit
récupérée ; un fichier qui ne correspond pas l'arrête avant l'écriture de l'UKI, de sorte que rien ne
démarrera le `/usr` partiel.

Pendant qu'une partition est écrite, son type GPT est un type « partiel » dérivé que rien ne monte. Un
téléchargement échoué la laisse ainsi, et l'exécution suivante la récupère.

## Comptage des démarrages

Une nouvelle version arrive avec trois essais dans le nom de fichier de son UKI. À partir de là, le
chargeur de démarrage et deux units décident de son sort :

1. systemd-boot démarre l'entrée la plus récente qui a encore des essais, et en dépense un en
   renommant le fichier (`+3-0` devient `+2-1`).
2. `boot-complete.target` n'est atteint que lorsque le propre `systemd-boot-check-no-failures.service`
   de systemd réussit : aucune unit n'a échoué. Il interroge le PID 1 via le bus système, que fait
   tourner dbus-broker.
3. Quand il est atteint, `systemd-bless-boot` retire le compteur (`equanticos_0.2.efi`) : la version est
   conservée pour de bon.
4. Une version dont les démarrages ne se terminent jamais épuise ses essais
   (`equanticos_0.2+0-3.efi`), et systemd-boot la classe derrière la version précédente, qui démarre de
   nouveau.

L'UKI est installée en écriture exprès (`Mode=0644`) : systemd-boot ne compte pas les essais sur un
fichier en lecture seule.

## Rien ne tourne sans demande

systemd livre des timers qui cherchent des mises à jour et redémarrent dessus. Aucune image ne les
active : chaque unit est désactivée sauf si un preset la nomme ([Images](Images-fr#presets)). Quand les
mises à jour s'exécutent, et comment on le demande à une personne, fera partie du bureau.

## Clés

La signature du manifeste est la racine de confiance des mises à jour. forge garde les clés qu'il fait
dans `out/keys/`, qui n'est jamais commité :

| Fichier | Rôle |
|---|---|
| `release.secret.pgp` | signe les manifestes de release ; sa moitié publique devient l'`import-pubring.pgp` de chaque image |
| `untrusted.secret.pgp` | une clé en laquelle aucune image n'a confiance, pour le scénario `untrusted-signature` |
| `tls/` | la CA de test et le certificat du serveur de mise à jour de test (pour `10.0.2.2`) |

`release.secret.pgp` est une **clé de développement**, créée au premier build sur la machine du
développeur. Une release destinée à d'autres doit être signée avec une clé conservée hors des machines
de développement (dans les secrets du pipeline de release, par exemple), et livrer à la place la moitié
publique de cette clé.

Les homes gpg que forge utilise vivent dans le tmpfs de build, jamais sur le disque de l'hôte :
gpg-agent a besoin d'un socket, et rien de la clé ne doit y rester.

## Les scénarios

Les `[[scenario]]` de l'image `disk` testent tout ce qui précède. Chacun est une exécution de QEMU où
l'invité redémarre de lui-même, avec un serveur HTTPS dans la toolbox qui sert des releases que forge a
construites pour lui. L'invité voit le serveur comme `10.0.2.2`, et apprend son URL et la CA de test via
des credentials systemd sur SMBIOS, de sorte que l'image testée est l'image qui est livrée : rien en
elle ne pointe vers le serveur de test.

| Scénario | Prouve |
|---|---|
| `update` | 0.1 installe 0.2, le démarre, et 0.2 est « blessed » |
| `rollback` | une 0.2 avec une unit qui échoue toujours est abandonnée après trois démarrages, et 0.1 est de retour |
| `untrusted-signature` | un manifeste signé par une clé en laquelle l'image n'a pas confiance est refusé avant tout téléchargement ; le slot B reste `_empty` |
| `corrupt-download` | une image `/usr` modifiée après la signature échoue à son checksum ; aucune UKI n'est écrite, et le slot B garde le type partiel |

```toml
[[scenario]]
name = "untrusted-signature"
releases = [{ version = "0.2" }]
signing_key = "untrusted"
steps = [
    "state=running usr=erofs:equanticos_0.1",
    "EQUANTICOS_UPDATE_REFUSED stage=check running=0.1 ukis=equanticos_0.1.efi slots=_empty equanticos_0.1",
]
fail = ["EQUANTICOS_UPDATE installed", "EQUANTICOS_BOOT_FAIL", "Kernel panic"]
timeout_secs = 900
```

| Champ | Signification |
|---|---|
| `releases` | versions que forge construit et sert ; chacune peut ajouter des `overlays` (la release du rollback ajoute une unit qui échoue toujours) |
| `signing_key` | `release` (par défaut, de confiance) ou tout autre nom, une clé que l'image n'a jamais vue |
| `corrupt` | change un octet au milieu de chaque image `/usr` après la signature |
| `steps` | textes qui doivent atteindre la console dans cet ordre, à travers tous les démarrages |
| `fail` | n'importe lequel de ceux-ci met fin au scénario aussitôt |

Dans un démarrage de scénario, `boot-check` passe la main à `/usr/lib/equanticos/scenario-step`, qui
installe la CA de test, pointe sysupdate vers le serveur de test, l'exécute, et rapporte ce qui s'est
passé en une ligne : `EQUANTICOS_UPDATE installed=<version>`,
`EQUANTICOS_UPDATE_REFUSED stage=<check|install> ...` avec les UKI et les slots qu'il voit, ou
`EQUANTICOS_ROLLBACK_OK` une fois que systemd-boot est revenu en arrière.
