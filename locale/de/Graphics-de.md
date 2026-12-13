# Grafik

> 🌐 Diese Seite auf: [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · **Deutsch**

Der Desktop wird von unten nach oben gebaut, und jede Schicht wird durch das bewiesen, was den
Bildschirm erreicht. Heute hat eQuanticOS einen eigenen Wayland-Compositor: Er zeigt das Fenster eines
Clients, folgt dem Zeiger und reicht Klicks und Tasten an das Fenster darunter weiter. Vorerst zeichnet
er in Software; GPU-Rendering kommt als Nächstes ([Roadmap](Roadmap-de)).

## Der Stack

| Schicht | Komponente | Aufgabe |
|---|---|---|
| Display | KMS des Kernels, `virtio-gpu` in QEMU | Modi, Anschlüsse, die Puffer auf dem Bildschirm |
| Zeichnen | pixman, in Dumb-Buffer | Software-Rendering, bis Mesa kommt |
| Eingabe | evdev, libevdev, mtdev, libinput | Tastaturen, Mäuse, Touchpads und Tablets |
| Tastaturbelegungen | libxkbcommon, xkeyboard-config | Tastencodes in Symbole, in jedem Layout |
| Seat | libseat (der eingebaute Backend von seatd) | Zugriff auf die Display- und Eingabegeräte |
| Compositor | `eqos-compositor`, in Rust auf [Smithay](https://github.com/Smithay/smithay) | Fenster, Zeiger, Fokus, das Wayland-Protokoll |

Der Kernel wird mit `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` und
`CONFIG_VIRTIO_INPUT` gebaut. Die Treiber für echte GPUs, zuerst amdgpu, kommen mit dem
Hardware-Meilenstein, zusammen mit ihrer Firmware.

## Der Compositor

`eqos-compositor` ist der eigene von eQuanticOS, in `desktop/compositor`: Der Bildschirm, die Fenster,
die Eingabe und die Animation sind die Stellen, an denen man die Qualität des Systems spürt, und sie
zu besitzen macht das Designsystem eQuantic Glass zu mehr als einem Theme. Gebaut wird er vom Rezept
`eqos-desktop`, das den Cargo-Workspace `desktop/` aus diesem Repository für x86_64 kompiliert.

Was er heute kann:

- **Bildschirm.** Er nimmt das erste angeschlossene Display über libseat, setzt dessen bevorzugten
  Modus und zeichnet jedes Bild mit pixman in einen aus einem kleinen Swapchain von Dumb-Buffern, der
  durch einen atomaren Commit und danach durch Page Flips angezeigt wird. Ein Bild wartet auf das
  Vblank des vorherigen, und die Clients erhalten ihre Frame-Callbacks, wenn es kommt. Damage-Tracking
  zeichnet nur neu, was sich geändert hat.
- **Fenster.** wl_compositor, wl_shm, xdg-shell, wl_seat, wl_data_device und wl_output. Ein neues
  Fenster wird auf dem Bildschirm zentriert, nach vorn geholt und erhält die Tastatur. Ein Klick holt
  das Fenster unter dem Zeiger nach vorn und fokussiert es.
- **Eingabe.** libinput über den Seat: relative und absolute Zeigerbewegung, Tasten, Scrollen und
  Tastenanschläge, mit einer Tastaturbelegung aus xkeyboard-config. Der Zeiger ist ein Pfeil, den der
  Compositor selbst zeichnet.

Er läuft als `eqos-compositor.service`, eine Unit mit `Type=notify`: systemd betrachtet ihn als
gestartet, sobald sein erstes Bild auf dem Bildschirm ist, sodass ein Boot, der `running` erreicht,
einen Desktop hat. Clients finden ihn unter `/run/equanticos-desktop/wayland-0`.

Ohne Mesa gibt es kein GBM, daher wird der `DrmCompositor` von Smithay (der es braucht) noch nicht
verwendet: Das Modul `screen.rs` des Compositors steuert die KMS-Oberfläche und den Swapchain selbst.
Dieses Modul ist es, das der GPU-Weg ersetzt.

## Der Beweis

Der Test des Images `desktop` bedient den Compositor so, wie ein Mensch es täte, und liest jedes
Ergebnis vom Bildschirm zurück ([Tests](Testing-de#den-bildschirm-prüfen)):

1. `boot-check` startet `probe-client`, einen Wayland-Client, der ein 640x400-Fenster in eQuantic-Grün
   (`#80b85c`) zeigt und auf einen Klick wartet.
2. Sobald der Compositor das Fenster auf dem Bildschirm meldet, macht forge einen Screenshot und
   prüft den Desktop (`#0f2540`) und das Fenster, zentriert. Dann bewegt es den Zeiger über das
   virtio-Tablet von QEMU in die Mitte des Bildschirms.
3. Sobald der Compositor meldet, dass sich der Zeiger bewegt hat, prüft forge den weißen Pfeil an
   dieser Stelle und das Fenster daneben und klickt.
4. Der Klick muss den Client erreichen, der ausgibt, wo er in seinem Fenster gelandet ist, und
   `boot-check` meldet den Boot als sauber.

```bash
./eqos test desktop
```

```
  screen 1/3  1280x800, 4 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 2/3  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_CLIENT_CLICK button=272 x=320 y=200
  screen 3/3  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

Die Prüfung scheitert laut: Wird sie gebeten, unter dem Pfeil Schwarz zu finden, bricht derselbe Test
bei Schritt 2 ab, mit `(642,406) is #ffffff, expected #000000`. Ihre erste Version, in Meilenstein 5a,
fing auf, dass der Screenshot das Standard-VGA von q35 statt virtio-gpu las; Test-Boots mit Display
haben seitdem kein Standard-VGA mehr.

## Die Marker des Compositors

In einem Test-Boot (`equanticos.test=1`) gibt der Compositor eine Zeile pro Fakt aus, den der Test
prüft; außerhalb von Tests gibt er nichts aus:

| Zeile | Wann |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0` | sein erstes Bild ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h>` | ein Bild mit einem neuen Fenster ist auf dem Bildschirm |
| `EQUANTICOS_POINTER x=<x> y=<y>` | ein Bild mit dem Zeiger dort, wohin die Eingabe ihn bewegt hat, ist auf dem Bildschirm |

Jede wird beim Vblank des Bildes ausgegeben, das sie zeigt, nicht wenn das Bild gezeichnet wird, sodass
ein Screenshot auf der Zeile zeigt, was sie sagt.
