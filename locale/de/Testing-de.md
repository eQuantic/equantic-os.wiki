# Tests

> 🌐 Diese Seite auf: [English](Testing) · [Português](Testing-pt-BR) · [Español](Testing-es) · [Français](Testing-fr) · **Deutsch**

**Der Beweis ist ein Boot.** Eine Änderung an einem Rezept, einem Image oder an forge ist fertig,
wenn `./eqos test <image>` besteht, nicht wenn sie kompiliert. Ein Test bootet das Image in QEMU,
headless, und liest seine serielle Konsole Zeile für Zeile. Er besteht nur, wenn das Image selbst
seinen Pass-Marker ausgibt und sich dann ausschaltet.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` führt einen Test eines Images aus: `boot` für den Single-Boot-Test oder den Namen eines
Szenarios.

## Der Single-Boot-Test

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Feld | Bedeutung |
|---|---|
| `pass` | der Boot besteht nur, wenn dieser Text die Konsole erreicht |
| `fail` | jeder dieser Texte auf der Konsole lässt den Boot sofort scheitern |
| `timeout_secs` | wie lange auf `pass` gewartet wird |
| `cmdline` | bei Test-Boots der Kernel-Kommandozeile hinzugefügt |
| `[test.display]` | prüft, was das Image auf seinen Bildschirm zeichnet ([unten](#den-bildschirm-prüfen)) |

Nach `pass` muss QEMU sauber beenden: Das Image schaltet sich selbst aus. Ein Test, der seinen Marker
erreicht, aber QEMU weiterlaufen lässt oder mit einem Fehler beendet, scheitert. Jede Zeile der
Konsole wird nach `out/images/<image>/boot.log` geschrieben.

Ein Disk-Image bootet mit `-snapshot`, sodass die Disk bleibt, wie sie gebaut wurde, und bekommt die
zusätzliche Kommandozeile über SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), weil seine
Kommandozeile in seinem UKI versiegelt ist.

## boot-check

`equanticos.test=1` auf der Kommandozeile macht aus einem Boot einen Test-Boot. In den
systemd-Images führt `equanticos-boot-check.service` `/usr/lib/equanticos/boot-check` aus, sobald der
Boot vorüber ist. Es wartet auf `systemctl is-system-running --wait`, sammelt Fakten, gibt eine Zeile
aus und schaltet in einem Test-Boot den Rechner aus:

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot net=10.0.2.15/24
```

oder, wenn der Zustand nicht `running` ist oder ein Fakt falsch ist:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

gefolgt von jeder fehlgeschlagenen Unit und den letzten Zeilen ihres Journals, sodass ein Fehler ohne
erneuten Lauf behoben werden kann.

Was es prüft, hängt von Dateien ab, die das Overlay des Images in `/etc/equanticos/` ablegt:

| Datei | Prüft |
|---|---|
| `expect-disk` | `/usr` ist erofs, aus einem usr-Slot eingehängt; `/` ist ext4; systemd-boot hat es gebootet (seine EFI-Variable `LoaderInfo`) |
| `expect-network` | DHCP hat innerhalb von 30 Sekunden eine IPv4-Adresse vergeben |
| `expect-display` | `kms-probe` hat einen Modus gesetzt und gezeichnet ([Grafik](Graphics-de)) |

Eine neue Art von Fakt läuft genauso: eine Datei, die sagt, dass das Image sie erwartet, eine Prüfung
in `boot-check` und ein Wort in `problems`, wenn sie scheitert.

## Den Bildschirm prüfen

Eine Konsolenzeile, die sagt „ich habe gezeichnet“, beweist nichts über den Bildschirm.
`[test.display]` liest den Bildschirm vom Display-Gerät von QEMU zurück und prüft seine Pixel:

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

Damit bootet QEMU mit einem virtio-gpu-Display (und ohne Standard-VGA, das sonst der gelesene
Bildschirm wäre) und einem QMP-Socket. Sobald `after` die Konsole erreicht, macht forge einen
`screendump`, und der Test scheitert, wenn nicht jedes Pixel in jedem Kanal innerhalb von `tolerance`
(standardmäßig 8) seiner Farbe liegt. Positionen sind Bruchteile des Bildschirms, sodass die Prüfung
gilt, welchen Modus der Gast auch gewählt hat. Sie wiederholt sich einige Sekunden lang, da der Host
ein Bild verspätet zeigen kann, und der Test scheitert auch, wenn `after` nie kam. Der Screenshot
bleibt in `out/images/<image>/screen.ppm`.

## Szenarien

Ein Disk-Image kann auch `[[scenario]]` haben: mehrere Boots in einem QEMU-Lauf, wobei der Gast sich
selbst neu startet und jedes Szenario geordnete `steps` hat, die alle der Reihe nach die Konsole
erreichen müssen. Sie testen Updates und Rollbacks, und [Updates und Rollback](Updates-de#die-szenarien)
beschreibt sie.

## Wenn ein Test fehlschlägt

forge gibt die Zeile aus, die ihn scheitern ließ, oder den Schritt, auf den es bei einem Timeout
wartete, und den Pfad des Logs. Das Log von unten zu lesen reicht meist: `boot-check` gibt die
fehlgeschlagenen Units mit ihren eigenen Worten aus.
