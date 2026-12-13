# Forge

> 🌐 Diese Seite auf: [English](Forge) · [Português](Forge-pt-BR) · [Español](Forge-es) · [Français](Forge-fr) · **Deutsch**

**forge** ist das Build-Werkzeug von eQuanticOS, in Rust geschrieben, in `forge/`. Es baut Rezepte zu
Paketen, setzt Pakete zu Images zusammen, bootet Images in QEMU und beurteilt das Ergebnis. `./eqos`
baut es und führt es in der [Toolbox](Toolbox-de) aus; diese Seite beschreibt, wie es innen gebaut ist.

## Module

| Datei | Aufgabe |
|---|---|
| `main.rs` | die Kommandozeile: `list`, `build`, `image`, `run`, `test` |
| `recipe.rs` | lädt `recipes/*/recipe.toml`, prüft Abhängigkeiten, ordnet sie, berechnet Build-Keys |
| `build.rs` | baut ein Rezept: Fetch, Sysroot, Toolchain-Dateien, das Build-Skript, die Merged-`/usr`-Prüfung, das Paket |
| `image.rs` | lädt `image.toml`, setzt initramfs- und Disk-Images zusammen, baut Update-Releases |
| `boot.rs` | führt QEMU aus: interaktiv, Single-Boot-Tests, Szenarien mit dem Update-Server |
| `display.rs` | führt die Bildschirmschritte über QMP aus: liest den Bildschirm zurück und prüft Pixel, bewegt den Zeiger, klickt |
| `keys.rs` | Entwicklungs-Signaturschlüssel, Manifest-Signaturen, die Test-CA |
| `util.rs` | kleine gemeinsame Helfer: Befehle ausführen, Hashing, Entpacken |

## Wo es arbeitet

forge läuft im Wurzelverzeichnis des Repositorys (oder `FORGE_ROOT`). Es schreibt:

| Pfad | Was |
|---|---|
| `out/sources/` | Downloads, einmal verifiziert |
| `out/pkgs/` | Pakete, `<name>-<key>.tar.zst` |
| `out/logs/` | das letzte Build-Log jedes Rezepts |
| `out/images/` | zusammengesetzte Images, Boot-Logs, Screenshots, Update-Releases |
| `out/keys/` | Schlüssel ([Updates](Updates-de#schlüssel)) |
| `FORGE_WORK` | Arbeitsbereich für Builds und das Zusammensetzen von Images; `eqos` richtet ihn auf ein tmpfs |

Pakete sind zstd-Tarballs statt Ordner, weil das Volume des Hosts Groß- und Kleinschreibung
ignorieren kann (der Standard von macOS) und die Kernel-Header Dateien haben, deren Namen sich nur in
der Schreibweise unterscheiden. Alles, was Namen mit Unterscheidung von Groß- und Kleinschreibung
braucht, bleibt im tmpfs oder in einem Tarball.

## Ein Rezept bauen

Für jedes Rezept in Abhängigkeitsreihenfolge, sofern sein Paket nicht schon existiert:

1. **Fetch.** Die Quelle einmal nach `out/sources/` herunterladen, sie zurückweisen, wenn ihr sha256
   nicht passt, und sie mit entferntem obersten Verzeichnis entpacken (oder kopieren, bei
   `unpack = false`). Eine `local`-Quelle wird stattdessen aus dem Repository kopiert.
2. **Sysroot.** Das Paket jeder Abhängigkeit, rekursiv, in einen Sysroot-Ordner entpacken.
3. **Toolchain-Dateien.** `toolchain.env` und `meson-cross.ini` schreiben, beide auf die Cross-Compiler
   und den Sysroot gerichtet.
4. **Build.** Das Skript des Rezepts unter `bash -e -u -o pipefail` mit den
   [Variablen](Recipes-de#was-das-build-skript-bekommt) ausführen, die gesamte Ausgabe in
   `out/logs/<name>.log`. Bei einem Fehler die letzten 60 Zeilen ausgeben.
5. **Prüfen.** Reservierte Pfade (`bin`, `sbin`, `lib`, `lib64`, `usr/sbin`, `usr/lib64`) zurückweisen,
   es sei denn, das Rezept ist `filesystem`: entfernen, wenn leer, scheitern, wenn sie etwas enthalten.
6. **Packen.** `DESTDIR` per tar und zstd zum Paket packen.

Der Key ist ein sha256 aus den Dateien des Rezepts, den Keys seiner Abhängigkeiten und `FORGE_ABI`
([Rezepte](Recipes-de#der-build-key)).

## Ein Image zusammensetzen

[Images](Images-de#wie-ein-image-zusammengesetzt-wird) und
[Festplattenlayout](DiskLayout-de#wie-die-disk-gebaut-wird) beschreiben die Schritte. Drei Details sind
beim Ändern wichtig:

- Ein Disk-Image weist repart-Definitionen mit einem bloßen `Type=usr` oder `Type=root` zurück, die die
  Architektur des Build-Rechners bedeuten würden.
- `systemd-repart` läuft mit `TMPDIR` im Arbeits-tmpfs; standardmäßig würde es seine temporären
  Dateien in die eigene Schicht des Containers schreiben.
- Die Shell-Skripte (`#!/bin/sh`) jedes Overlays werden vor dem Kopieren mit `sh -n` geprüft, sodass ein
  Skript, das sich nicht parsen lässt, das Image scheitern lässt, nicht den Boot.

## Booten und beurteilen

`boot.rs` baut für jeden Verwendungszweck eine QEMU-Kommandozeile: q35, `-cpu max`, 1 GiB, zwei CPUs,
`-nographic` mit der seriellen Konsole auf stdio. Ein Disk-Image fügt den Code von OVMF und eine Kopie
seines Variablenspeichers hinzu, die Disk als virtio, SMBIOS-Strings für Credentials und zusätzliche
Kommandozeile und `-snapshot` für Tests. Ein Test mit Bildschirmschritten fügt virtio-gpu, `-vga none`,
ein virtio-Tablet und eine virtio-Tastatur und einen QMP-Socket hinzu.

`watch` liest stdout und stderr Zeile für Zeile, schreibt jede ins Log, scheitert sofort bei einem
`fail`-Text, geht die erwarteten Schritte der Reihe nach durch, führt jeden Bildschirmschritt aus, wenn
seine Zeile erscheint, und verlangt, dass QEMU nach dem letzten Schritt sauber beendet, wobei jeder
Bildschirmschritt erledigt sein muss. Ein Timeout nennt den Schritt, auf den es wartete.

Für Szenarien baut forge zuerst jedes Release (ein erofs-`/usr` mit den Overlays des Releases und
seinem UKI), schreibt `SHA256SUMS`, signiert es mit dem Schlüssel des Szenarios, beschädigt optional
jedes `/usr`-Image und liefert den Ordner für die Dauer des Szenarios über HTTPS von einem kleinen
Python-Server auf Port 8443 aus.

## Schlüssel

`keys.rs` erzeugt Schlüssel bei der ersten Verwendung und hält ihre geheimen Hälften in `out/keys/` mit
Modus 0600. gpg läuft mit einem Home im Arbeits-tmpfs, jedes Mal frisch aus dem exportierten Schlüssel
erzeugt, sodass kein Agent-Socket und kein Schlüsselbund auf der Platte des Hosts bleibt. Es signiert mit
ed25519-Schlüsseln und exportiert öffentliche Schlüsselbunde für Images. Die Test-CA und das
Server-Zertifikat sind P-256, mit openssl erzeugt, das Zertifikat gültig für die IP `10.0.2.2`.
