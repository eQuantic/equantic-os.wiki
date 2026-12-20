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
| `[[test.display]]` | Schritte, die den Bildschirm des Images prüfen und seinen Zeiger bedienen ([unten](#den-bildschirm-prüfen)) |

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
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot bus=active logind=active activatable=yes net=10.0.2.15/24
```

oder, wenn der Zustand nicht `running` ist oder ein Fakt falsch ist:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

davor jede fehlgeschlagene Unit und die letzten Zeilen ihres Journals, sodass ein Fehler ohne
erneuten Lauf behoben werden kann: Ein Test liest die Konsole nur bis zur Zeile des Urteils, und was
danach käme, erreichte das Protokoll des Tests nicht.

Jedes systemd-Image meldet seinen Systembus und logind (`bus=active logind=active`) und ob der Bus die
Dienste kennt, die er bei Bedarf startet (`activatable=yes`); ein Boot, dem eines der drei fehlt,
scheitert. Was es sonst prüft, hängt von Dateien ab, die das
Overlay des Images in `/etc/equanticos/` ablegt:

| Datei | Prüft |
|---|---|
| `expect-disk` | `/usr` ist erofs, aus einem usr-Slot eingehängt; `/` ist ext4; systemd-boot hat es gebootet (seine EFI-Variable `LoaderInfo`) |
| `expect-network` | DHCP hat innerhalb von 30 Sekunden eine IPv4-Adresse vergeben |
| `expect-desktop` | in einem Test-Boot läuft der Compositor in einer logind-Sitzung auf seat0 und VT 1, vom Typ `wayland` und aktiv, deren Benutzerbus antwortet; drei Probe-Clients haben ihre Fenster gezeigt, der GL-Client hat den Klick des Tests erhalten, die Uhr der oberen Leiste hat die Zeit des Systems gezeigt, der dma-buf-Client hat das Schließen erhalten, das sein Rahmen gesendet hat, und der Software-Client wurde maximiert und wiederhergestellt, wobei auf die letzten beiden jeweils bis zu drei Minuten gewartet wird, während die Bildschirmschritte laufen ([Grafik](Graphics-de#der-beweis)) |

Eine neue Art von Fakt läuft genauso: eine Datei, die sagt, dass das Image sie erwartet, eine Prüfung
in `boot-check` und ein Wort in `problems`, wenn sie scheitert.

## Den Bildschirm prüfen

Eine Konsolenzeile, die sagt „ich habe gezeichnet“, beweist nichts über den Bildschirm.
Schritte mit `[[test.display]]` lesen den Bildschirm vom Display-Gerät von QEMU zurück, prüfen seine
Pixel und bedienen den Zeiger des Gasts:

```toml
[[test.display]]
wait = "EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client"
pixels = [
    { at = [0.05, 0.05], rgb = "#0f2540" },  # the desktop
    { at = [0.30, 0.30], rgb = "#80b85c" },  # the window
]
pointer = [0.5, 0.5]

[[test.display]]
wait = "EQUANTICOS_POINTER"
pixels = [{ at = [0.5, 0.5], offset = [2, 6], rgb = "#ffffff" }]  # inside the arrow
click = "left"

[[test.display]]
wait = "EQUANTICOS_CLIENT_CLICK button=272"
```

| Feld | Bedeutung |
|---|---|
| `wait` | der Schritt läuft, wenn dieser Text die Konsole erreicht |
| `pixels` | jedes Pixel muss in jedem Kanal innerhalb von `tolerance` seiner Farbe liegen |
| `at`, `offset` | wo: Bruchteile des Bildschirms, plus eine feste Zahl von Pixeln für etwas Festgroßes, das dort gezeichnet wird |
| `tolerance` | pro Kanal, standardmäßig 8 |
| `golden` | `{ at = [x, y], size = [w, h], file = "<path>" }`: die Region an diesem Pixel, in dieser Größe, muss innerhalb von `tolerance` zur PPM-Datei passen (relativ zur Wurzel des Repositorys); mit `FORGE_UPDATE_GOLDENS=1` wird die Region stattdessen in die Datei geschrieben |
| `pointer` | nach der Prüfung den Zeiger hierhin bewegen, als Bruchteile des Bildschirms |
| `click` | nach der Prüfung und der Bewegung `left`, `right` oder `middle` drücken und loslassen |
| `clicks` | wie oft geklickt wird, standardmäßig 1: 2 ist ein Doppelklick |
| `drag_to` | nach der Bewegung die linke Taste drücken, den Zeiger in zehn Schritten zu diesem Punkt bewegen (Bruchteile des Bildschirms) und sie loslassen; das Ziehen beginnt bei `pointer` |
| `hold` | mit `drag_to` die Taste am Ende des Ziehens gedrückt halten, sodass spätere Schritte den Bildschirm lesen, während sie gedrückt ist |
| `release` | nach der Prüfung und der Bewegung des Schritts die Taste loslassen, die ein `hold` gedrückt hielt; solange sie gedrückt ist, verweigert ein Schritt ein Ziehen oder einen Klick |
| `keys_up` | nach der Prüfung, der Bewegung und einem Loslassen der Maustaste diese Tasten loslassen, QEMUs Namen (`alt`, `shift`, `ctrl`, `esc`), die ein früherer Schritt gedrückt hat; verweigert für eine Taste, die nicht gedrückt ist |
| `keys_down` | dann diese Tasten drücken, vor dem Ziehen oder Klick des Schritts, und sie für das `keys_up` eines späteren Schritts gedrückt halten; verweigert für eine Taste, die schon gedrückt ist. Der nächste Schritt kann warten, bis der Gast sie meldet, bevor er zieht: Ein Compositor, der Eingaben verspätet liest, kann die Ereignisse der Tastatur nach denen des Tablets nehmen |

Mit Schritten bootet QEMU mit einem virtio-gpu-Display (und ohne Standard-VGA, das sonst der gelesene
Bildschirm wäre), einer virtio-Tastatur und einem virtio-Tablet und einem QMP-Socket. Die Schritte
laufen der Reihe nach, jeder auf seiner eigenen Zeile der Konsole: forge macht einen `screendump` und
prüft die Pixel, wobei es sich einige Sekunden lang wiederholt, da der Host ein Bild verspätet zeigen
kann, und schickt dann Zeiger und Taste über `input-send-event` von QMP. Ein Klick wird 50 ms gehalten,
und die zwei Klicks eines Doppelklicks liegen 150 ms auseinander, wie eine Hand sie senden würde. Der
Test scheitert, wenn ein Pixel falsch ist, und nennt dann das Pixel und was er gefunden hat, oder wenn die Zeile eines Schritts
nie kam. Sind sich der erste und der letzte Screenshot uneins, was falsch ist, werden beide genannt:
Der Gast kann seinen Boot beenden und sich ausschalten, während ein Schritt wartet, und der letzte
Screenshot ist dann schwarz oder lässt sich gar nicht machen. Der letzte Screenshot bleibt in
`out/images/<image>/screen.ppm`.

Jeder Bildschirmschritt hinterlässt außerdem ein eigenes Bild, in `out/images/<image>/screens/`, der
Reihe nach nummeriert: der Bildschirm, wie der Schritt ihn vorfand, bevor sich der Zeiger bewegte, jedes
gelesene Pixel eingekreist und der Bereich jedes Referenzbilds umrahmt, grün, wo die Prüfung hielt, und
rot, wo nicht. Ein Schritt, der scheitert, behält den Screenshot, an dem seine Prüfung zuerst
scheiterte. `screens/index.html` geht die Schritte durch: den Marker jedes Schritts, was er tat oder
warum er scheiterte, was jede Prüfung erwartete und fand, und sein Bild. Die Seite wird nach jedem
Schritt neu geschrieben, sodass ein Test, der mittendrin abbricht, sie bis dahin vollständig hinterlässt,
und forge nennt am Ende des Tests, wo sie liegt (`screens out/images/desktop/screens/index.html`). Die
Bilder sind PNG, je einige zehn Kilobyte groß.

Der Schritt des Desktop-Tests, der den Zeiger auf die Seite eines Fensters legt, mit der beleuchteten
Seite, dem ↔-Zeiger und den drei Pixeln, die er liest:

![Bildschirmschritt 16 des Desktop-Tests, seine drei Prüfungen grün eingekreist](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-passed.png)

Der fünfte Schritt desselben Tests mit absichtlich falsch erwarteter Desktopfarbe: Das bei 64,40
gelesene Pixel ist rot eingekreist und die anderen grün, und das Referenzbild der inaktiven Leiste,
das der Schritt nie erreichte, ist nicht markiert:

![Bildschirmschritt 5 des Desktop-Tests, gescheitert, sein falsches Pixel rot eingekreist](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-failed.png)

Ein Referenzbild (`golden`) hält fest, was eine Pixelprüfung nicht kann: dass der Bildschirm einen
bestimmten Text in einer bestimmten Schrift und Größe zeigt. Es ist die eigene Ausgabe des Compositors,
einmal mit `FORGE_UPDATE_GOLDENS=1 ./eqos test <image>` geschrieben, angesehen und neben dem Image
eingecheckt (`images/desktop/golden/`). Ein Fehlschlag nennt, wie viele Pixel abweichen, und das erste
davon. Die Datei nur umschreiben, wenn die Änderung es meint: Das Referenzbild ist der Beweis, dass sich
sonst nichts bewegt hat.

Der Gast sagt, wann man hinschauen soll. Der Compositor gibt seine Marker beim Vblank des Bildes aus,
das zeigt, was sie sagen ([Grafik](Graphics-de#die-marker-des-compositors)), sodass der Screenshot auf
der Zeile es zeigt.

## Den Desktop über VNC ausprobieren

Mit `./eqos run desktop --display` ([Befehle](Commands-de#run)) probiert eine Person den Desktop aus,
und `scripts/check-desktop-over-vnc.py` bootet ihn auf dieselbe Weise und prüft ihn vom Host aus. Es
führt diesen Befehl in einem eigenen Terminal aus und liest die Adresse und das Passwort, die forge
ausgibt. Dann, als VNC-Client auf dem Host:

1. verlangt es, dass der Server ein falsches Passwort ablehnt und keine andere Authentifizierung
   anbietet, dass der Port auf der nach außen gerichteten Adresse des Hosts geschlossen ist und dass
   `./eqos screen --url` die Adresse und das Passwort liefert, die forge ausgegeben hat;
2. wartet es, bis der Bildschirm die Sitzung so zeigt, wie sie außerhalb eines Test-Boots startet: das
   Glas der oberen Leiste, das Fenster des Software-Probes, das Fenster des dma-buf-Probes darüber und
   einen Punkt für laufende Apps unter jeder der zwei Kacheln des Docks;
3. zieht es das dma-buf-Fenster an seiner Leiste an den linken Rand und hält es dort, bis die Vorschau
   der linken Hälfte erscheint, wie ein Mensch darauf wartet, und lässt dann los: Das Fenster füllt die
   linke Hälfte, und der Einrast-Assistent dunkelt die rechte ab;
4. drückt es Esc: Die rechte Hälfte ist nicht mehr abgedunkelt.

Danach tippt es `systemctl poweroff` auf der Konsole und verlangt, dass `./eqos` mit Status 0 endet.
Eine Prüfung, die nie zutrifft, scheitert mit der Farbe, die sie an jedem falschen Punkt gelesen hat,
und dem Screenshot. Jeder Screenshot und das Log der Konsole bleiben in `out/images/desktop/vnc/`.

```bash
scripts/check-desktop-over-vnc.py
```

Es braucht Docker, Python 3 und `openssl`: Die Passwort-Authentifizierung von VNC verschlüsselt die
Challenge des Servers mit DES, das Python fehlt. CI führt nur seinen `--self-test` aus, der diese
Verschlüsselung gegen das Beispiel aus FIPS 81 prüft; den Boot auszuführen ist Sache des Autors, wenn
sich `run`, `./eqos` oder die Sitzung des Desktops ändern.

## Szenarien

Ein Disk-Image kann auch `[[scenario]]` haben: mehrere Boots in einem QEMU-Lauf, wobei der Gast sich
selbst neu startet und jedes Szenario geordnete `steps` hat, die alle der Reihe nach die Konsole
erreichen müssen. Sie testen Updates und Rollbacks, und [Updates und Rollback](Updates-de#die-szenarien)
beschreibt sie.

## Wenn ein Test fehlschlägt

forge gibt die Zeile aus, die ihn scheitern ließ, oder den Schritt, auf den es bei einem Timeout
wartete, und den Pfad des Logs. Das Log von unten zu lesen reicht meist: `boot-check` gibt die
fehlgeschlagenen Units mit ihren eigenen Worten aus.
