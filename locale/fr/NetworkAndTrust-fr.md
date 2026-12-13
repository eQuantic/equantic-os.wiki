# Réseau et confiance

> 🌐 Cette page en : [English](NetworkAndTrust) · [Português](NetworkAndTrust-pt-BR) · [Español](NetworkAndTrust-es) · **Français** · [Deutsch](NetworkAndTrust-de)

## Le réseau

**systemd-networkd** configure les réseaux filaires avec DHCP, à partir de
`/usr/lib/systemd/network/89-equanticos-ethernet.network`. Le Wi-Fi vient avec le jalon matériel.

**systemd-resolved** répond aux résolutions de noms. `/etc/nsswitch.conf` lui envoie les résolutions
d'hôtes via `nss-resolve`, avec `nss-myhostname` pour le nom de la machine elle-même. systemd est
construit avec `-Ddns-servers=`, il n'y a donc **aucun serveur DNS de repli** intégré : la machine
interroge uniquement les serveurs que lui donne son réseau, jamais un tiers que personne n'a choisi.

Le démarrage n'attend jamais le réseau : `systemd-networkd-wait-online` est désactivé par
`10-equanticos.preset`. Tout ce qui a besoin du réseau l'attend lui-même, comme le fait `boot-check`
dans l'image `disk` (`expect-network`, jusqu'à 30 secondes pour une adresse).

## À qui HTTPS fait confiance

curl, par lequel systemd-sysupdate télécharge, est construit avec OpenSSL et fait confiance à :

- **L'ensemble de CA de Mozilla**, la recette `ca-certificates`, tel qu'extrait par le projet curl,
  installé dans `/usr/share/ca-certificates/ca-bundle.crt`. Il vit dans `/usr`, donc chaque mise à jour
  de l'OS le rafraîchit.
- **Tout ce qui se trouve dans `/etc/ssl/certs`**, les ajouts propres à la machine, qui survivent aux
  mises à jour.

Les tests de mise à jour utilisent la seconde : `scenario-step` place la CA de test, arrivée chez
l'invité comme credential systemd, dans `/etc/ssl/certs` et y exécute `openssl rehash`.

## Qui fait confiance aux mises à jour

HTTPS dit seulement que les octets viennent du serveur nommé dans l'URL. L'authenticité d'une release
est décidée par son manifeste signé, contre les clés de `/usr/lib/systemd/import-pubring.pgp`
([Mises à jour et rollback](Updates-fr#clés)). Un serveur compromis, ou une CA qui a émis un certificat
qu'elle n'aurait pas dû émettre, ne peut toujours rien installer.
