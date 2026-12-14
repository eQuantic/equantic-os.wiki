# Processus de démarrage

> 🌐 Cette page en : [English](BootProcess) · [Português](BootProcess-pt-BR) · [Español](BootProcess-es) · **Français** · [Deutsch](BootProcess-de)

Cette page suit l'image `disk` de la mise sous tension jusqu'à un système en fonctionnement. C'est le
chemin que prendra l'OS sur du vrai matériel. Les images initramfs (`minimal`, `base`, `desktop`)
sautent la première moitié : QEMU charge directement leur kernel et leur initramfs, et systemd démarre
depuis l'initramfs comme PID 1.

## La chaîne

```
UEFI firmware
 └─ systemd-boot          EFI/BOOT/BOOTX64.EFI on the ESP
     └─ UKI               EFI/Linux/equanticos_<version>.efi
         ├─ kernel
         ├─ initrd        systemd, udev, mount tools
         └─ cmdline       mount.usr=PARTLABEL=equanticos_<version> ...
             └─ systemd in the initrd: mounts / and /usr, switches root
                 └─ systemd, PID 1 of the real system
```

### 1. Firmware

L'UEFI lit la GPT, trouve la partition système EFI (ESP) et exécute son chargeur de repli,
`EFI/BOOT/BOOTX64.EFI`, qui est systemd-boot. Dans QEMU, le firmware est OVMF ; son stockage de
variables vit à côté du disque (`out/images/disk/efivars.fd`), de sorte que les entrées de démarrage
persistent d'une exécution à l'autre comme sur une vraie machine.

### 2. systemd-boot

`loader/loader.conf` dit `timeout 0` et `editor no` : pas de menu, pas d'édition de la ligne de
commande. systemd-boot liste les UKI de `EFI/Linux/`, les trie par version, et démarre la plus récente
qui a encore des essais ([comptage des démarrages](Updates-fr#comptage-des-démarrages)). Il laisse son
nom dans la variable EFI `LoaderInfo`, ce qui permet à `boot-check` de savoir que la machine a bien
démarré par lui.

### 3. L'UKI

Une **unified kernel image** est un seul exécutable EFI qui contient le kernel, l'initrd, la ligne de
commande du kernel et `os-release`, construit par le `ukify` de systemd autour du stub EFI de systemd.
Comme la ligne de commande est à l'intérieur, on ne peut pas convaincre une UKI de monter autre chose,
et l'UKI de chaque version nomme son propre `/usr` :

```
root=PARTLABEL=equanticos-root rootfstype=ext4 rw
mount.usr=PARTLABEL=equanticos_0.1 mount.usrfstype=erofs mount.usrflags=ro
console=ttyS0 panic=-1
```

Changer de version, c'est donc démarrer une autre UKI, et quitter une mauvaise version, c'est démarrer
l'ancienne.

Les démarrages de test ajoutent à la ligne de commande via SMBIOS (`io.systemd.stub.kernel-cmdline-extra`),
que le stub ajoute à la suite tant que Secure Boot est désactivé. Les mêmes chaînes SMBIOS transportent
des credentials systemd (`io.systemd.credential.binary:<name>=<base64>`), que les tests de mise à jour
utilisent pour donner à l'invité l'adresse du serveur de mise à jour.

### 4. L'initrd

L'initrd est petit et n'a qu'une tâche : trouver les partitions racine et `/usr`, les monter, et passer
la main. Il contient glibc, les bibliothèques d'util-linux, busybox et systemd, avec `/init` lié à
systemd et `/etc/initrd-release` qui dit à systemd que c'est un initrd. udev crée
`/dev/disk/by-partlabel/*` (il lit les labels via libblkid), systemd monte `/sysroot` et
`/sysroot/usr` à partir des labels de la ligne de commande, et change de racine.

L'initrd a besoin d'utilisateurs et de groupes que ses units nomment (`systemd-journal`, ...). Rien n'y
tourne pour les créer, donc le build écrit son `/etc/passwd` et son `/etc/group` avec le
`systemd-sysusers --root` de la toolbox, qui ne fait que lire `sysusers.d` et écrire des fichiers.

### 5. Le système en fonctionnement

systemd, désormais PID 1 du vrai système, démarre `multi-user.target` :

- `/` est la partition racine ext4 : `/etc`, `/var`, `/home`.
- `/usr` est le slot erofs en lecture seule que l'UKI a nommé : tout l'OS.
- `systemd-gpt-auto-generator` trouve l'ESP et la monte sur `/boot`.
- systemd-networkd et systemd-resolved montent le réseau ([Réseau et confiance](NetworkAndTrust-fr)).
- dbus-broker fait tourner le bus système, et logind démarre dessus.
- `systemd-boot-check-no-failures.service` s'exécute avant `boot-complete.target`, qui décide si ce
  démarrage compte ([Mises à jour et rollback](Updates-fr#comptage-des-démarrages)).
- Dans un démarrage de test, `boot-check` rapporte l'état et éteint la machine
  ([Tests](Testing-fr#boot-check)).

## Premier démarrage

La partition racine sort du build avec seulement ce que les overlays ont mis dans `/etc`. Au premier
démarrage, systemd applique les presets ([Images](Images-fr#presets)), écrit `/etc/machine-id`, et crée
les utilisateurs à partir de `sysusers.d`. `systemd-firstboot` est masqué : ses questions (locale,
fuseau horaire, mot de passe root) seront l'onboarding d'eQuanticOS.
