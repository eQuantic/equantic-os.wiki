# Grafik

> 🌐 Diese Seite auf: [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · **Deutsch**

Der Desktop wird von unten nach oben gebaut, und jede Schicht wird durch das bewiesen, was den
Bildschirm erreicht. Heute ist die unterste Schicht fertig: Pixel erreichen das Display über
Kernel-Modesetting. Der Compositor ist die laufende Arbeit ([Roadmap](Roadmap-de)).

## Kernel-Modesetting

Der Kernel steuert Displays selbst (**KMS**, Kernel-Modesetting): Er kennt die Anschlüsse, ihre Modi
und die Puffer, die sie ausgeben. `libdrm` ist die einzige Bibliothek zwischen einem Programm und ihm.

Der Kernel wird mit `CONFIG_DRM` und `CONFIG_DRM_VIRTIO_GPU` gebaut, dem Display von QEMU. Die Treiber
für echte GPUs, zuerst amdgpu, kommen mit dem Hardware-Meilenstein, zusammen mit ihrer Firmware. Das
Rezept `linux` lässt den Build scheitern, wenn Kconfig eine der beiden Optionen verwirft.

## Der Beweis: kms-probe

`kms-probe` (`recipes/eqos-kms-probe`) ist ein C-Programm von etwa 150 Zeilen, das nur libdrm
verwendet:

1. Es öffnet die erste `/dev/dri/card*` mit einem angeschlossenen Display, das einen Modus hat.
2. Es wählt den bevorzugten Modus des Anschlusses und einen CRTC, der ihn ansteuern kann.
3. Es erzeugt einen Dumb-Buffer dieser Größe, malt seine vier Quadranten in festen Farben und setzt
   damit den Modus.
4. Es gibt `EQUANTICOS_KMS_OK card=card0 connector=Virtual-1 mode=1280x800@75` aus, hält das Bild die
   Sekunden lang oben, die ihm gegeben wurden, und stellt wieder her, was vorher da war.

| Quadrant | Farbe |
|---|---|
| oben links | `#e0352b` |
| oben rechts | `#2bb24c` |
| unten links | `#1e5eff` |
| unten rechts | `#f5f5f7` |

Das Image `desktop` führt es aus `boot-check` aus (`/etc/equanticos/expect-display`), und sein Test
liest den Bildschirm zurück: Sobald `EQUANTICOS_KMS_OK` die Konsole erreicht, macht forge über QMP
einen Screenshot des virtio-gpu-Displays und lässt den Test scheitern, wenn nicht jeder Quadrant seine
Farbe zeigt ([Tests](Testing-de#den-bildschirm-prüfen)).

```bash
./eqos test desktop
```

```
  screen  1280x800, 4 pixels as expected (/eqos/out/images/desktop/screen.ppm)
  step 1/1  EQUANTICOS_BOOT_OK ... display=Virtual-1:1280x800@75
  PASS
```

Die Prüfung hat sich ihren Platz bereits verdient: Ihr erster Lauf fand den Screenshot schwarz und
720x400, weil das Standard-VGA von q35 der von QEMU gezeigte Bildschirm war, nicht das virtio-gpu, auf
das die Probe zeichnete. Test-Boots mit Display haben jetzt kein Standard-VGA mehr.

## Was als Nächstes kommt

Der Compositor ist der eigene von eQuanticOS, in Rust auf [Smithay](https://github.com/Smithay/smithay)
geschrieben: Der Bildschirm, die Fenster, die Eingabe und die Animation sind die Stellen, an denen man
die Qualität des Systems spürt, und sie zu besitzen macht das Designsystem eQuantic Glass zu mehr als
einem Theme. Er beginnt mit Software-Rendering (pixman auf Dumb-Buffern), Eingabe über libinput,
Tastaturbelegungen über xkbcommon und Seat-Zugriff über libseat, sodass der ganze Weg bewiesen werden
kann, bevor GPU-Beschleunigung (Mesa) hinzukommt. Sein Test wird ein Fenster eines echten
Wayland-Clients zeichnen, den Zeiger über QEMU bewegen und klicken und jedes Ergebnis vom Bildschirm
zurücklesen.
