# Projekt-Roadmap

> 🌐 Diese Seite auf: [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · **Deutsch**

Was **vor uns** liegt. Was das System bereits kann, ist auf den anderen Seiten dokumentiert, und was
jeder Meilenstein gebracht hat, steht im [Changelog](Changelog-de).

## Jetzt: der Compositor (Meilenstein 5b)

Der eigene Wayland-Compositor von eQuanticOS, in Rust auf [Smithay](https://github.com/Smithay/smithay).
Der erste Schritt ist ein Compositor, der auf den nackten Kernel-Schnittstellen läuft und in einem
Test-Boot durchgängig bewiesen wird:

- das Display über KMS, in Software mit pixman auf Dumb-Buffern gezeichnet;
- Eingabe über libinput, Tastaturbelegungen über xkbcommon und xkeyboard-config, Geräte über libseat;
- ein echter Wayland-Client, der ein Fenster zeichnet;
- ein Test, der das Fenster vom Bildschirm zurückliest, den Zeiger über QEMU bewegt und klickt und
  prüft, dass sich der Cursor bewegt hat und der Klick den Client erreicht hat.

Die Bibliotheken darunter sind bereits gebaut: pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config und seatd. forge bekommt Rust-Rezepte, per Cross-Compiling gegen die Standardbibliothek
des Ziels gebaut.

## Danach: der Desktop

- **GPU-Rendering**: Mesa, mit radeonsi für AMD-Hardware und llvmpipe als Software-Fallback.
- **Schriften und Text**: FreeType, HarfBuzz, fontconfig.
- **D-Bus und logind**: Sitzungen, Seats und die Dienste, die Desktops erwarten.
- **Die Shell**: das Designsystem eQuantic Glass, angewendet auf Compositor, Leisten, Launcher und
  Benachrichtigungen.
- **Onboarding**: die Erfahrung beim ersten Boot anstelle von `systemd-firstboot`.
- **Ein Login**: `agetty` und ein echtes Login anstelle der Entwicklungs-Shell auf der Konsole.

## Hardware

- **Referenzhardware**: zuerst gängige Notebooks und PCs, zuerst AMD, um die Idee zu validieren; dann
  eine kleine, feste Liste, auf der die Qualität zugesagt wird.
- **Echte GPU, WLAN, Audio und Energieverwaltung**: amdgpu mit seiner Firmware, dann der Rest, jeweils
  mit einem Test auf der Hardware, die es unterstützt.
- **Installation auf Disk**: von einem Live-Image auf eine interne Disk, und das Vergrößern der
  Root-Partition beim ersten Boot mit systemd-repart.

## Releases

- **Ein Release-Schlüssel, der nicht auf Entwicklerrechnern liegt**, mit Signierung in der
  Release-Pipeline; Images liefern statt des Entwicklungsschlüssels seine öffentliche Hälfte aus.
- **`updates.equantic.tech`**: der echte Update-Server.
- **Wann Updates laufen**: wie ein Mensch informiert und gefragt wird, bevor der Rechner eine Version
  installiert und neu startet.
- **Secure Boot**: signierte UKIs und signiertes systemd-boot.

## Die Toolchain

- **GCC aus dem Quellcode gebaut**, als Ersatz für den Compiler der Toolbox und `gcc-runtime` (das Ende
  von [Stage 0](Toolbox-de#stage-0)).
- **Ein kleineres initrd**: nur das, was das Finden und Einhängen von Root und `/usr` braucht.
- **Die Programme von util-linux**, als Ersatz für die von busybox.
