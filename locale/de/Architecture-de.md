# Architekturüberblick

> 🌐 Diese Seite auf: [English](Architecture) · [Português](Architecture-pt-BR) · [Español](Architecture-es) · [Français](Architecture-fr) · **Deutsch**

## Die Idee

eQuanticOS strebt die Qualität an, die man von macOS erwartet, auf Hardware, die man schon hat. Aus
diesem Ziel folgen zwei Entscheidungen, und der größte Teil dieses Wikis handelt von ihnen:

- **Eine eigene Basis, aus dem Quellcode gebaut.** Jede Komponente wird hier aus einer festgelegten,
  verifizierten Quelle gebaut, mit den für dieses System gewählten Optionen, und nichts wird aus den
  Entscheidungen einer anderen Distribution geerbt. Wenn etwas sich falsch verhält, liegt die Ursache
  in diesem Repository.
- **Ein versiegeltes System, als Ganzes aktualisiert.** Das Betriebssystem ist ein schreibgeschütztes
  Image, das ersetzt wird, nie an Ort und Stelle gepatcht. Ein Rechner läuft mit einer Version, die als
  Ganzes gebaut und getestet wurde, und kann immer zur vorherigen zurückkehren.

Die Arbeit beginnt auf gängigen Notebooks und PCs (zuerst AMD), um die Idee zu validieren, und
verengt sich auf eine kleine Auswahl von Referenzhardware, wodurch die Qualitätslatte erreichbar wird.

## Die Bausteine

```
recipes/   ──forge build──▶  out/pkgs/*.tar.zst  ──forge image──▶  out/images/<image>/
  one folder                    one package per                    initramfs, or a GPT
  per component                 recipe and key                     disk with A/B /usr
                                                                         │
                                                                   forge test
                                                                         ▼
                                                          QEMU boot: serial markers,
                                                          screenshots, update scenarios
```

| Teil | Wo | Seite |
|---|---|---|
| **Rezepte**: wie jede Komponente gebaut wird | `recipes/<name>/` | [Rezepte](Recipes-de) |
| **Images**: welche Pakete ein System ausmachen, und seine Dateien obendrauf | `images/<name>/` | [Images](Images-de) |
| **forge**: baut Rezepte, setzt Images zusammen, bootet und testet sie | `forge/` (Rust) | [Forge](Forge-de) |
| **Die Toolbox**: der Container, in dem jeder Build läuft | `toolbox/Containerfile` | [Toolbox](Toolbox-de) |
| **`eqos`**: führt forge vom Host aus in der Toolbox aus | `eqos` | [Befehle](Commands-de) |

## Das System, das es baut

| Schicht | Komponente | Seite |
|---|---|---|
| Von der Firmware zum Kernel | UEFI, systemd-boot, ein UKI pro Version | [Bootvorgang](BootProcess-de) |
| Speicher | GPT: ESP, zwei erofs-`/usr`-Slots, ext4-Root | [Festplattenlayout](DiskLayout-de) |
| Kernel | Linux 7.3, unsere Konfiguration auf der x86_64-defconfig | [Pakete](Packages-de) |
| C-Bibliothek | glibc 2.44 | [Pakete](Packages-de) |
| Init und Dienste | systemd 262 | [Bootvorgang](BootProcess-de) |
| Updates | systemd-sysupdate, signierte Manifeste, Boot-Zählung | [Updates und Rollback](Updates-de) |
| Netzwerk | systemd-networkd, systemd-resolved, curl und OpenSSL | [Netzwerk und Vertrauen](NetworkAndTrust-de) |
| Display und Eingabe | KMS, Mesa (GBM, EGL, OpenGL ES), libinput, xkbcommon, libseat über logind; `eqos-compositor`, unser eigener, in Rust, in einer logind-Sitzung | [Grafik](Graphics-de) |

## Prinzipien

**Der Beweis ist ein Boot.** Kompilieren beweist über ein Betriebssystem wenig. Jedes Image hat einen
Test, der es bootet und nur besteht, wenn das Image über sich selbst Folgendes meldet: dass systemd
`running` ohne fehlgeschlagene Unit erreicht hat, dass `/usr` der erofs-Slot ist, der es sein soll,
dass der Bildschirm zeigt, was gezeichnet wurde. Eine Änderung ist fertig, wenn der Test ihres Images
besteht.

**Laut scheitern.** Die Defekte, die am meisten kosten, sind die, die problemlos bauen: eine Option,
die Kconfig verworfen hat, ein Feature, das configure deaktiviert hat, weil es eine Bibliothek nicht
finden konnte, ein Binary, das gegen die Bibliotheken des Build-Rechners gelinkt wurde. Rezepte prüfen
am Ende des Builds darauf, und Tests prüfen Fakten, nicht Exit-Codes.

**Verifizierte Quellen.** Jede Quelle ist per sha256 festgelegt, und das Rezept sagt, woher diese
Checksumme stammt: eine signierte oder veröffentlichte Checksumme, ein signierter Tag oder zwei Mirrors,
die übereinstimmen.

**Cross-kompiliert, nie emuliert.** Builds laufen nativ auf der Architektur des Hosts und kompilieren
per Cross-Compiling für x86_64. Ein Build führt nie ein Ziel-Binary aus, was ihn auf einem
arm64-Laptop schnell hält und ehrlich darüber, was wofür gebaut wird.

**Dort selbst gemacht, wo es zählt.** Wo eine Schicht bestimmt, wie sich das System anfühlt (der
Compositor, die Shell, das Onboarding), gehört sie uns. Wo eine Schicht Infrastruktur ist, die
anderswo gut gemacht wird (der Kernel, systemd, libinput), bauen wir sie aus dem Quellcode und
konfigurieren sie, ohne sie zu forken.

## Stage 0

Zwei Dinge kommen noch aus der Toolbox statt aus Rezepten:

- **Der Compiler.** Der Cross-GCC ist der von Debian, und `gcc-runtime` kopiert dessen `libgcc_s` und
  `libstdc++` ins Image, statt sie zu bauen.
- **Die Image-Werkzeuge.** systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat und systemd-sysusers
  schreiben Dateisysteme auf dem Build-Rechner. Keines davon wird im Image ausgeliefert.

Beides steht in der [Roadmap](Roadmap-de): Die Toolchain wird wie alles andere aus dem Quellcode
gebaut werden.
