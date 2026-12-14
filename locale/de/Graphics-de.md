# Grafik

> 🌐 Diese Seite auf: [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · **Deutsch**

Der Desktop wird von unten nach oben gebaut, und jede Schicht wird durch das bewiesen, was den
Bildschirm erreicht. Heute hat eQuanticOS einen eigenen Wayland-Compositor: Er zeigt das Fenster eines
Clients, folgt dem Zeiger und reicht Klicks und Tasten an das Fenster darunter weiter und zeichnet mit
OpenGL ES über Mesa (llvmpipe, wo kein GPU-Treiber das Display beansprucht) und zeichnet Text in der Schriftart der Oberfläche. Die Shell kommt als Nächstes ([Roadmap](Roadmap-de)).

## Der Stack

| Schicht | Komponente | Aufgabe |
|---|---|---|
| Display | KMS des Kernels, `virtio-gpu` in QEMU | Modi, Anschlüsse, die Puffer auf dem Bildschirm |
| Zeichnen | Mesa: GBM, EGL, OpenGL ES, und llvmpipe auf LLVM | Puffer, die das Display ausliest, und das Zeichnen hinein; llvmpipe, wo kein GPU-Treiber das Display beansprucht |
| Eingabe | evdev, libevdev, mtdev, libinput | Tastaturen, Mäuse, Touchpads und Tablets |
| Tastaturbelegungen | libxkbcommon, xkeyboard-config | Tastencodes in Symbole, in jedem Layout |
| Seat | libseat (der eingebaute Backend von seatd) | Zugriff auf die Display- und Eingabegeräte |
| Compositor | `eqos-compositor`, in Rust auf [Smithay](https://github.com/Smithay/smithay) | Fenster, Zeiger, Fokus, das Wayland-Protokoll |
| Clients | libwayland, das EGL von Mesa auf Wayland | worauf C-Clients und EGL aufbauen |
| Text | cosmic-text und Inter unter `/usr/share/fonts` | Shaping, Layout und Rasterung, in der Schriftart der Oberfläche |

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
- **Fenster.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, wl_seat, wl_data_device und wl_output. Ein neues
  Fenster wird auf dem Bildschirm zentriert, nach vorn geholt und erhält die Tastatur. Ein Klick holt
  das Fenster unter dem Zeiger nach vorn und fokussiert es.
- **Eingabe.** libinput über den Seat: relative und absolute Zeigerbewegung, Tasten, Scrollen und
  Tastenanschläge, mit einer Tastaturbelegung aus xkeyboard-config. Der Zeiger ist ein Pfeil, den der
  Compositor selbst zeichnet.

Er läuft als `eqos-compositor.service`, eine Unit mit `Type=notify`: systemd betrachtet ihn als
gestartet, sobald sein erstes Bild auf dem Bildschirm ist, sodass ein Boot, der `running` erreicht,
einen Desktop hat. Clients finden ihn unter `/run/equanticos-desktop/wayland-0`.

Mesa wird mit llvmpipe gebaut, seinem Software-Renderer: Er kompiliert Shader mit LLVM (aus dem
Quellcode gebaut, nur das X86-Target, eine gemeinsame `libLLVM`) zum eigenen Code der CPU und verteilt
das Zeichnen auf jeden Kern. Auf einem Display, das kein GPU-Treiber beansprucht, etwa dem virtio-gpu
von QEMU, fällt GBM auf `kms_swrast` zurück, das mit llvmpipe in Dumb-Buffer zeichnet: Der Compositor
führt in jedem Test denselben OpenGL-ES-Weg aus wie später auf einer GPU. GPU-Treiber (zuerst radeonsi)
kommen mit echter Hardware.

Ein Bild wird gezeichnet, bevor es gezeigt wird. Kann das Display den Fence des Bildes annehmen
(`IN_FENCE_FD`), wartet der Kernel darauf; kann es das nicht, wie bei virtio-gpu, wartet der Compositor
selbst auf das Bild, bevor er es an KMS übergibt, wie es `needs_sync()` von Smithay verlangt. llvmpipe
zeichnet in Threads, und ohne dieses Warten erreichte ein zuletzt gezeichnetes Fenster den Bildschirm
als das, was darunter lag. Der Zeiger wird ins Bild gezeichnet statt auf eine Cursor-Plane, weil der Screendump von QEMU die Cursor-Plane
von virtio-gpu nicht zeigt und ein Test, der den Zeiger nicht sehen kann, ihn nicht beweisen kann.

## Text

Der Compositor zeichnet Text mit [cosmic-text](https://github.com/pop-os/cosmic-text), in Rust: rustybuzz
formt einen String (Shaping), fontdb findet die Schriften unter `/usr/share/fonts`, und swash rasterisiert
die Glyphen. Der COSMIC-Desktop zeichnet seinen Text damit, auf derselben Smithay-Basis. FreeType,
HarfBuzz und fontconfig, die GTK und Qt benutzen, kommen mit dem ersten Client-Toolkit.

Das Desktop-Image liefert Inter aus (das Rezept `font-inter`), die Schriftart, die das Designsystem
eQuantic Glass für die Oberfläche nennt, als statisches TrueType Regular, Medium, SemiBold und Bold.
JetBrains Mono, die Festbreitenschrift des Designs, kommt mit dem ersten Text in Festbreitenschrift.

Der erste Text des Compositors ist ein Label, "eQuanticOS" in Inter SemiBold in 20 px, 24 px vom linken
und vom unteren Rand des Desktops, hinter jedem Fenster. Es wird einmal in ein Bild rasterisiert, das der
Renderer wie den Zeiger zeichnet. Ein System ganz ohne Schrift bekommt trotzdem seinen Desktop: Dort, wo
das Label wäre, wird nichts gezeichnet, und der Compositor sagt es.

## Clients

Ein Wayland-Client übergibt dem Compositor den Inhalt seines Fensters in einem Puffer, auf eine von zwei
Arten, und der Compositor nimmt beide:

- **wl_shm**: Pixel im gemeinsamen Speicher, von der CPU gezeichnet. Der Compositor lädt sie in OpenGL ES
  hoch.
- **linux-dmabuf**: ein Puffer auf der GPU, als dma-buf-Dateideskriptor übergeben, den der Compositor ohne
  Kopieren in OpenGL ES importiert. Der Compositor gibt die Formate an, die sein Renderer lesen kann,
  und das Gerät, auf dem sie zu allokieren sind (der Render-Node).

Clients, die mit OpenGL ES zeichnen, tun es über das EGL von Mesa und dessen Wayland-Plattform, auf
libwayland. In QEMU hat Mesa keinen Treiber für den Render-Node von virtio-gpu, daher fällt ein
EGL-Client auf Software zurück und sendet wl_shm-Puffer (Mesa sagt dabei `failed to create dri2 screen`
auf der Konsole, wie es das tut). Auf einer GPU sendet er dma-bufs.

## Der Beweis

Der Test des Images `desktop` verlangt zuerst, dass der Compositor meldet, mit OpenGL ES zu zeichnen
über llvmpipe (`renderer=gles:llvmpipe` in QEMU): Er hat keinen anderen Renderer, und der Test stellt
es sicher. Auch der GL-Client muss mit llvmpipe gezeichnet haben: `boot-check` meldet seinen Renderer am Ende der
letzten Zeile des Boots (`gl=llvmpipe`), und der Test verlangt ihn dort. Dann bedient er den Compositor so, wie ein Mensch es täte, und liest jedes Ergebnis vom Bildschirm
zurück ([Tests](Testing-de#den-bildschirm-prüfen)):

1. Der Compositor meldet das Label und die Familie, die das Schriftsystem dafür gewählt hat, und der
   Test verlangt `font=Inter`, dann vergleicht er die Region des Labels auf dem Bildschirm Pixel für
   Pixel mit einem Referenzbild, `images/desktop/golden/label.ppm`: Ein anderer String, eine andere
   Größe, ein anderer Schnitt oder eine andere Schrift lässt ihn scheitern.
2. `boot-check` startet drei Wayland-Clients, einen nach dem anderen, sodass jedes Fenster zentriert über
   dem vorherigen liegt:
   - `probe-client`, in Rust, ein 640x400-Fenster in eQuantic-Grün (`#80b85c`) in einem wl_shm-Puffer;
   - `probe-dmabuf`, in C, ein 480x300-Fenster in eQuantic-Limette (`#acf27f`) in einem Dumb-Buffer, den
     er auf dem Display-Gerät allokiert und über linux-dmabuf übergibt, sodass der dma-buf-Weg auch in
     QEMU bewiesen wird;
   - `probe-gl`, in C, ein 320x200-Fenster, mit OpenGL ES über EGL in eQuantic-Blau (`#1f6fd1`)
     geleert, das auf einen Klick wartet.
3. Der Compositor meldet jedes Fenster mit der Art Puffer, die er erhalten hat, und der Test verlangt
   `buffer=shm` für das erste und `buffer=dmabuf` für das zweite. Der GL-Client meldet den Renderer,
   mit dem er gezeichnet hat, seine EGL-Konfiguration (`alpha`, und `visual`,
   das Format der Puffer, die der Compositor erhält) und den Pixel, den er von dem Gezeichneten
   zurückgelesen hat (`drawn`): Widerspricht der Bildschirm, sagt diese Zeile, welche Seite falsch liegt.
4. Sobald das GL-Fenster auf dem Bildschirm ist, macht forge einen Screenshot und prüft den Desktop
   (`#0f2540`) und die drei Fenster, ineinander gestapelt. Dann bewegt es den Zeiger über das
   virtio-Tablet von QEMU in die Mitte des Bildschirms.
5. Sobald der Compositor meldet, dass sich der Zeiger bewegt hat, prüft forge den weißen Pfeil an
   dieser Stelle und das GL-Fenster daneben und klickt.
6. Der Klick muss den GL-Client erreichen, der ausgibt, wo er in seinem Fenster gelandet ist, und
   `boot-check` meldet den Boot als sauber.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe
  screen 1/7  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/7  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 3/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 4/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 5/7  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 6/7  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 7/7  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received gl=llvmpipe
  PASS
```

Die Prüfung scheitert laut: Wird sie gebeten, unter dem Pfeil Schwarz zu finden, bricht derselbe Test
beim Schritt des Zeigers ab, mit `(642,406) is #ffffff, expected #000000`; wird das Label Bold statt
SemiBold gezeichnet, bricht er beim Schritt des Labels ab, mit `748 of 8448 pixels differ`; und ohne Inter
im Image nennt er den Screen-Schritt, der nie kam, während der Compositor `font=none` meldet. Ohne das Warten des Compositors auf ein gezeichnetes Bild
bricht der Schritt des GL-Fensters ab, mit `(512,320) is #acf27f, expected #1f6fd1`: Der Client zeichnete
sein Blau (`drawn=#1f6fd1ff`), und der Bildschirm behielt das Fenster darunter. Ihre erste Version, in
Meilenstein 5a, fing auf, dass der Screenshot das Standard-VGA von q35 statt virtio-gpu las; Test-Boots
mit Display haben seitdem kein Standard-VGA mehr.

## Die Marker des Compositors

In einem Test-Boot (`equanticos.test=1`) gibt der Compositor eine Zeile pro Fakt aus, den der Test
prüft; außerhalb von Tests gibt er nichts aus:

| Zeile | Wann |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | sein erstes Bild ist auf dem Bildschirm |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | mit seinem ersten Bild: das Label, die Familie, die das Schriftsystem gewählt hat (`none` ohne Schriften), und wo es liegt |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | ein Bild mit einem neuen Fenster ist auf dem Bildschirm |
| `EQUANTICOS_POINTER x=<x> y=<y>` | ein Bild mit dem Zeiger dort, wohin die Eingabe ihn bewegt hat, ist auf dem Bildschirm |

Jede wird beim Vblank des Bildes ausgegeben, das sie zeigt, nicht wenn das Bild gezeichnet wird, sodass
ein Screenshot auf der Zeile zeigt, was sie sagt.
