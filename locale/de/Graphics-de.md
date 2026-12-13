# Grafik

> 🌐 Diese Seite auf: [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · **Deutsch**

Der Desktop wird von unten nach oben gebaut, und jede Schicht wird durch das bewiesen, was den
Bildschirm erreicht. Heute hat eQuanticOS einen eigenen Wayland-Compositor: Er zeigt das Fenster eines
Clients, folgt dem Zeiger und reicht Klicks und Tasten an das Fenster darunter weiter und zeichnet mit
OpenGL ES über Mesa. Clients, die selbst mit der GPU zeichnen, kommen als Nächstes ([Roadmap](Roadmap-de)).

## Der Stack

| Schicht | Komponente | Aufgabe |
|---|---|---|
| Display | KMS des Kernels, `virtio-gpu` in QEMU | Modi, Anschlüsse, die Puffer auf dem Bildschirm |
| Zeichnen | Mesa: GBM, EGL, OpenGL ES | Puffer, die das Display ausliest, und das Zeichnen hinein; vorerst softpipe darunter |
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

- **Bildschirm.** Er nimmt das erste angeschlossene Display über libseat und setzt dessen bevorzugten
  Modus. GBM allokiert Puffer, die das Display auslesen kann, EGL und OpenGL ES zeichnen hinein, und
  der `DrmCompositor` von Smithay führt den Swapchain, zeichnet nur neu, was sich geändert hat, und
  flippt. Ein Bild wartet auf das Vblank des vorherigen, und die Clients erhalten ihre
  Frame-Callbacks, wenn es kommt.
- **Fenster.** wl_compositor, wl_shm, xdg-shell, wl_seat, wl_data_device und wl_output. Ein neues
  Fenster wird auf dem Bildschirm zentriert, nach vorn geholt und erhält die Tastatur. Ein Klick holt
  das Fenster unter dem Zeiger nach vorn und fokussiert es.
- **Eingabe.** libinput über den Seat: relative und absolute Zeigerbewegung, Tasten, Scrollen und
  Tastenanschläge, mit einer Tastaturbelegung aus xkeyboard-config. Der Zeiger ist ein Pfeil, den der
  Compositor selbst zeichnet.

Er läuft als `eqos-compositor.service`, eine Unit mit `Type=notify`: systemd betrachtet ihn als
gestartet, sobald sein erstes Bild auf dem Bildschirm ist, sodass ein Boot, der `running` erreicht,
einen Desktop hat. Clients finden ihn unter `/run/equanticos-desktop/wayland-0`.

Mesa wird vorerst nur mit softpipe gebaut. Auf einem Display, das kein GPU-Treiber beansprucht, etwa
dem virtio-gpu von QEMU, fällt GBM auf `kms_swrast` zurück, das mit softpipe in Dumb-Buffer zeichnet:
Der Compositor führt in jedem Test denselben OpenGL-ES-Weg aus wie später auf einer GPU. Der Zeiger
wird ins Bild gezeichnet statt auf eine Cursor-Plane, weil der Screendump von QEMU die Cursor-Plane
von virtio-gpu nicht zeigt und ein Test, der den Zeiger nicht sehen kann, ihn nicht beweisen kann.

## Der Beweis

Der Test des Images `desktop` verlangt zuerst, dass der Compositor meldet, mit OpenGL ES zu zeichnen
(`renderer=gles:softpipe` in QEMU): Er hat keinen anderen Renderer, und der Test stellt es sicher.
Dann bedient er den Compositor so, wie ein Mensch es täte, und liest jedes Ergebnis vom Bildschirm
zurück ([Tests](Testing-de#den-bildschirm-prüfen)):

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
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:softpipe
  screen 1/4  seen
  screen 2/4  1280x800, 4 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 3/4  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_CLIENT_CLICK button=272 x=320 y=200
  screen 4/4  seen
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
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | sein erstes Bild ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h>` | ein Bild mit einem neuen Fenster ist auf dem Bildschirm |
| `EQUANTICOS_POINTER x=<x> y=<y>` | ein Bild mit dem Zeiger dort, wohin die Eingabe ihn bewegt hat, ist auf dem Bildschirm |

Jede wird beim Vblank des Bildes ausgegeben, das sie zeigt, nicht wenn das Bild gezeichnet wird, sodass
ein Screenshot auf der Zeile zeigt, was sie sagt.
