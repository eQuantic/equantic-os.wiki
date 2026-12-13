# Updates und Rollback

> 🌐 Diese Seite auf: [English](Updates) · [Português](Updates-pt-BR) · [Español](Updates-es) · [Français](Updates-fr) · **Deutsch**

eQuanticOS aktualisiert das gesamte Betriebssystem auf einmal. Eine neue Version wird neben die
laufende geschrieben, gebootet und nur behalten, wenn sie sauber bootet. Tut sie das nicht, kehrt der
Rechner von selbst zur vorherigen Version zurück, ohne dass jemand an der Tastatur sitzt.

## Ein Release

Ein Release besteht aus zwei Dateien für eine Version, ausgeliefert über HTTPS neben einem signierten Manifest:

| Datei | Was |
|---|---|
| `equanticos_<version>.usr-x86-64.raw` | das erofs-Image von `/usr` |
| `equanticos_<version>.efi` | das UKI, das es bootet |
| `SHA256SUMS` | der sha256 jeder Datei im Ordner |
| `SHA256SUMS.gpg` | eine abgetrennte OpenPGP-Signatur von `SHA256SUMS` |

Der Produktionsort ist `https://updates.equantic.tech/os/x86-64/`.

## Eine Version installieren

**systemd-sysupdate** erledigt die Arbeit, gesteuert von zwei Transfer-Dateien in
`/usr/lib/sysupdate.d/`:

- `10-usr.transfer` schreibt das `/usr`-Image in eine usr-Partition: die mit dem Label `_empty` oder
  die älteste Version, **nie** die laufende (`ProtectVersion=%A`).
- `20-uki.transfer` schreibt das UKI in `EFI/Linux/` der ESP, als `equanticos_<version>+3-0.efi`: drei
  Versuche übrig, keiner verbraucht. Es behält zwei UKIs, diese Version und die davor.

Beide haben `Verify=yes`. Bevor es irgendetwas anderes herunterlädt, holt sysupdate `SHA256SUMS` und
dessen Signatur und prüft die Signatur mit gpg gegen `/usr/lib/systemd/import-pubring.pgp`, die
Schlüssel der laufenden Version. Dann muss jede heruntergeladene Datei zum Manifest passen. Eine
schlechte Signatur stoppt es, bevor ein Image geholt wird; eine Datei, die nicht passt, stoppt es,
bevor das UKI geschrieben wird, sodass nichts das unvollständige `/usr` bootet.

Während eine Partition geschrieben wird, ist ihr GPT-Typ ein abgeleiteter „partial“-Typ, den nichts
einhängt. Ein fehlgeschlagener Download lässt sie so zurück, und der nächste Lauf holt sie sich
zurück.

## Boot-Zählung

Eine neue Version kommt mit drei Versuchen im Dateinamen ihres UKI an. Von da an entscheiden der
Bootloader und zwei Units über ihr Schicksal:

1. systemd-boot bootet den neuesten Eintrag mit übrigen Versuchen und verbraucht einen, indem es die
   Datei umbenennt (`+3-0` wird zu `+2-1`).
2. `boot-complete.target` wird nur erreicht, wenn `equanticos-health-check.service` erfolgreich ist:
   keine Unit ist gescheitert. (Das eigene `systemd-boot-check-no-failures` von systemd fragt über
   D-Bus, den das Image noch nicht hat.)
3. Wird es erreicht, entfernt `systemd-bless-boot` den Zähler (`equanticos_0.2.efi`): Die Version wird
   endgültig behalten.
4. Eine Version, deren Boots nie abgeschlossen werden, geht die Versuche aus
   (`equanticos_0.2+0-3.efi`), und systemd-boot sortiert sie hinter die vorherige Version, die wieder
   bootet.

Das UKI wird absichtlich beschreibbar installiert (`Mode=0644`): systemd-boot zählt Versuche bei einer
schreibgeschützten Datei nicht.

## Nichts läuft ungefragt

systemd liefert Timer mit, die nach Updates suchen und in sie neu starten. Kein Image aktiviert sie:
Jede Unit ist deaktiviert, sofern kein Preset sie nennt ([Images](Images-de#presets)). Wann Updates
laufen und wie ein Mensch gefragt wird, wird Teil des Desktops sein.

## Schlüssel

Die Signatur des Manifests ist die Vertrauenswurzel für Updates. forge hält die Schlüssel, die es
erzeugt, in `out/keys/`, das nie committet wird:

| Datei | Rolle |
|---|---|
| `release.secret.pgp` | signiert Release-Manifeste; ihre öffentliche Hälfte wird zum `import-pubring.pgp` jedes Images |
| `untrusted.secret.pgp` | ein Schlüssel, dem kein Image vertraut, für das Szenario `untrusted-signature` |
| `tls/` | die Test-CA und das Zertifikat des Test-Update-Servers (für `10.0.2.2`) |

`release.secret.pgp` ist ein **Entwicklungsschlüssel**, beim ersten Build auf dem Rechner der
Entwicklerin oder des Entwicklers erzeugt. Ein Release für andere muss mit einem Schlüssel signiert
werden, der nicht auf Entwicklerrechnern liegt (etwa in den Secrets der Release-Pipeline), und statt
des Entwicklungsschlüssels die öffentliche Hälfte dieses Schlüssels ausliefern.

Die gpg-Homes, die forge verwendet, liegen im Build-tmpfs, nie auf der Platte des Hosts: gpg-agent
braucht einen Socket, und nichts vom Schlüssel soll dort bleiben.

## Die Szenarien

Die `[[scenario]]` des Images `disk` testen alles oben Genannte. Jedes ist ein QEMU-Lauf, in dem der
Gast sich selbst neu startet, mit einem HTTPS-Server in der Toolbox, der von forge dafür gebaute
Releases ausliefert. Der Gast sieht den Server als `10.0.2.2` und erfährt seine URL und die Test-CA
über systemd-Credentials per SMBIOS, sodass das getestete Image das ausgelieferte Image ist: Nichts
darin verweist auf den Test-Server.

| Szenario | Beweist |
|---|---|
| `update` | 0.1 installiert 0.2, bootet es, und 0.2 wird gesegnet (blessed) |
| `rollback` | ein 0.2 mit einer Unit, die immer scheitert, wird nach drei Boots verworfen, und 0.1 ist zurück |
| `untrusted-signature` | ein Manifest, das mit einem dem Image nicht vertrauten Schlüssel signiert ist, wird vor jedem Download abgelehnt; Slot B bleibt `_empty` |
| `corrupt-download` | ein nach dem Signieren verändertes `/usr`-Image scheitert an seiner Checksumme; es wird kein UKI geschrieben, und Slot B behält den Partial-Typ |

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

| Feld | Bedeutung |
|---|---|
| `releases` | Versionen, die forge baut und ausliefert; jede kann `overlays` hinzufügen (das Rollback-Release fügt eine Unit hinzu, die immer scheitert) |
| `signing_key` | `release` (der Standard, vertraut) oder ein beliebiger anderer Name, ein Schlüssel, den das Image nie gesehen hat |
| `corrupt` | nach dem Signieren ein Byte in der Mitte jedes `/usr`-Images ändern |
| `steps` | Texte, die in dieser Reihenfolge über alle Boots hinweg die Konsole erreichen müssen |
| `fail` | jeder davon beendet das Szenario sofort |

In einem Szenario-Boot übergibt `boot-check` an `/usr/lib/equanticos/scenario-step`, das die Test-CA
installiert, sysupdate auf den Test-Server richtet, es ausführt und in einer Zeile meldet, was
geschah: `EQUANTICOS_UPDATE installed=<version>`, `EQUANTICOS_UPDATE_REFUSED stage=<check|install> ...`
mit den UKIs und den Slots, die es sieht, oder `EQUANTICOS_ROLLBACK_OK`, sobald systemd-boot
zurückgegangen ist.
