# Grafik

> 🌐 Diese Seite auf: [English](Graphics) · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · **Deutsch**

Der Desktop wird von unten nach oben gebaut, und jede Schicht wird durch das bewiesen, was den
Bildschirm erreicht. Heute hat eQuanticOS einen eigenen Wayland-Compositor: Er zeigt die Fenster der
Clients in eigenen Rahmen, deren Titelleisten sie verschieben, schließen, maximieren und
wiederherstellen, folgt dem Zeiger und reicht Klicks und Tasten an das Fenster darunter weiter, zeichnet
mit OpenGL ES über Mesa (llvmpipe, wo kein GPU-Treiber das Display beansprucht), zeichnet Text in der
Schriftart der Oberfläche und zeichnet die obere Leiste mit der aktiven App und der Uhr. Der Rest der
Shell kommt als Nächstes ([Roadmap](Roadmap-de)).

## Der Stack

| Schicht | Komponente | Aufgabe |
|---|---|---|
| Display | KMS des Kernels, `virtio-gpu` in QEMU | Modi, Anschlüsse, die Puffer auf dem Bildschirm |
| Zeichnen | Mesa: GBM, EGL, OpenGL ES, und llvmpipe auf LLVM | Puffer, die das Display ausliest, und das Zeichnen hinein; llvmpipe, wo kein GPU-Treiber das Display beansprucht |
| Eingabe | evdev, libevdev, mtdev, libinput | Tastaturen, Mäuse, Touchpads und Tablets |
| Tastaturbelegungen | libxkbcommon, xkeyboard-config | Tastencodes in Symbole, in jedem Layout |
| Seat | logind, über libseat; der Systembus von dbus-broker; Linux-PAM | die Sitzung des Compositors auf seat0 und der Zugriff auf die Display- und Eingabegeräte |
| Compositor | `eqos-compositor`, in Rust auf [Smithay](https://github.com/Smithay/smithay) | Fenster und ihre Rahmen, Zeiger, Fokus, das Wayland-Protokoll |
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
- **Fenster.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, xdg-decoration, wl_seat, wl_data_device
  und wl_output. Ein neues Fenster wird mit seiner Titelleiste auf dem Bildschirm zentriert, nach vorn
  geholt und erhält die Tastatur, und seinem Client wird gesagt, dass es aktiv ist. Ein Klick holt das
  Fenster unter dem Zeiger nach vorn und fokussiert es; wird das fokussierte Fenster geschlossen,
  übernimmt das oberste Fenster die Tastatur.
- **Eingabe.** libinput über den Seat: relative und absolute Zeigerbewegung, Tasten, Scrollen und
  Tastenanschläge, mit einer Tastaturbelegung aus xkeyboard-config. Der Zeiger ist ein Pfeil, den der
  Compositor selbst zeichnet.
- **Sitzung.** Er läuft in einer logind-Sitzung vom Typ `wayland` auf seat0 und VT 1. Seine Unit nennt
  einen PAM-Dienst, `PAMName=eqos-compositor`, sodass systemd diesen Stack ausführt, bevor es ihn
  startet, und `pam_systemd` von Linux-PAM registriert die Sitzung; libseat bezieht dann die Display-
  und Eingabegeräte von logind, über den Systembus, den dbus-broker betreibt. libseat wird nur mit dem
  logind-Backend gebaut, sodass ein Compositor, der keine Sitzung erhält, nicht startet, statt die
  Geräte selbst zu öffnen.

Er läuft als `eqos-compositor.service`, eine Unit mit `Type=notify`: systemd betrachtet ihn als
gestartet, sobald sein erstes Bild auf dem Bildschirm ist, sodass ein Boot, der `running` erreicht,
einen Desktop hat. Clients finden ihn unter `/run/user/0/wayland-0`, dem Laufzeitverzeichnis seiner
Sitzung.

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

## Fensterrahmen

Ein Fenster, dessen Client darum bittet, erhält den Rahmen des Systems, so wie ihn das Design-Canvas
zeichnet (Boards 02 und 03 von eQuantic Glass). Ein Client bittet über das Protokoll xdg-decoration
darum, und der Compositor zeichnet den Rahmen bevorzugt selbst; ein Client, der nie darum bittet,
zeichnet seinen eigenen, wie es das Protokoll vorsieht, sodass ein Toolkit, das seine eigene Titelleiste
zeichnet, nie zwei bekommt.

Der Rahmen ist die kompakte Titelleiste:

- 32 px hoch über dem Inhalt des Fensters, ihre oberen Ecken mit Radius 12 gerundet, und ein 1 px
  breiter Rand um das Fenster, Weiß mit 16 %, der den gerundeten unteren Ecken des Fensters folgt;
- der Titel in Inter 13/600, auf dem Fenster zentriert und mit Auslassungspunkten gekürzt, wenn er nicht
  passt;
- links Schließen, Minimieren und Maximieren: 14-px-Quadrate mit r 4, im Abstand von 24 px, jedes mit
  einer Trefferfläche von 24 × 24. Sie sind rot, bernsteinfarben und grün auf dem aktiven Fenster und
  neutral auf den anderen, wo der Titel auf die Hälfte und die Leiste auf 70 % verblasst. Ihre Glyphen
  erscheinen, solange der Zeiger über ihnen steht.

Was die Leiste tut:

- ein Ziehen an ihr verschiebt das Fenster, dessen Leiste den Bildschirm nie nach oben verlässt;
- ein Doppelklick maximiert das Fenster oder stellt es wieder her;
- Schließen bittet den Client, sich zu schließen (`xdg_toplevel.close`);
- Maximieren bittet den Client, den Arbeitsbereich zwischen der oberen Leiste und dem Dock zu füllen,
  und ein zweiter Druck stellt die Größe und den Platz wieder her, die das Fenster hatte. Das Fenster
  bewegt sich erst, wenn der Client den neuen Zustand übernimmt, sodass der Bildschirm es nie auf
  halbem Weg zeigt;
- Minimieren nimmt das Fenster vom Bildschirm, zur Kachel seiner App im [Dock](#das-dock), wo ein
  Klick es zurückholt;
- ein Druck dimmt eine Schaltfläche, die erst beim Loslassen über ihr selbst auslöst; wer den Zeiger vor
  dem Loslassen wegbewegt, bricht sie ab.

Die Leiste ist ein Bild, das `desktop/chrome` (das Crate `eqos-chrome`) auf der CPU zeichnet: Formen,
nach Abdeckung gemalt, sodass die Kanten geglättet sind, und der Titel über denselben Textcode wie das
Label. Sie wird nur neu gezeichnet, wenn sich ändert, was sie zeigt, und die Tests des Crates lesen ihre
Pixel auf dem Build-Rechner.

### Ecken und Schatten

Ein gerahmtes Fenster hat eine einzige Form: seine Leiste, sein Inhalt und sein Rand zusammen, mit
12-px-Ecken rundum, dem Radius der kompakten Leiste. Den Rest dieser Form zeichnet der Compositor mit
Shadern, über das, was Smithay für eigenes Zeichnen anbietet (`desktop/compositor/src/shape.rs`):

- **die unteren Ecken**: Die Surfaces des Clients werden durch einen Textur-Shader gezeichnet, der an
  die Stelle des Standard-Shaders von Smithay tritt und sie auf die Form innerhalb des Rands
  zuschneidet, 11 px, sodass der Inhalt, der Rand und das Äußere die Mittelpunkte ihrer Ecken teilen.
  Der Zuschnitt wird in den eigenen Pixeln des Rahmens berechnet, sodass er jede Surface des Fensters
  gleich zuschneidet; die Popups eines Fensters werden nie zugeschnitten;
- **der Rand** unterhalb der Leiste ist ein Ring zwischen der Form und der um 1 px nach innen
  versetzten Form, sodass er der Kurve folgt;
- **der Schatten** ist die Elevation des Designs: e2, `0 40 90` Schwarz mit 55 %, auf dem aktiven
  Fenster, und e1, `0 18 40` Schwarz mit 35 %, auf den anderen. Er ist die Form des Fensters, durch
  einen Gauß mit dem halben Unschärferadius weichgezeichnet, so wie CSS einen box-shadow liest, und
  nur außerhalb der Form zu sehen, sodass die durchscheinende Leiste den Desktop hinter sich zeigt.

Ein maximiertes Fenster schließt mit dem Bildschirm ab: ungerundete Ecken, kein Zuschnitt, kein
Schatten. Der Zeiger erreicht ein Fenster nur auf seiner Form oder seinen Griffen (unten); eine
weggeschnittene Ecke liegt innerhalb des Griffs ihrer Ecke.

Der Shader des Schattens nimmt die Unschärfe des ungerundeten Rechtecks in geschlossener Form, ein
Produkt zweier Fehlerfunktionen, und zieht ab, was die Ecken wegschneiden, an vier abgetasteten Zeilen
in jedem Band der Ecken. Dasselbe Modell läuft auf der CPU in `eqos-chrome`, dessen Tests es an der
Mathematik messen, und der Desktop-Test liest die Pixel des Shaders bei den Werten, die dieses Modell
ergibt.

### Größenänderung

Die Größe eines gerahmten Fensters wird an seinen Griffen geändert, so wie Board 10 des Design-Canvas
sie zeichnet:

- jede Seite hat ein 8 px breites Band, 6 px außerhalb des Rahmens und 2 px innerhalb, sodass sich
  auch ein Fenster, das am Rand des Bildschirms anliegt, in der Größe ändern lässt; jede Ecke hat ein
  16-px-L entlang beider Seiten, das dort gewinnt, wo sich die Seiten treffen. Ein Griff gehört dem
  Fenster, das er umrahmt, und liegt über allem, was darunter ist, und ein maximiertes Fenster hat
  keine;
- über einem Griff ist der Zeiger ein Doppelpfeil, ↔ oder ↕ an einer Seite und ein diagonaler an
  einer Ecke, und der Griff leuchtet als 2 px breite Linie in accent-300 entlang des Rahmens auf, die
  seinen gerundeten Ecken folgt;
- ein Ziehen gibt dem Fenster die Größe, die der Zeiger vorgibt: Der Compositor konfiguriert den Client
  mit dem Zustand `resizing` von xdg-shell, einmal pro Stapel von Eingaben statt bei jeder Bewegung,
  und hält die nicht gezogenen Seiten dort, wo sie waren, während der Client jede Größe übernimmt. Ein
  Fenster bleibt innerhalb des Minimums und Maximums seines Clients und nicht kleiner als 160x80, Platz
  für die Schaltflächen seiner Leiste, und ein Ziehen an seiner Oberseite bringt seine Leiste nie unter
  die obere Leiste. Ein Client, der seinen eigenen Rahmen zeichnet, kann dasselbe Ziehen starten
  (`xdg_toplevel.resize`).

Der Compositor meldet die neue Geometrie, sobald das Ziehen endet (`EQUANTICOS_WINDOW_RESIZED`).

### Einrasten

Ein an seiner Leiste gezogenes Fenster rastet an den Rändern des Bildschirms ein, so wie Board 10 es
zeichnet. Der Zeiger entscheidet, nicht das Fenster:

- am oberen Rand (in der oberen Leiste oder bis zu 2 px darunter) wird das Fenster maximiert;
- am linken oder rechten Rand (bis zu 2 px) füllt es diese Hälfte des Arbeitsbereichs;
- an einer Seite, bis zu 72 px vom oberen oder unteren Ende des Arbeitsbereichs entfernt, füllt es
  dieses Viertel.

Ein Ziel wird scharf, sobald der Zeiger 150 ms darauf geblieben ist, sodass ein schnelles Ziehen über
einen Rand hinweg nie versehentlich einrastet. Ein gläserner Umriss zeigt es dann unter dem gezogenen
Fenster: das Ziel um 6 px nach innen versetzt, Ecken von 14, accent-300 mit 14 % innerhalb eines 2 px
breiten Rands mit 80 %. Loslassen lässt das Fenster einrasten; verlässt der Zeiger vorher das Ziel
oder wird losgelassen, bevor es scharf ist, nicht. Das Einrasten konfiguriert den Client mit der
Größe des Ziels und den xdg-shell-Zuständen `tiled` der Seiten des Arbeitsbereichs, die es berührt,
so wie Mutter es einem allein eingerasteten Fenster mitteilt, und verschiebt das Fenster dorthin,
sobald der Client diese Größe übernimmt. Hälften und Viertel teilen den Arbeitsbereich genau auf.

Ein eingerastetes oder maximiertes Fenster, das 3 px an seiner Leiste gezogen wird, nimmt wieder die
Größe an, die es vorher hatte, und sobald sein Client sie übernimmt, liegt es unter dem Zeiger, wobei
die Stelle seiner Leiste, die der Zeiger hielt, im selben Verhältnis bleibt, so wie GNOME, KWin und
COSMIC es alle halten. Ein eingerastetes Fenster, dessen Größe an seinen Griffen geändert wird,
schwebt danach frei in seiner neuen Größe.

Solange kein Ziel unter dem Zeiger liegt, werden die Seiten des gezogenen Fensters von den Linien in
ihrer Nähe angezogen, die magnetischen Ränder des Boards: Jede Seite seines Rahmens, die bis zu 8 px
von einer Linie entfernt ist, landet auf ihr. Die Linien sind die Seiten des Arbeitsbereichs und die
Seiten jedes anderen Fensters, das nicht maximiert ist und auf gleicher Höhe mit ihm liegt (sich mit
ihm überschneidet oder quer dazu höchstens 40 px von ihm entfernt ist), zuerst waagerecht, dann
senkrecht, wobei die nähere der beiden Seiten eines Fensters gewinnt. Die Linie, die eine Seite
genommen hat, erscheint als Hilfslinie, solange das Ziehen dauert: 1 px accent-300 mit einem 6 px
breiten Schein, auf dem äußersten Pixel der Seite selbst, quer über den Arbeitsbereich, über jedem
Fenster und unter der oberen Leiste und dem Dock. Es ist eine Anziehung, wie die von KWin und
COSMIC, statt eines Widerstands wie bei GNOME, der eine Seite nur aufhält, während sie über einen
Rand hinausgeht; und keiner von ihnen zeichnet eine Hilfslinie. Bei gedrückter Alt-Taste wird das
gezogene Fenster weder angezogen noch eingerastet.

### Einrast-Assistent und gemeinsame Ränder

Sobald ein an eine Hälfte gezogenes Fenster dort erscheint, bietet der Einrast-Assistent die anderen
Fenster für die frei gebliebene Hälfte an, so wie Board 10 es zeichnet. Die freie Hälfte wird
abgedunkelt, #0b1020 mit 35 %, und eine gläserne Karte in ihrer Mitte zeigt "Fill the other side",
eine Pille pro anderem Fenster, das vorderste zuerst, mit dem Namen seiner App und der Farbe seiner
Kachel im Dock, und "Not now". Loslassen auf einer Pille lässt dieses Fenster in der freien Hälfte
einrasten und holt es nach vorn. Ein Name wird nach 320 px abgeschnitten, wie das Label des Docks,
und die Karte bietet nur die vordersten Fenster an, die in die Hälfte passen, 14 im Arbeitsbereich.
"Not now", Esc, ein Drücken irgendwo außerhalb der Karte, ein neues Ziehen oder eine neue
Größenänderung, oder wenn das eingerastete Fenster seine Hälfte verlässt oder geschlossen wird: All
das schließt sie. Ohne ein anderes Fenster, oder wenn schon ein Fenster in der anderen Hälfte oder
einem ihrer Viertel eingerastet ist, öffnet sich keine Karte. macOS bietet die freie Seite in Split
View genauso an, im Vollbild, und Windows und der Tiling Assistant von Ubuntu tun es auf dem
Desktop, Letzterer mit einem App-Umschalter; GNOME, KWin und COSMIC bieten nichts an. Ein
Viertel lässt ein L aus drei Vierteln frei, nicht ein einziges Rechteck, deshalb öffnet nur eine
Hälfte die Karte.

Eine Seite, die sich zwei Fenster teilen, ändert die Größe beider, wie es der Trenner von Split View
unter macOS tut. Wird eine Seite eines Fensters gezogen und trifft die gegenüberliegende Seite eines
anderen Fensters auf sie, bis auf 2 px (die 1 px breiten Ränder der Rahmen) auf mehr als 40 px
Länge, folgt die andere Seite der gezogenen, und die Linie hält dort an, wo eines der beiden Fenster
seine kleinste Größe erreicht, so wie Mutters Tile-Match und die Tiles von KWin es halten. Das gilt
für zwei beliebige Fenster, deren Seiten aufeinandertreffen, nicht nur für eingerastete: Die
magnetischen Ränder richten Fenster aneinander aus, und ein gemeinsamer Rand ist das, wofür man sie
ausrichtet. Beide Fenster schweben danach frei in ihren neuen Größen, wie es ein eingerastetes
Fenster nach einer Größenänderung tut; Split View, Mutter, KWin und Windows halten das Paar im neuen
Verhältnis zusammen.

### Das Fenstermenü

Lässt man den Zeiger 400 ms auf der Maximieren-Schaltfläche eines Fensters ruhen, der grünen, öffnet
sich darunter das Fenstermenü, so wie macOS es seit Sequoia von derselben Schaltfläche aus anbietet
und Windows 11 von seiner eigenen Maximieren-Schaltfläche aus. Board 20 zeichnet es: 308 px
Thick-Glas, seine eigene Farbe mit 82 %, mit seinem Schatten. Der Reihe nach:

- **Return to previous size**, als Erstes, sobald das Fenster eingerastet oder maximiert ist.
- **Move & resize**: die linke, rechte, obere und untere Hälfte.
- **Fill & arrange**: den Bildschirm füllen, nebeneinander, drei und vier. Eine Anordnung platziert
  das Fenster und die Fenster direkt dahinter in ihrer Stapelreihenfolge, so wie macOS seine
  "nächsten Fenster" platziert; eine Kachel ist abgeblendet, solange nicht genug Fenster dahinter
  liegen.
- **Move to display**, abgeblendet, solange es nur einen Bildschirm gibt, was die Fußzeile sagt.
- **Centre**: das Fenster in der Mitte des Arbeitsbereichs, in seiner Größe oder in der Größe, zu
  der es zurückkehrt.

Über einer Auswahl wird jedes Fenster, das sie platziert, dort umrandet, wo es landet, 4 px nach
innen versetzt: das eigene Fenster in accent, die anderen gestrichelt und mit Namen. Die Fußzeile
nennt die Auswahl und ihre Tasten. Ein Klick wirkt beim Loslassen über derselben Auswahl, und das
Fenster behält die Tastatur. Ein schneller Klick auf die Schaltfläche maximiert weiterhin: Ein
Drücken beendet das Verweilen. Das Menü bleibt 300 ms, nachdem der Zeiger es und die Schaltfläche
verlassen hat, und Esc, ein Drücken außerhalb davon oder ein Ziehen, eine Größenänderung, ein
Minimieren oder Schließen seines Fensters schließt es.

Die Tasten tun dasselbe ohne das Menü, am Fenster mit der Tastatur, und das Fenster sieht sie nie:

| Tasten | Was sie tun |
|---|---|
| Super ← / Super → | die linke / rechte Hälfte |
| Super Alt ↑ / Super Alt ↓ | die obere / untere Hälfte |
| Super ↑ | den Bildschirm füllen |
| Super ↓ | zur vorigen Größe zurück |
| Super Alt 2 / 3 / 4 | nebeneinander / drei / vier |
| Super C | zentrieren |
| Super Z | das Fenstermenü öffnen |

Super ist die Taste, die Nutzer von Windows und GNOME schon für die Hälften verwenden; macOS
verwendet Fn oder Globe mit Control, und C zum Zentrieren, was eQuanticOS beibehält. Vollbild,
"Keep above other windows", das Bewegen durch das Menü mit der Tastatur, das lange Drücken für Touch
und das Menü für Fenster, die ihren eigenen Rahmen zeichnen, kommen später.

## Die obere Leiste

Der Compositor zeichnet die obere Leiste des Design-Canvas (Board 07), 28 px hoch quer über den oberen
Rand des Bildschirms, über jedem Fenster. Sie wird im Compositor gezeichnet, so wie GNOME Shell seine
eigene zeichnet, statt von einem eigenen Client über layer-shell, wie es KDE Plasma und COSMIC tun: Das
Glas der Leiste braucht, was nur der Compositor sieht, nämlich was unter ihr liegt.

- **Das eQuantic-Symbol**, 22 px in der linken Ecke der Leiste, wo sich das Systemmenü öffnen wird. Es
  wird aus dem eigenen SVG des Design-Canvas gezeichnet: `eqos-chrome` liest die Pfaddaten, die es
  verwendet (absolute `M`, `L`, `C`, `Z`), und füllt sie nach Abdeckung, und ein Test hält die Kopie in
  `desktop/chrome/assets/` gleich der Datei des Canvas.
- **Der Name der aktiven App**, in Inter 13/600: der `Name` des Desktop-Eintrags für die app_id des
  fokussierten Fensters (`/usr/share/applications/<app_id>.desktop`), oder sonst der Titel des
  Fensters. GNOME hat den Namen der App aus seiner Leiste entfernt; eQuanticOS behält ihn, wie macOS,
  weil die Menüs der App neben ihm sitzen werden.
- **Die Uhr** rechts, `Sun 13 Dec 14:32` in der Zeitzone des Systems, in den tabellarischen Ziffern von
  Inter, sodass sie nie springt. Ein `timerfd` auf der Echtzeituhr, auf die nächste volle Minute
  gestellt, weckt den Compositor, sobald die Minute umschlägt und wenn die Uhr gestellt wird, wie es die
  Wall Clock von GNOME tut.

Die Leiste reserviert ihre Höhe: Neue Fenster werden im Arbeitsbereich darunter zentriert, Maximieren
füllt diesen Bereich, und die eigene Leiste eines Fensters lässt sich nicht unter sie ziehen. Die
Leiste ist Regular-Glas (siehe [Das Glas](#das-glas)). Ein Klick auf die Leiste lässt die Tastatur,
wo sie ist.

## Das Dock

Der Compositor zeichnet das Dock des Design-Canvas (Board 07) entlang des unteren Bildschirmrands, über
jedem Fenster, aus demselben Grund, aus dem er die obere Leiste zeichnet: Kein Upstream-Protokoll lässt
einen Client Fenster zugleich auflisten und auf sie einwirken, und das Glas braucht, was nur der
Compositor sieht.

- **Die Leiste**: 72 px hoch mit Ecken von 24, 14 px über dem unteren Rand zentriert, Thin-Glas
  innerhalb eines 1 px breiten Rands in Weiß mit 18 %, wie ihr Label. Ist keine App geöffnet, wird
  sie nicht gezeichnet.
- **Die Kacheln**: eine pro geöffneter App, die Fenster nach app_id gruppiert, in der Reihenfolge, in
  der die Apps geöffnet wurden, sodass sich eine Kachel nie unter einer Hand bewegt, die nach ihr
  greift. Eine Kachel ist 52 px groß mit Ecken von 14, 10 px von den Enden des Docks und von der
  nächsten entfernt. Noch liefert keine App ein Symbol mit, daher zeigt eine Kachel den ersten
  Buchstaben des App-Namens (den `Name` ihres Desktop-Eintrags oder den Titel ihres Fensters, so wie
  die obere Leiste sie nennt) auf einer der Kachelfarben des Boards, nach der app_id gewählt. Ein
  Fenster, das keine App nennt, bekommt eine eigene Kachel, und eine App verschwindet, wenn ihr letztes
  Fenster schließt.
- **Der Punkt für laufende Apps**: 4 px, 8 px unter der Kachel, einer pro App, wie viele Fenster sie
  auch hat.
- **Der Zeiger**: Die Kachel unter ihm hebt sich um 6 px, und ihr Name erscheint darüber in einem
  Label. Ein Druck staucht die Kachel; ein Loslassen über ihr holt das vorderste Fenster der App nach
  vorn und gibt ihm die Tastatur: ihr oberstes Fenster im Stapel oder, wenn alle minimiert sind, das
  zuletzt minimierte, zuerst zurückgeholt. Ein Klick minimiert nie, so wie es das Dash von GNOME auch
  nicht tut: Minimieren hat seine eigene Schaltfläche.

Ein minimiertes Fenster verlässt den Bildschirm und behält seinen Platz. Die Tastatur geht an das
Fenster, das dann oben liegt, und das minimierte Fenster erhält keine Frame-Callbacks, bis es zurück
ist, und an ihnen soll ein Client laut xdg-shell sein Tempo drosseln. Ein Client kann sein eigenes
Fenster minimieren (`xdg_toplevel.set_minimized`), und der Compositor bietet jetzt in
`wm_capabilities` an, was er tut: Maximieren und Minimieren.

Das Dock reserviert seinen Platz: 14 px darunter, seine 72 px und 14 px darüber, wo ein maximiertes
Fenster endet (Board 09). Der Arbeitsbereich ist der Bildschirm abzüglich der oberen Leiste und dieser
Reserve, und er gilt, ob das Dock Kacheln hat oder nicht, sodass sich kein Fenster bewegt, wenn die
erste App geöffnet wird. Fenster lassen sich weiterhin über das Band des Docks ziehen, und das Dock
bleibt über ihnen.

## Das Glas

Die Bedienelemente der Shell stehen auf Glas, so wie Apple Liquid Glass auf Bedienelemente und
Navigation legt und nie auf Inhalte: die obere Leiste, das Dock und sein Label und die Karte des
Einrast-Assistenten. Was hinter jedem von ihnen liegt, wird weichgezeichnet und gesättigt, und
darüber kommt die Zeichnung der Surface mit ihrer Füllung, ihrem 1 px breiten Rand, wo sie einen
hat, und ihrem Saum, einem 1 px breiten Glanzlicht oben innerhalb des Rands und einer Schattierung
unten. Apple nennt keine Zahlen für seine Materialien, daher werden die des Designsystems übernommen
(Foundations, "Glass materials"):

| Material | Wo | Unschärfe | Sättigung | Füllung | Saum |
|---|---|---|---|---|---|
| Thin | das Dock und sein Label | 20 | 160 % | Weiß mit 8 % | Weiß mit 28 % oben |
| Regular | die obere Leiste | 28 | 180 % | Weiß mit 12 % | Weiß mit 32 % oben, ink mit 18 % unten |

Die Karte des Einrast-Assistenten behält die eigene Zeichnung von Board 10: Unschärfe, Sättigung und
Saum von Regular unter der Farbe der Karte mit 85 %.

So wird es gezeichnet:

- **Der Hintergrund, offscreen neu gezeichnet.** Smithay 0.7 gibt einem Element keine Möglichkeit zu
  lesen, was hinter ihm gezeichnet wurde, und eine Kopie des Bildes würde Pixel lesen, die der
  Damage-Tracker nicht neu gezeichnet hat, darunter die des Glases selbst. Deshalb zeichnet vor jedem
  Bild ein eigener Damage-Tracker die Elemente hinter einer Surface in eine Textur ihrer Region (die
  Surface und drei Standardabweichungen ihrer Unschärfe rundherum).
- **Nur weichgezeichnet, wenn sich etwas geändert hat.** Dieser Tracker meldet, wann sich irgendetwas
  hinter der Surface geändert hat; nur dann wird der Hintergrund erneut weichgezeichnet und das Glas
  der Surface neu gezeichnet.
- **Ein Gauß, wie `blur()` in CSS.** Der Hintergrund wird dreimal halbiert, jede Halbierung ein
  Mittelwert über 2x2, bei einem Achtel seiner Größe von einem Gauß in zwei Durchgängen
  weichgezeichnet und in voller Größe zurückgezeichnet. Der Gauß fügt nur die Varianz hinzu, die die
  Halbierungen und das Zurückzeichnen nicht beitragen, so wie `ClutterBlur` von GNOME verkleinert,
  bevor es weichzeichnet. KWin, Hyprland und COSMIC verwenden stattdessen dual Kawase.
- **Gesättigt, dann zugeschnitten.** Das Zurückzeichnen sättigt, wie es `saturate()` in CSS tut, und
  schneidet auf die abgerundete Form der Surface zu; Füllung und Saum stecken in der Zeichnung der
  Surface, die `eqos-chrome` anfertigt.

Wo die Shader des Glases nicht kompilieren, sind die Surfaces die deckende Ausweichfarbe des Designs,
`#232838`, mit demselben Rand und Saum, und `EQUANTICOS_COMPOSITOR_READY` endet mit `glass=solid`
statt `glass=blur`.

### Adaptive Tönung

Die Tönung der Leisten folgt dem, was hinter ihnen liegt, so wie Apple das Glas kleiner Elemente wie
Symbolleisten anpasst: Ihr Text und ihre Symbole werden über hellen Inhalten dunkler und über dunklen
Inhalten heller. Für die obere Leiste, das Dock und sein Label:

- **Die Messung.** Sobald sich der Hintergrund einer Leiste geändert hat, und höchstens viermal pro
  Sekunde (die 4 Hz von Board 07), liest der Compositor den weichgezeichneten Hintergrund unter ihr
  von der GPU zurück, bei einem Achtel seiner Größe, und misst ihn so, wie das Glas ihn zeigt,
  gesättigt: seine mittlere relative Leuchtdichte und sein dunkelstes und sein hellstes Pixel.
- **Die Tinte.** Hell (`#EEF1F8`) oder dunkel (`#0E1324`): dunkel, wo die mittlere Leuchtdichte über
  0,178 liegt, wo beide Tinten gleich stark mit dem kontrastieren, was dahinter liegt, mit einer
  Hysterese von 0,1 um diesen Wert, damit die Tinte nie flackert.
- **Gerade genug Tönung.** Die Füllung ist die geringste, die die Tinte auf dem ungünstigsten Pixel
  bei 4,5 : 1 hält: unter dunkler Tinte Weiß, mindestens so viel wie bei den hellen Leisten von
  Board 07 (45 % auf der oberen Leiste, 40 % auf dem Dock); unter heller Tinte das eigene Weiß des
  Materials oder ink-950, wo das, was dahinter liegt, für Weiß zu hell ist.
- **Was der Tinte folgt.** Der Text der oberen Leiste und ihr eQuantic-Symbol, unter dunkler Tinte
  in Farbe (die Fassung der Bildmarke aus dem Canvas für helle Hintergründe), die Punkte für laufende
  Apps im Dock, der Text des Labels und, unter dunkler Tinte, der Rand (Weiß mit 70 %) und die
  Schattierung (ink mit 6 %) der hellen Leiste von Board 07.

Die Karte des Einrast-Assistenten behält die helle Tinte: Ihre eigene Farbe mit 85 % hält sie selbst
über Weiß bei 8,7 : 1. Das Licht, das dem Zeiger folgt, die Lichtbrechung an den Kanten und die
Einstellung Reduce transparency kommen später.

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
   dem vorherigen liegt, und jeder bittet um den Rahmen des Compositors:
   - `probe-client`, in Rust, ein 640x400-Fenster in eQuantic-Grün (`#80b85c`) in einem wl_shm-Puffer;
   - `probe-dmabuf`, in C, ein 480x300-Fenster in eQuantic-Limette (`#acf27f`) in einem Dumb-Buffer, den
     er auf dem Display-Gerät allokiert und über linux-dmabuf übergibt, sodass der dma-buf-Weg auch in
     QEMU bewiesen wird. Er zeichnet bei jeder Größe, um die der Compositor bittet, einen neuen Puffer
     (`EQUANTICOS_DMABUF_RESIZED size=<w>x<h>`);
   - `probe-gl`, in C, ein 320x200-Fenster, mit OpenGL ES über EGL in eQuantic-Blau (`#1f6fd1`)
     geleert, das auf einen Klick wartet.
3. Der Compositor meldet jedes Fenster mit der Art Puffer, die er erhalten hat, und `decoration=server`,
   und der Test verlangt `buffer=shm` für das erste und `buffer=dmabuf` für das zweite. Der GL-Client
   meldet den Renderer, mit dem er gezeichnet hat, seine EGL-Konfiguration (`alpha`, und `visual`, das
   Format der Puffer, die der Compositor erhält) und den Pixel, den er von dem Gezeichneten
   zurückgelesen hat (`drawn`): Widerspricht der Bildschirm, sagt diese Zeile, welche Seite falsch liegt.
4. Sobald das GL-Fenster auf dem Bildschirm ist, macht forge einen Screenshot und prüft den Desktop
   (`#0f2540`), das Glas der oberen Leiste darüber (`#1f416c`: das Blau des Desktops, auf 180 %
   gesättigt, unter Weiß mit 12 %) und die drei Fenster, ineinander gestapelt, und hält drei
   Leisten gegen Referenzbilder: die des Software-Fensters, inaktiv (`bar-inactive.ppm`), die des
   GL-Fensters, aktiv (`bar-active.ppm`), und den linken Teil der oberen Leiste, der den GL-Client
   `GL Probe` nennt, nach dem Desktop-Eintrag, den `probe-gl` mitliefert (`top-bar.ppm`). Neben dem
   Software-Fenster, das nicht aktiv ist, liest es den vom Schatten e1 abgedunkelten Desktop, mit dem
   Wert, den das Modell des Schattens in `eqos-chrome` ergibt.
5. Das Dock enthält die drei Apps, `Software Probe, DMA-BUF Probe, GL Probe`, benannt nach den
   Desktop-Einträgen, die die Probes mitliefern. Der Test hält das Dock gegen ein Referenzbild
   (`dock.ppm`), liest sein Glas über dem Desktop (`#183860`) und den Punkt für laufende Apps unter
   jeder Kachel. Dann lässt er den Zeiger auf der mittleren Kachel ruhen, die sich mit ihrem Label
   hebt (`dock-hover.ppm`), und klickt: Das dma-buf-Fenster kommt vor das GL-Fenster, und die obere
   Leiste nennt es. Ein Klick auf die Kachel der GL-App holt das GL-Fenster zurück nach vorn.
6. Es zieht das GL-Fenster an seiner Leiste über das virtio-Tablet von QEMU, und sobald der Compositor
   die Verschiebung meldet, findet es das GL-Fenster an seinem neuen Platz und das Fenster darunter
   dort, wo es war.
7. Es bewegt den Zeiger auf das GL-Fenster, prüft dort den weißen Pfeil und klickt. Der Klick muss den
   GL-Client erreichen, der ausgibt, wo er in seinem Fenster gelandet ist, und sich beendet.
8. Es zieht das dma-buf-Fenster an den linken Rand, liest die Vorschau und lässt los: Das Fenster
   füllt die linke Hälfte, die rechte Hälfte wird abgedunkelt, und die Karte des Einrast-Assistenten
   bietet `Software Probe` an, gegen ein Referenzbild gehalten (`snap-assist.ppm`). Esc schließt die
   Karte. Erneut eingerastet, öffnet das Fenster sie erneut, und ein Klick auf die Pille füllt die
   rechte Hälfte mit dem Software-Fenster. Herausgezogen und zurück an den rechten Rand gezogen,
   rastet das Software-Fenster dort erneut ein, ohne Karte, da die linke Hälfte belegt ist. Der Test
   zieht die linke Seite des Software-Fensters, auf die die rechte Seite des dma-buf-Fensters bei
   x=640 trifft, 100 px nach rechts: Das dma-buf-Fenster wächst mit ihr auf eine Breite von 740,
   gelesen jenseits von x=640 unter dem Schatten des Software-Fensters. Dann geht die Seite zurück.
9. Es klickt auf die Schließen-Schaltfläche des dma-buf-Fensters. Der Client erhält das Schließen und
   beendet sich. Das Software-Fenster wird an seiner unteren Seite und seiner Leiste auf 640x400 bei
   `320,180` zurückgebracht.
10. Es lässt den Zeiger knapp außerhalb der rechten Seite des Software-Fensters ruhen: Die Seite
    leuchtet in accent-300 auf, und der Zeiger ist ↔. Es zieht die Seite 100 px hinaus, und das
    Fenster ist 740x400, seine linke Seite dort, wo sie war, dann zurück; dann die obere linke Ecke
    um (-50, -30), und das Fenster ist 690x430 bei 270,150, seine rechte und seine untere Seite dort,
    wo sie waren, dann zurück.
11. Es zieht das Software-Fenster an seiner Leiste an den linken Rand und hält die Taste dort
    gedrückt: Nach 150 ms erscheint die Vorschau der linken Hälfte, und der Test liest ihren Rand,
    ihre Füllung und die andere Hälfte einfarbig. Losgelassen füllt das Fenster die linke Hälfte bei
    `0,60,640x640`. Zieht es das Fenster aus der Hälfte an den rechten Rand nahe dem oberen Ende und
    hält es dort, erscheint die Vorschau des oberen rechten Viertels; losgelassen füllt das Fenster
    das Viertel bei `640,60,640x304`. Von der Mitte seiner Leiste aus nach (640, 164) herausgezogen,
    kommt es in seiner eigenen Größe zurück, die Mitte seiner Leiste unter dem Zeiger, bei `320,180`,
    wo es war.
12. Es zieht das Fenster bis auf 5 px an die linke Seite des Arbeitsbereichs heran und hält es dort:
    Seine Seite wird an die des Arbeitsbereichs angezogen, und die Hilfslinie erscheint entlang der
    Seite, wo der Test sie unterhalb des Fensters und unterhalb der oberen Leiste liest. Losgelassen
    liegt das Fenster bei `1,180`, an der Seite. Alt wird gedrückt, und sobald der Compositor es
    meldet (`EQUANTICOS_MODIFIERS alt=down`), wird das Fenster 4 px zurück nach rechts gezogen: Es
    bleibt bei `5,180`, wo der Zeiger es gelassen hat. Alt wird losgelassen, und das Fenster wird
    zurück nach `320,180` gezogen. Dann wird es 500 px nach unten gezogen, sein Grün unter dem Dock:
    Das Dock liest es und wechselt zu dunkler Tinte auf Weiß mit 40 %
    (`EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40`), gegen ein Referenzbild gehalten
    (`dock-tint.ppm`), und das Fenster geht wieder nach oben.
13. Es lässt den Zeiger auf der Maximieren-Schaltfläche des Software-Fensters ruhen: Das Fenstermenü
    öffnet sich darunter, gegen ein Referenzbild gehalten (`window-menu.ppm`). Über der Kachel der
    linken Hälfte wird die linke Hälfte des Arbeitsbereichs in accent umrandet, an ihren beiden
    Seiten gelesen, und ein Klick lässt das Fenster dort einrasten. Ruht der Zeiger auf der
    Schaltfläche des eingerasteten Fensters, öffnet sich das Menü mit "Return to previous size" als
    Erstem, und ein Klick darauf holt das Fenster zurück nach `320,180`. Dann wird Super gedrückt,
    und sobald der Compositor es meldet (`logo=down`), lässt ← das Fenster links einrasten, und ↓
    holt es zurück.
14. Es klickt auf die Minimieren-Schaltfläche des Software-Fensters: Der Desktop ist dort, wo das
    Fenster war, einfarbig, und das Dock behält die Kachel seiner App, die einzige
    (`dock-minimised.ppm`). Ein Klick auf die Kachel holt das Fenster an seinen Platz zurück.
15. Es klickt auf die Maximieren-Schaltfläche des Fensters: Der Client zeichnet sich in 1280x640 neu,
    und der Bildschirm ist von unterhalb der oberen Leiste und der eigenen Leiste des Fensters bis 14 px
    über dem Dock grün, bis in seine ungerundeten Ecken, mit seinem Rand darunter. Das Glas des Docks
    zeigt in seinem oberen Teil das Grün des Fensters weichgezeichnet, gegen ein Referenzbild gehalten
    (`dock-glass.ppm`). An seinem rechten Rand bleibt der Zeiger der Pfeil: Ein maximiertes Fenster
    hat keine Griffe. Ein Doppelklick auf die Leiste des Fensters stellt es in 640x400 an seinem
    Platz wieder her.
16. Wiederhergestellt und allein ist das Fenster aktiv: Der Test findet seine Ecken oben und unten
    zugeschnitten, den Inhalt innerhalb der Kurve, den Schatten e2 neben und unter ihm und keinen unter
    der Leiste, alles bei den Werten des Modells, und hält seine untere linke Ecke, Rand und Schatten
    eingeschlossen, gegen ein Referenzbild (`corner.ppm`).
17. `boot-check` liest die Sitzung des Compositors von logind zurück
    (`seat=seat0 vt=1 type=wayland session-state=active`), prüft, dass der Benutzerbus der Sitzung
    antwortet und dass die Uhr der oberen Leiste die Zeit des Systems zeigt (`clock=system`), und
    meldet, was die Clients erhalten haben, `close=received` und `maximise=restored`
    (sobald auch der Compositor das Fenster wiederhergestellt gezeigt hat), und den Boot als sauber.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1 glass=blur
  screen 1/58  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/58  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps=""
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,180,640x400 buffer=shm decoration=server
  screen 3/58  pointer to 0.05,0.5
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,230,480x300 buffer=dmabuf decoration=server
  screen 4/58  seen
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,280,320x200 buffer=shm decoration=server
  screen 5/58  1280x800, 9 pixels as expected (...), 642x32 at 319,148 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 6/58  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe, GL Probe"
  screen 7/58  1280x800, 4 pixels as expected (...), 196x72 at 542,714 as images/desktop/golden/dock.ppm, pointer to 0.5,0.98
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
  screen 8/58  196x110 at 542,672 as images/desktop/golden/dock-hover.ppm, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
  screen 9/58  1280x800, 1 pixels as expected (...), pointer to 0.5484375,0.9375, left click
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 10/58  1280x800, 1 pixels as expected (...), pointer to 0.05,0.5
  screen 11/58  322x32 at 479,248 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.33, drag to 0.75,0.455
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,380,320x200
  screen 12/58  1280x800, 3 pixels as expected (...), pointer to 0.65,0.5875
  screen 13/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 14/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.2675, drag to 0,0.4, held
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 15/58  1280x800, 1 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
  screen 16/58  1280x800, 2 pixels as expected (...)
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 17/58  1280x800, 1 pixels as expected (...), 200x150 at 860,290 as images/desktop/golden/snap-assist.ppm, esc down
          | EQUANTICOS_SNAP_ASSIST closed
  screen 18/58  1280x800, 1 pixels as expected (...), pointer to 0.25,0.055, esc up, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 19/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 20/58  pointer to 0.7265625,0.44625, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_SNAP_ASSIST closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 21/58  1280x800, 3 pixels as expected (...), pointer to 0.75,0.055, drag to 0.9999,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=right geometry=640,28,640x672
  screen 22/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 23/58  1280x800, 2 pixels as expected (...), pointer to 0.49921875,0.5, drag to 0.57734375,0.5
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=640,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,740x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=740,60,540x640
  screen 24/58  1280x800, 3 pixels as expected (...), pointer to 0.57734375,0.5, drag to 0.49921875,0.5
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x640
  screen 25/58  1280x800, 2 pixels as expected (...), pointer to 0.01484375,0.055, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 26/58  pointer to 0.78125,0.8775, drag to 0.78125,0.5775
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x400
  screen 27/58  pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 28/58  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.475
  screen 29/58  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.475, drag to 0.83125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,740x400
  screen 30/58  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.475, drag to 0.753125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 31/58  pointer to 0.246875,0.18125, drag to 0.2078125,0.14375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,150,690x430
  screen 32/58  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.14375, drag to 0.246875,0.18125
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 33/58  pointer to 0.5,0.205, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 34/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=-320,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 35/58  1280x800, 3 pixels as expected (...), pointer to 0.25,0.055, drag to 0.9999,0.075, held
          | EQUANTICOS_SNAP_PREVIEW target=top-right geometry=640,28,640x336
  screen 36/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,76,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=top-right geometry=640,60,640x304
  screen 37/58  1280x800, 2 pixels as expected (...), pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 38/58  1280x800, 2 pixels as expected (...), pointer to 0.5,0.205, drag to 0.25390625,0.205, held
          | EQUANTICOS_GUIDES x=0 y=none
  screen 39/58  1280x800, 2 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=1,180,640x400
  screen 40/58  1280x800, 1 pixels as expected (...), alt down
          | EQUANTICOS_MODIFIERS alt=down ctrl=up shift=up logo=up
  screen 41/58  pointer to 0.25078125,0.205, drag to 0.25390625,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=5,180,640x400
  screen 42/58  pointer to 0.25390625,0.205, alt up, drag to 0.5,0.205
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 43/58  pointer to 0.5,0.205, drag to 0.5,0.83
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,680,640x400
          | EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40
  screen 44/58  72x72 at 604,714 as images/desktop/golden/dock-tint.ppm, pointer to 0.5,0.83, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 45/58  pointer to 0.3023,0.205
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 46/58  308x260 at 354,177 as images/desktop/golden/window-menu.ppm, pointer to 0.3109375,0.28875
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=left
  screen 47/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 48/58  pointer to 0.05234375,0.055
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 49/58  pointer to 0.146875,0.1, left click
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=restore
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 50/58  meta_l down
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=down
  screen 51/58  left down
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 52/58  left up, down down
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 53/58  pointer to 0.28359375,0.205, down up, meta_l up, left click
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 54/58  1280x800, 2 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-minimised.ppm, pointer to 0.5,0.9375, left click
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_UNMINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 55/58  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.205, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x640
  screen 56/58  1280x800, 6 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-glass.ppm, pointer to 0.9999,0.5
  screen 57/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,180,640x400
  screen 58/58  1280x800, 14 pixels as expected (...), 64x64 at 289,550 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_SHOWN size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=740x640
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_SHOWN size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=540x640
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=690x430
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x304
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=1280x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | ...
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers clock=system desktop=click-received close=received maximise=restored gl=llvmpipe
  PASS
```

Die Prüfung scheitert laut: Wird sie gebeten, unter dem Pfeil Schwarz zu finden, bricht derselbe Test
beim Schritt des Zeigers ab, mit `(642,406) is #ffffff, expected #000000`; wird das Label Bold statt
SemiBold gezeichnet, bricht er beim Schritt des Labels ab, mit `748 of 8448 pixels differ`; und ohne Inter
im Image nennt er den Screen-Schritt, der nie kam, während der Compositor `font=none` meldet. Ohne das Warten des Compositors auf ein gezeichnetes Bild
bricht der Schritt des GL-Fensters ab, mit `(512,320) is #acf27f, expected #1f6fd1`: Der Client zeichnete
sein Blau (`drawn=#1f6fd1ff`), und der Bildschirm behielt das Fenster darunter. Mit dem Titel der
Leisten in Inter Medium statt SemiBold bricht der Schritt des GL-Fensters ab, mit `636 of 20544 pixels
differ from images/desktop/golden/bar-inactive.ppm`; tut die Maximieren-Schaltfläche nichts, scheitert
der Boot mit `problems: maximise` und `maximise=none`. Der erste Doppelklick scheiterte genauso:
libinput entprellte die Tasten des virtio-Tablets und verwarf den zweiten Klick, sobald der Compositor
die Eingaben verspätet las, bis das Tablet als virtuell markiert wurde. Ihre erste Version, in
Meilenstein 5a, fing auf, dass der Screenshot das Standard-VGA von q35 statt virtio-gpu las; Test-Boots
mit Display haben seitdem kein Standard-VGA mehr.

Die Ecken und die Schatten scheitern ebenso laut. Ist der Inhalt nicht zugeschnitten und jeder
Schatten der von e1, nennt der letzte Schritt die Pixel:
`(309,380) is #0d2139, expected #0c1d31` neben dem Fenster und `(320,579) is #80b85c, expected #0c1c31`
in der Ecke des Inhalts. Dieser Schritt liest den Bildschirm, während `boot-check` den Boot beendet,
und forge meldete zuerst nur, dass der Socket von QEMU weg war: Eine Bildschirmprüfung nennt jetzt die
Abweichung des ersten Screenshots ebenso wie die des letzten, der bis dahin ein schwarzer Bildschirm
ist. Ein Shader, der nicht kompiliert, stoppt den Compositor sofort
(`shaders: Failed to compile Shader`), wie es der erste Schatten tat, an einem Wort, das GLSL
reserviert: `cast`.

Ebenso die Größenänderung. Ohne den Anker beim Commit lässt das Ziehen an der Ecke das Fenster bei
`320,180`, und der Schritt, der auf `geometry=270,150,690x430` wartet, läuft nie; mit Griffen an einem
maximierten Fenster bricht der Schritt an seinem Rand ab, mit `(1273,400) is #ffffff, expected #80b85c`,
der ↔-Zeiger dort, wo der Pfeil sein sollte. Diese Prüfung bestand zuerst in beiden Fällen: Ihr Zeiger
hielt 0,02 px vor der Stelle an, an der das Band wäre. Das erste Ziehen ließ den Compositor schlicht
hängen: Das Ende des Grabs fragte den Zeiger, wo er war, aus dem eigenen Grab des Zeigers heraus, und
wartete auf sich selbst.

Ebenso das Einrasten. Ist die Vorschau um 8 px statt 6 nach innen versetzt, bricht der Schritt, der
das Ziehen am linken Rand hält, ab, mit `(320,34) is #0f2540, expected #558fc8`, wo der Rand der
Vorschau sein sollte. Sein erster Lauf blieb nach dem Viertel hängen: Das Fenster wurde als nicht
mehr eingerastet gemeldet, während es noch in der Größe des Viertels zu sehen war, sodass der
Schritt, der es zurück bei `320,180,640x400` erwartete, nie lief.

Ebenso die magnetischen Ränder. Mit der Anziehung bei 3 px statt 8 erscheint keine Hilfslinie, und
der Test bricht nach dem Ziehen bis auf 5 px an die Seite ab. Die ersten Läufe des Alt-Schritts
brachen ebenfalls ab: Der Compositor sah Alt erst nach dem ganzen Ziehen gedrückt und losgelassen,
obwohl forge es zuerst schickte. Tastatur und Tablet sind zwei Geräte, und ein Compositor, der
Eingaben verspätet liest, nimmt die wartenden Ereignisse des einen und dann die des anderen. Ein
Vorlauf von 600 ms hielt eine Weile und verlor das Rennen wieder, als der Test wuchs, deshalb wartet
der Test jetzt auf die eigene Meldung des Compositors, dass Alt gedrückt ist, bevor er zieht.

Ebenso der Einrast-Assistent und der gemeinsame Rand. Mit abgeschalteter Paarbildung bricht der
Schritt nach dem Ziehen des gemeinsamen Rands ab, mit `(700,400) is #0d2139, expected #99d771`: der
Desktop, wo das dma-buf-Fenster hätte wachsen sollen. Öffnet sich die Karte über einer belegten
Hälfte, bricht der Schritt, der das Software-Fenster erneut einrasten lässt, ab, mit
`(320,400) is #29353c, expected #acf27f`: die Karte, über dem dma-buf-Fenster. Der erste Lauf blieb
nach dem Ziehen hängen: Jedes Fenster wird an seiner Hälfte als nicht mehr eingerastet gemeldet,
bevor es als in der Größe geändert gemeldet wird, und der Schritt wartete auf die falsche Zeile. Ein
späterer brach mit dem dma-buf-Fenster bei einer Breite von 650 ab: Eine Größe, um die gebeten
wurde, während der Probe-Client die vorige zeichnete, wartete mit dem Zeichnen auf das nächste
Ereignis.

Ebenso das Glas. Mit seiner Unschärfe auf eine Standardabweichung von 0,3 heruntergesetzt, bricht
der Schritt, der das Dock und sein Label gegen das Referenzbild hält, ab, mit
`711 of 21560 pixels differ from images/desktop/golden/dock-hover.ppm`: Das Label zeigt die Kacheln
unter ihm scharf.

Ebenso seine Tönung. Wird die Tinte auf hell festgehalten, wechselt das Dock über dem Fenster nie zu
dunkler Tinte: Es behält die helle Tinte und dunkelt sein Glas stattdessen mit ink-950 ab
(`fill=#0b1020@0.40`), und der Test bricht dort ab. Ihre ersten Läufe fanden zwei Fehler. Der
abgerundete Zuschnitt eines gerahmten Fensters wurde danach gelesen, wo ein Pixel im Bild liegt,
sodass im Hintergrund des Glases, offscreen am Ursprung seiner Region gezeichnet, das Fenster unter
dem Dock weggeschnitten wurde: Der Zuschnitt wandert jetzt mit der Stelle, an der das Fenster
gezeichnet wird. Und der Schritt des gemeinsamen Rands blieb mit dem Fenster an seiner alten Seite
hängen: Das Configure beim Drücken, das einem eingerasteten Fenster seine tiled-Zustände nimmt, wurde
erst nach dem Loslassen bestätigt (ack), und der Compositor ließ dann den Anker der Größenänderung
los; jetzt hält er ihn, bis der Client jedes Configure bestätigt hat.

Ebenso das Dock. Wird der Punkt für laufende Apps 1 px höher gezeichnet, bricht der Schritt des Docks
ab, mit
`48 of 14112 pixels differ from images/desktop/golden/dock.ppm (the first at 576,779: #606572 where the reference has #232838)`.
Sein erster Lauf brach beim maximierten Fenster ab, mit `(0,700) is #36485f, expected #0f2540`: Der
1 px breite Rand des Fensters, den der untere Rand des Bildschirms bisher verbarg, zeigt sich jetzt
über der Reserve des Docks, und der Schritt liest ihn dort.

Ebenso das Fenstermenü. Werden die Umrisse 8 px statt 4 nach innen versetzt gezeichnet, bricht der
Schritt über der Kachel der linken Hälfte ab, mit
`(5,500) is #0f2540, expected #66a9ea; (634,650) is #0d2037, expected #66a9ea`: der Desktop und das
Fenster, wo die Seiten des Umrisses sein sollten. Seine ersten Läufe lasen die rechte Seite des
Umrisses unter dem Menü selbst, dann unter dem Schatten des Menüs, eine Spur dunkler: Die Prüfung
liest sie 150 px weiter unten.

## Die Marker des Compositors

In einem Test-Boot (`equanticos.test=1`) gibt der Compositor eine Zeile pro Fakt aus, den der Test
prüft; außerhalb von Tests gibt er nichts aus:

| Zeile | Wann |
|---|---|
| `EQUANTICOS_GLASS surface=<top-bar\|dock\|dock-label> ink=<light\|dark> fill=<#rrggbb>@<alpha>` | ein Bild mit der Leiste in einer anderen Tönung ist auf dem Bildschirm |
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id> glass=<blur\|solid>` | sein erstes Bild ist auf dem Bildschirm; die Sitzung ist die logind-Sitzung, in der er läuft, und `glass` sagt, ob die Surfaces der Shell auf Glas stehen oder auf der deckenden Ausweichfarbe |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | mit seinem ersten Bild: das Label, die Familie, die das Schriftsystem gewählt hat (`none` ohne Schriften), und wo es liegt |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | ein Bild mit einem neuen Fenster ist auf dem Bildschirm; die Geometrie ist die des Inhalts, die Leiste liegt darüber |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | ein Bild mit dem Fenster an einem neuen Platz ist auf dem Bildschirm, sobald ein Ziehen geendet hat |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | ein Bild mit dem maximierten Fenster, in der Größe, die sein Client gezeichnet hat, ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | dasselbe, aus dem maximierten Zustand zurück |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | ein Bild mit dem Fenster in einer anderen Größe, im selben Zustand, ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_SNAPPED app_id=<id> target=<target> geometry=...` | ein Bild mit dem Fenster, eingerastet an einer Hälfte oder einem Viertel (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`) oder an einem anderen, ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_UNSNAPPED app_id=<id> geometry=...` | ein Bild mit dem Fenster, wieder frei schwebend, ist auf dem Bildschirm |
| `EQUANTICOS_GUIDES x=<x\|none> y=<y\|none>` | ein Bild mit den Hilfslinien der angezogenen Seiten eines gezogenen Fensters ist auf dem Bildschirm; jeder Wert ist die Spalte oder Zeile, auf der die Hilfslinie gezeichnet wird |
| `EQUANTICOS_SNAP_PREVIEW target=<target> geometry=<x>,<y>,<w>x<h>` | ein Bild mit der Vorschau eines Einrastziels ist auf dem Bildschirm; die Geometrie ist die des Ziels, die des gerahmten Fensters mit seiner Leiste |
| `EQUANTICOS_SNAP_ASSIST side=<left\|right> apps="<name>, <name>, ..."` | ein Bild mit der Karte des Einrast-Assistenten für diese Hälfte, die diese Fenster anbietet, ist auf dem Bildschirm |
| `EQUANTICOS_SNAP_ASSIST closed` | ein Bild ohne die Karte ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_MENU app_id=<id> shown` | ein Bild mit dem Fenstermenü an diesem Fenster ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_MENU app_id=<id> hover=<choice>` | ein Bild, in dem diese Auswahl hervorgehoben ist, ist auf dem Bildschirm: `restore`, `left`, `right`, `top`, `bottom`, `fill`, `two`, `three`, `four`, `display` oder `centre` |
| `EQUANTICOS_WINDOW_MENU closed` | ein Bild ohne das Menü ist auf dem Bildschirm |
| `EQUANTICOS_MODIFIERS alt=<down\|up> ctrl=<down\|up> shift=<down\|up> logo=<down\|up>` | die Modifikatortasten der Tastatur haben sich geändert; die Zeile wird ausgegeben, wenn der Compositor die Taste liest, nicht bei einem Vblank |
| `EQUANTICOS_WINDOW_MINIMISED app_id=<id> geometry=...` | ein Bild ohne das minimierte Fenster ist auf dem Bildschirm; die Geometrie ist, wo es war und wohin es zurückkehrt |
| `EQUANTICOS_WINDOW_UNMINIMISED app_id=<id> geometry=...` | ein Bild mit dem Fenster, aus dem Dock zurück, ist auf dem Bildschirm |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | ein Bild ohne das Fenster ist auf dem Bildschirm |
| `EQUANTICOS_POINTER x=<x> y=<y>` | ein Bild mit dem Zeiger dort, wohin die Eingabe ihn bewegt hat, ist auf dem Bildschirm |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | ein Bild mit der oberen Leiste, die den Namen einer anderen App oder eine andere Minute zeigt, ist auf dem Bildschirm; `app=""`, wenn kein Fenster aktiv ist |
| `EQUANTICOS_DOCK apps="<name>, <name>, ..."` | ein Bild mit dem Dock und anderen Apps darin ist auf dem Bildschirm; `apps=""`, wenn keine App geöffnet ist |

Jede wird beim Vblank des Bildes ausgegeben, das sie zeigt, nicht wenn das Bild gezeichnet wird, sodass
ein Screenshot auf der Zeile zeigt, was sie sagt. Ein Fenster wird mit dem verglichen, was zuletzt über
es ausgegeben wurde, sodass eine Zeile immer bedeutet, dass sich der Bildschirm geändert hat. Dieselben
Zeilen gehen nach `/run/user/0/marks`, wo `boot-check`, das die Konsole nicht lesen kann,
findet, was der Bildschirm schon gezeigt hat.
