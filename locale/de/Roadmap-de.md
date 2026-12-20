# Projekt-Roadmap

> 🌐 Diese Seite auf: [English](Roadmap) · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · **Deutsch**

Was **vor uns** liegt. Was das System bereits kann, ist auf den anderen Seiten dokumentiert, und was
jeder Meilenstein gebracht hat, steht im [Changelog](Changelog-de).

## Jetzt: der Desktop

- **Text für die Clients**: FreeType, HarfBuzz und fontconfig, mit dem ersten Client-Toolkit, und
  JetBrains Mono mit dem ersten Text in Festbreitenschrift.
- **Die Shell**: der Rest des Designsystems eQuantic Glass im Compositor, nach den Fensterrahmen,
  der oberen Leiste, den Ecken und Schatten der Fenster, der Größenänderung an den Rändern, dem
  Dock und dem Einrasten an den Rändern des Bildschirms mit magnetischen Rändern, dem
  Einrast-Assistenten und gemeinsamen Rändern, dem Glas mit seiner adaptiven Tönung sowie dem
  Fenstermenü: die weiteren Effekte des Glases, HiDPI (2x und fraktionale Skalierungen), Vollbild
  und Tastatur des Fenstermenüs, das Systemmenü, App-Menüs und Statussymbole, angeheftete Apps und
  App-Symbole im Dock, der Launcher und Benachrichtigungen.
- **Onboarding**: die Erfahrung beim ersten Boot anstelle von `systemd-firstboot`.
- **Ein Login**: `agetty` und ein echtes Login anstelle der Entwicklungs-Shell auf der Konsole.

## Hardware

- **Referenzhardware**: zuerst gängige Notebooks und PCs, zuerst AMD, um die Idee zu validieren; dann
  eine kleine, feste Liste, auf der die Qualität zugesagt wird.
- **Echte GPU, WLAN, Audio und Energieverwaltung**: amdgpu mit seiner Firmware und radeonsi von Mesa,
  dann der Rest, jeweils mit einem Test auf der Hardware, die es unterstützt.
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
