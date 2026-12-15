# eQuanticOS Dokumentations-Wiki

> 🌐 Diese Seite auf: [English](Home) · [Português](Home-pt-BR) · [Español](Home-es) · [Français](Home-fr) · **Deutsch**

**eQuanticOS** ist eine aus dem Quellcode gebaute Linux-Distribution, die auf einer kleinen Auswahl
von Referenzhardware Qualität auf macOS-Niveau anstrebt. Jede Komponente, vom Kernel und der
C-Bibliothek bis zum Update-Agenten und dem Display-Stack, wird hier aus einer festgelegten,
verifizierten Quelle gebaut, mit einem eigenen Build-Werkzeug, [forge](Forge-de), geschrieben in Rust.

Das System ist **versiegelt** und wird **atomar aktualisiert**:

- `/usr`, das gesamte Betriebssystem, ist ein schreibgeschütztes erofs-Image auf einer eigenen
  Partition. Es gibt zwei solcher Partitionen, A und B: Eine neue Version wird in die Partition
  geschrieben, die nicht läuft, und der Wechsel der Version ist das Booten eines anderen
  Kernel-Images.
- Updates kommen über HTTPS mit einem signierten Manifest. Eine Version, die nicht dreimal sauber
  bootet, wird verworfen, und der Rechner kehrt von selbst zur vorherigen zurück.
- Jede Änderung wird durch einen **Boot** bewiesen: forge bootet das Image in QEMU und besteht nur,
  wenn das Image selbst auf seiner seriellen Konsole meldet, den vorgesehenen Zustand erreicht zu
  haben. Ein Bildschirm wird bewiesen, indem man seine Pixel zurückliest.

Das Ganze baut auf einem Laptop mit nichts als Docker:

```bash
./eqos test disk
```

Das baut jede Komponente, die das Image `disk` braucht, setzt eine bootfähige GPT-Disk zusammen,
bootet sie über UEFI-Firmware und führt dann ihre Update-Szenarien aus: Installation, Rollback, eine
gefälschte Signatur und ein manipulierter Download.

## Wo Sie anfangen

Lesen Sie diese Seiten beim ersten Mal der Reihe nach. Jede baut auf der vorherigen auf:

1. [Erste Schritte](GettingStarted-de): was Sie brauchen, der erste Build und der erste Boot.
2. [Tutorial](Tutorial-de): eine Komponente hinzufügen, in ein Image aufnehmen und mit einem Boot
   beweisen.
3. [Rezepte](Recipes-de): wie eine Komponente gebaut wird.
4. [Images](Images-de): wie aus Komponenten ein bootfähiges System wird.
5. [Tests](Testing-de): was ein Test-Boot prüft und wie man einen schreibt.
6. [Bootvorgang](BootProcess-de): was von der Firmware bis zum laufenden System geschieht.
7. [Festplattenlayout](DiskLayout-de): die Partitionen und warum `/usr` zwei hat.
8. [Updates und Rollback](Updates-de): wie eine neue Version ankommt und wie eine schlechte wieder
   geht.

Die Seitenleiste hält diese Reihenfolge ein, danach kommen die Abschnitte, die Sie öffnen, wenn Sie
sie brauchen: **Das laufende System** (Netzwerk, Vertrauen und Grafik), **So funktioniert es** (die
Architektur, forge und der Build-Container), **Referenz** (jeder Befehl und jedes Paket) und
**Projekt** (was jeder Meilenstein gebracht hat, was als Nächstes kommt und wie man mitwirkt).

## Status

eQuanticOS bootet, aktualisiert und rollt heute in QEMU zurück und hat einen eigenen Wayland-Compositor,
der die Fenster seiner Clients in eigenen Rahmen zeigt, mit gerundeten Ecken und Schatten, deren
Titelleisten sie verschieben, schließen, maximieren und wiederherstellen und deren Ränder ihre
Größe ändern, dem Zeiger folgt und mit OpenGL ES über llvmpipe von Mesa zeichnet;
Clients zeichnen mit EGL oder übergeben dma-bufs, und er zeichnet Text in Inter und eine obere Leiste
mit der aktiven App und der Uhr. Er läuft in einer logind-Sitzung, auf dem Systembus, den jetzt jedes
Image mit systemd hat. Einen Desktop, den man
benutzen würde, hat es noch nicht: Der Rest der Shell kommt als Nächstes. Das
[Changelog](Changelog-de) listet auf, was jeder Meilenstein gebracht hat, und die
[Roadmap](Roadmap-de), was als Nächstes kommt, einschließlich der ersten Referenzhardware.

## Regeln, die das Projekt einhält

Sie stammen aus der `CLAUDE.md` des Repositorys, und jede Seite hier setzt sie voraus:

- **Der Beweis ist ein Boot.** Eine Änderung an einem Rezept, einem Image oder an forge ist fertig,
  wenn `./eqos test
  <image>` besteht, nicht wenn sie kompiliert.
- **Laut scheitern.** Nach einem Build-Schritt, der stillschweigend etwas verlieren kann, prüft ein
  Rezept darauf und lässt den Build scheitern.
- **Jede Quelle ist per sha256 festgelegt**, entnommen aus der eigenen signierten oder
  veröffentlichten Checksumme des Projekts. Gibt es keine, sagt die Seite stattdessen, wie die Quelle
  geprüft wurde (siehe [Pakete](Packages-de)).
- **Nur das Rezept `filesystem`** schreibt `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr/sbin` oder
  `/usr/lib64`: Bei einem zusammengeführten `/usr` sind das Symlinks.
- **Schlüsselmaterial wird nie committet oder ausgegeben.**

## Für Mitwirkende

Das Wiki folgt dem Main-Branch von
[eQuantic/equantic-os](https://github.com/eQuantic/equantic-os). Eine Änderung, die jemand beim Bauen
oder Betreiben des Betriebssystems bemerken würde, aktualisiert im selben Pull Request die Seite, die
sie beschreibt, und zwar auf einem Branch dieses Wikis, der genauso heißt wie der des Pull Requests
und in master gemergt wird, wenn der Pull Request gemergt wird; ein Meilenstein fügt seinen Eintrag
zum [Changelog](Changelog-de) hinzu. [Mitwirken](Contributing-de) beschreibt den ganzen Weg einer
Änderung, vom Issue auf dem Board bis zum Merge.

Seiten werden zuerst auf Englisch geschrieben. Jede Übersetzung liegt in `locale/<language>/` als
`<Page>-<language>.md`, mit denselben Überschriften in derselben Reihenfolge, und jede Seite beginnt
mit der Sprachzeile oben.
