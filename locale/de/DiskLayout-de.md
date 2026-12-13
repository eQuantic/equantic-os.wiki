# Festplattenlayout

> 🌐 Diese Seite auf: [English](DiskLayout) · [Português](DiskLayout-pt-BR) · [Español](DiskLayout-es) · [Français](DiskLayout-fr) · **Deutsch**

`./eqos image disk` schreibt `out/images/disk/disk.raw`, eine GPT-Disk, die wie ein Betriebssystem mit
versiegeltem System bootet: Das Betriebssystem ist ein einziges schreibgeschütztes Image, und die
eigenen Daten des Rechners liegen getrennt davon.

| Partition | GPT-Typ | Dateisystem | Größe | Enthält |
|---|---|---|---|---|
| ESP (`ESP`) | `esp` | vfat | 512M | systemd-boot und ein UKI pro installierter Version |
| usr-Slot A (`equanticos_<version>`) | `usr-x86-64` | erofs, schreibgeschützt | 1G | `/usr`: das gesamte Betriebssystem |
| usr-Slot B (`_empty`) | `usr-x86-64` | noch keines | 1G | wohin die nächste Version geschrieben wird |
| root (`equanticos-root`) | `root-x86-64` | ext4 | 512M | `/etc`, `/var`, `/home` |

## Warum /usr eine Partition ist

Alles, was das Betriebssystem ausliefert, liegt unter `/usr`: Programme, Bibliotheken, Units,
Standardkonfiguration, das CA-Bundle, der Schlüssel, der Updates signiert. Es als eigenes,
schreibgeschütztes, komprimiertes Dateisystem zu führen bringt:

- **Eine Version ist eine Datei.** Ein Release ist das `/usr`-Image plus sein UKI, als Ganzes
  geschrieben und als Ganzes geprüft. Es gibt keinen Paketmanager-Zustand, der auseinanderdriften
  könnte.
- **Nichts verändert das Betriebssystem hinter seinem Rücken.** erofs ist von Haus aus
  schreibgeschützt; ein laufendes System kann das Image, von dem es gebootet hat, nicht verändern.
- **Zwei Versionen nebeneinander.** Mit zwei Slots wird eine neue Version in den Slot geschrieben, der
  nicht läuft, und sie zu booten ist eine Entscheidung im Bootloader. Die alte bleibt bootfähig, bis
  die neue sich bewährt hat ([Updates](Updates-de)).

Die Root-Partition behält nur, was dem Rechner selbst gehört: `/etc` für lokale Konfiguration über den
Standardwerten in `/usr`, `/var` für Zustand, `/home` für die Dateien der Menschen. Ein Update schreibt
dort nie.

## Wie die Disk gebaut wird

Die Partitionen sind in `images/disk/repart.d/` definiert und werden von **systemd-repart** geschrieben,
offline, ohne Root und ohne Loop-Geräte:

```ini
# /usr slot A: the version this image ships, read-only.
[Partition]
Type=usr-x86-64
Label=equanticos_@VERSION@
Format=erofs
CopyFiles=/usr:/
ReadOnly=yes
SizeMinBytes=1G
SizeMaxBytes=1G
```

forge füllt `@VERSION@` mit der Version des Images (`[disk] version` in `image.toml`). Der Typ muss die
Architektur nennen: Ein bloßes `Type=usr` meint die des Build-Rechners (arm64 auf einem
Apple-Silicon-Host), und forge weist es zurück.

Bevor repart läuft, setzt forge eine Version des Betriebssystems zusammen:

1. Entpackt die Pakete und Overlays in einen Baum, hängt `IMAGE_ID` und `IMAGE_VERSION` an
   `os-release` an und legt die öffentliche Hälfte des Release-Schlüssels in
   `/usr/lib/systemd/import-pubring.pgp` ab.
2. Nimmt `/usr` aus dem Baum heraus: Es wird zu Slot A. Der Rest wird zur Root-Partition, mit leeren
   Einhängepunkten `/usr` und `/efi`.
3. Baut das initrd aus `[disk] initrd_packages` und `images/disk/initrd-overlay/`.
4. Füllt die ESP: systemd-boot als `EFI/BOOT/BOOTX64.EFI`, `images/disk/esp/` (die
   Loader-Konfiguration) und das UKI, gebaut vom `ukify` unseres systemd.

Die ESP ist 512M groß, weil ein FAT32-Dateisystem genug Cluster braucht, damit die Firmware es lesen
kann; bei 256M war es zu klein geraten, und OVMF ignorierte es.

## Davon booten

```bash
./eqos test disk
```

```bash
./eqos run disk
```

Ein Test-Boot verwendet `-snapshot`: Die Disk bleibt, wie sie gebaut wurde. `run` bootet sie wirklich,
und was sich ändert (die Root-Partition, eine zweite Version in Slot B, Boot-Zähler), bleibt.
