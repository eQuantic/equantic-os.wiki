# Netzwerk und Vertrauen

> 🌐 Diese Seite auf: [English](NetworkAndTrust) · [Português](NetworkAndTrust-pt-BR) · [Español](NetworkAndTrust-es) · [Français](NetworkAndTrust-fr) · **Deutsch**

## Das Netzwerk

**systemd-networkd** konfiguriert kabelgebundene Netzwerke mit DHCP, aus
`/usr/lib/systemd/network/89-equanticos-ethernet.network`. WLAN kommt mit dem Hardware-Meilenstein.

**systemd-resolved** beantwortet Namensauflösungen. `/etc/nsswitch.conf` leitet Host-Abfragen über
`nss-resolve` dorthin, mit `nss-myhostname` für den eigenen Namen des Rechners. systemd wird mit
`-Ddns-servers=` gebaut, sodass **keine Fallback-DNS-Server** eingebaut sind: Der Rechner fragt nur
die Server, die sein Netzwerk ihm gibt, nie einen Dritten, den niemand gewählt hat.

Der Boot wartet nie auf das Netzwerk: `systemd-networkd-wait-online` ist durch `10-equanticos.preset`
deaktiviert. Was das Netzwerk braucht, wartet selbst darauf, wie `boot-check` es im Image `disk` tut
(`expect-network`, bis zu 30 Sekunden auf eine Adresse).

## Wem HTTPS vertraut

curl, über das systemd-sysupdate herunterlädt, wird mit OpenSSL gebaut und vertraut:

- **Mozillas CA-Set**, das Rezept `ca-certificates`, wie vom curl-Projekt extrahiert, installiert unter
  `/usr/share/ca-certificates/ca-bundle.crt`. Es liegt in `/usr`, sodass jedes Betriebssystem-Update
  es auffrischt.
- **Allem in `/etc/ssl/certs`**, den eigenen Ergänzungen des Rechners, die Updates überdauern.

Die Update-Tests nutzen das Zweite: `scenario-step` legt die Test-CA, die als systemd-Credential beim
Gast ankam, in `/etc/ssl/certs` ab und führt dort `openssl rehash` aus.

## Wem Updates vertrauen

HTTPS sagt nur, dass die Bytes vom Server stammen, der in der URL genannt ist. Ob ein Release echt ist,
entscheidet sein signiertes Manifest, gegen die Schlüssel in `/usr/lib/systemd/import-pubring.pgp`
([Updates](Updates-de#schlüssel)). Ein kompromittierter Server oder eine CA, die ein Zertifikat
ausgestellt hat, das sie nicht hätte ausstellen dürfen, kann trotzdem nichts installieren.
