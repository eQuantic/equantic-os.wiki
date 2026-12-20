# Erste Schritte

> 🌐 Diese Seite auf: [English](GettingStarted) · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · **Deutsch**

## Was Sie brauchen

- **Docker.** Alles andere (die Cross-Compiler, Rust, meson, QEMU, die UEFI-Firmware) läuft im
  Build-Container, der [Toolbox](Toolbox-de).
- Etwa **20 GB** freier Speicher für Downloads, Pakete und Images und ein Rechner mit mindestens
  16 GB Arbeitsspeicher: Builds laufen in einem 12-GB-tmpfs im Container.

Der Host darf ein Apple-Silicon-Mac sein. Die Toolbox läuft nativ auf der Architektur des Hosts und
kompiliert per Cross-Compiling für x86_64, was viel schneller ist, als x86_64 zu emulieren.

## Den Quellcode holen

```bash
git clone git@github.com:eQuantic/equantic-os.git
```

```bash
cd equantic-os
```

## Der erste Build

```bash
./eqos test minimal
```

Der erste Lauf baut das Toolbox-Image und dann jede Komponente, die das Image `minimal` braucht: den
Linux-Kernel, glibc und busybox. Das dauert beim ersten Mal eine Weile (der Kernel und glibc machen
den größten Teil aus). Dann packt forge sie in ein initramfs, bootet es in QEMU und beobachtet die
serielle Konsole:

```
  test    equanticos.test=1
          | EQUANTICOS_BOOT_OK ...
  step 1/1  EQUANTICOS_BOOT_OK ...
  PASS
```

`PASS` bedeutet, dass das Image seinen Pass-Marker ausgegeben und sich dann selbst ausgeschaltet hat.
Alles andere (eine Kernel-Panik, ein Fehler-Marker, ein Timeout) lässt den Befehl mit der Zeile
scheitern, die ihn zum Scheitern gebracht hat.

Ein zweiter Lauf dauert Sekunden: Eine Komponente wird nur neu gebaut, wenn sich ihr Rezept oder
etwas, wovon sie abhängt, ändert ([wie das entschieden wird](Recipes-de#der-build-key)).

## Die anderen Images

| Image | Was es bootet | Erster Lauf |
|---|---|---|
| `minimal` | ein busybox-Shellskript als PID 1, aus einem initramfs | Kernel, glibc, busybox |
| `base` | systemd als PID 1, aus einem initramfs | ergänzt util-linux, systemd und dbus-broker |
| `disk` | eine GPT-Disk über UEFI, mit A/B-`/usr`-Slots, danach die Update-Szenarien | ergänzt TLS, curl, GnuPG; etwa 5 Minuten Boots |
| `desktop` | `base` plus der Compositor und ein Wayland-Client, mit dem Zeiger bedient und auf dem Bildschirm geprüft | ergänzt Mesa, libinput, xkbcommon, seatd und den Compositor (Rust) |

```bash
./eqos test base
```

```bash
./eqos test disk
```

[Images](Images-de) beschreibt jedes einzelne, und [Tests](Testing-de), was jeder Test prüft.

## Selbst booten

```bash
./eqos run base
```

Die serielle Konsole kommt in Ihr Terminal. Außerhalb eines Test-Boots gibt es dort eine Root-Shell.
`Ctrl-A X` beendet QEMU.

`./eqos run disk` bootet das Disk-Image wirklich: Anders als bei einem Test-Boot bleibt, was sich auf
der Disk ändert.

### Den Desktop ausprobieren

```bash
./eqos run desktop --display
```

Vor dem Boot gibt der Befehl die Adresse des Bildschirms und ein für diesen Boot erzeugtes Passwort
aus. Führen Sie auf einem Mac die Zeile `open` aus, die er ausgibt: Die Bildschirmfreigabe öffnet den
Bildschirm. Anderswo genügt jeder VNC-Viewer. Hat das Log des Boots diese Zeilen aus dem Blick
gescrollt, öffnet `./eqos screen` in einem anderen Terminal den Bildschirm erneut.

Der Desktop zeigt seine obere Leiste, sein Dock und zwei Fenster zum Ausprobieren: Ziehen Sie eines an
seiner Leiste, lassen Sie es an einer Seite oder in einer Ecke einrasten, ändern Sie seine Größe an
einem Rand, minimieren Sie es ins Dock und holen Sie es zurück. Ein Fenster zu schließen beendet seine
App bis zum nächsten Boot. Die Konsole bleibt im Terminal, mit ihrer Root-Shell, und `Ctrl-A X`
beendet QEMU.

## Wo die Dinge landen

Alles, was forge erzeugt, liegt in `out/`, das nie committet wird:

| Pfad | Was |
|---|---|
| `out/sources/` | heruntergeladene Quell-Tarballs, nach dem ersten Download behalten |
| `out/pkgs/` | gebaute Pakete, `<name>-<key>.tar.zst` |
| `out/logs/` | die vollständige Ausgabe des letzten Builds jedes Rezepts |
| `out/images/<image>/` | der Kernel, das initramfs oder die Disk, die Boot-Logs und Screenshots |
| `out/keys/` | Entwicklungs-Signaturschlüssel und die Test-CA ([Updates](Updates-de#schlüssel)) |

Wenn ein Rezept scheitert, gibt forge die letzten Zeilen seines Logs aus, und das ganze Log liegt in
`out/logs/<recipe>.log`.

## Weiter

Das [Tutorial](Tutorial-de) fügt dem System eine Komponente hinzu und beweist sie mit einem Boot.
