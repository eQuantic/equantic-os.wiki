# Changelog

> 🌐 Diese Seite auf: [English](Changelog) · [Português](Changelog-pt-BR) · [Español](Changelog-es) · [Français](Changelog-fr) · **Deutsch**

Jeder Meilenstein von eQuanticOS, der neueste zuerst: was er gebracht hat und wo man den Rest liest. Es
gibt noch keine nummerierten Releases; jeder Meilenstein ist ein Commit auf `main`, und sein Test
beweist ihn. Was als Nächstes kommt, steht in der [Roadmap](Roadmap-de).

## Meilenstein 8l: das Fenstermenü

*20. Dezember 2026* · [`f177ae4`](https://github.com/eQuantic/equantic-os/commit/f177ae4)

Lässt man den Zeiger auf der Maximieren-Schaltfläche eines Fensters ruhen, öffnet sich das
Fenstermenü, so wie macOS es von derselben Schaltfläche aus tut und wie Board 20 es zeichnet: auf
Thick-Glas "Return to previous size", sobald das Fenster platziert ist, die vier Hälften, dann
Füllen, nebeneinander, drei und vier, die die Fenster direkt dahinter in ihrer Stapelreihenfolge
platzieren, dann "Move to display" und "Centre". Über einer Auswahl wird jedes Fenster, das sie
platziert, dort umrandet, wo es landet, und die Fußzeile nennt ihre Tasten, die auch ohne das Menü
funktionieren: Super mit den Pfeiltasten, Alt für die obere und die untere Hälfte, Alt und eine
Ziffer für die Anordnungen, C zum Zentrieren und Z für das Menü. Ein Klick auf die Schaltfläche
maximiert weiterhin. Der Desktop-Test öffnet das Menü, hält es gegen ein Referenzbild, lässt das
Fenster von dort aus links einrasten und holt es zurück und tut dann dasselbe mit Super ← und
Super ↓. Siehe [Grafik](Graphics-de#das-fenstermenü).

## Meilenstein 8k: die adaptive Tönung des Glases

*20. Dezember 2026* · [`6dc5ecc`](https://github.com/eQuantic/equantic-os/commit/6dc5ecc)

Die Tönung der Leisten folgt dem, was hinter ihnen liegt, so wie Apple das Glas von Symbolleisten
anpasst und wie Board 07 es zeichnet: Höchstens viermal pro Sekunde liest der Compositor den
weichgezeichneten Hintergrund unter der oberen Leiste, dem Dock und seinem Label zurück, und ihre
Tinte wird über hellen Inhalten dunkel und über dunklen hell, mit einer Hysterese von 0,1, damit sie
nie flackert. Die Füllung darunter ist die geringste, die die Tinte auf dem ungünstigsten Pixel bei
4,5 : 1 hält, und das Symbol der oberen Leiste wird unter dunkler Tinte farbig. Der Desktop-Test
zieht ein Fenster unter das Dock und liest, wie das Dock zu dunkler Tinte wechselt. Unterwegs wurden
zwei Fehler behoben: Der Hintergrund des Glases schnitt gerahmte Fenster an der falschen Stelle zu,
und eine Größenänderung konnte ihren Anker vergessen, wenn der Client ein Configure verspätet
bestätigte. Siehe [Grafik](Graphics-de#adaptive-tönung).

## Meilenstein 8j: das Glas

*20. Dezember 2026* · [`819dd8f`](https://github.com/eQuantic/equantic-os/commit/819dd8f)

Die Bedienelemente der Shell stehen auf Glas: Die obere Leiste, das Dock und sein Label und die Karte
des Einrast-Assistenten zeichnen das, was hinter ihnen liegt, weich und sättigen es, unter ihrer
Füllung und einem 1 px breiten Saum, in den Materialien des Designsystems, Thin für das Dock und
Regular für die obere Leiste. Smithay 0.7 lässt kein Element lesen, was hinter ihm liegt, daher wird
jeder Hintergrund von einem eigenen Damage-Tracker offscreen neu gezeichnet und nur dann erneut
weichgezeichnet, wenn sich etwas hinter ihm geändert hat: dreimal halbiert und von einem Gauß bei
einem Achtel seiner Größe weichgezeichnet. Wo die Shader der Unschärfe nicht kompilieren, bleiben die
Surfaces bei der deckenden Ausweichfarbe des Designs. Der Desktop-Test liest das Glas der oberen
Leiste über dem Desktop in der Farbe seines Modells und das Dock, das den Rand eines maximierten
Fensters weichzeichnet. Siehe [Grafik](Graphics-de#das-glas).

## Meilenstein 8i: Einrast-Assistent und gemeinsame Ränder

*20. Dezember 2026* · [`c572e26`](https://github.com/eQuantic/equantic-os/commit/c572e26)

Nachdem ein Fenster an einer Hälfte eingerastet ist, dunkelt der Einrast-Assistent die frei
gebliebene Hälfte ab und bietet die anderen Fenster auf einer gläsernen Karte an, so wie Board 10
des Design-Canvas es zeichnet: Ein Klick auf eines füllt diese Hälfte damit, und "Not now", Esc
oder ein Drücken außerhalb schließen die Karte. Eine Seite, die sich zwei Fenster teilen, ändert die
Größe beider, wobei die Linie dort anhält, wo eines von ihnen seine kleinste Größe erreicht. Der
dma-buf-Probe-Client zeichnet bei jeder Größe, um die der Compositor bittet, sodass der Desktop-Test
zwei Fenster über die Karte nebeneinanderlegt und ihren gemeinsamen Rand zieht. Testschritte drücken
Tasten jetzt in einem Schritt und lassen sie in einem anderen los (`keys_down`, `keys_up`), und der
Compositor meldet die Modifikatortasten der Tastatur, sodass der Test wartet, bis Alt gesehen wurde,
bevor er zieht. Siehe [Grafik](Graphics-de#einrast-assistent-und-gemeinsame-ränder).

## Meilenstein 8h: magnetische Ränder und Alt zum freien Ziehen

*19. Dezember 2026* · [`4e09aa3`](https://github.com/eQuantic/equantic-os/commit/4e09aa3)

Solange kein Einrastziel unter dem Zeiger liegt, werden die Seiten eines gezogenen Fensters von den
Linien in ihrer Nähe angezogen, so wie Board 10 des Design-Canvas es zeichnet: bis zu 8 px von den
Seiten des Arbeitsbereichs oder von den Seiten eines Fensters auf gleicher Höhe entfernt, wobei die
nähere Seite gewinnt. Die Linie, die eine Seite genommen hat, erscheint als Hilfslinie, 1 px
accent-300 mit einem Schein, über jedem Fenster. Bei gedrückter Alt-Taste wird das gezogene Fenster
weder angezogen noch eingerastet. Ein Testschritt kann während seines Ziehens Tasten halten
(`keys`), 600 ms davor, damit ein Compositor, der Eingaben verspätet liest, sie trotzdem zuerst
sieht, und der Desktop-Test lässt ein Fenster von der linken Seite anziehen, liest seine Hilfslinie
und zieht es bei gedrückter Alt-Taste wieder weg. Siehe [Grafik](Graphics-de#einrasten).

## Meilenstein 8g: Einrasten an den Rändern des Bildschirms

*19. Dezember 2026* · [`7562d48`](https://github.com/eQuantic/equantic-os/commit/7562d48)

Ein an seiner Leiste gezogenes Fenster rastet an den Rändern des Bildschirms ein, so wie Board 10 des
Design-Canvas es zeichnet: Der obere Rand maximiert es, eine Seite lässt es diese Hälfte des
Arbeitsbereichs füllen, und eine Seite bis zu 72 px vom oberen oder unteren Ende des Arbeitsbereichs
dieses Viertel. Der Zeiger entscheidet, und ein Ziel wird nach 150 ms scharf, wenn ein gläserner
Umriss es unter dem Fenster zeigt. Der Client erhält die Größe des Ziels und die Zustände `tiled` der
Seiten, die es berührt. Um 3 px gezogen, kommt ein eingerastetes oder maximiertes Fenster in seiner
eigenen Größe unter dem Zeiger wieder heraus. Ein Testschritt kann jetzt ein Ziehen halten (`hold`,
`release`), und der Desktop-Test liest beide Vorschauen, lässt das Fenster an der linken Hälfte und am
oberen rechten Viertel einrasten und zieht es wieder heraus. Siehe [Grafik](Graphics-de#einrasten).

## Meilenstein 8f: das Dock

*16. Dezember 2026* · [`ea9e729`](https://github.com/eQuantic/equantic-os/commit/ea9e729)

Der Compositor zeichnet das Dock von Board 07 des Design-Canvas entlang des unteren Bildschirmrands,
über jedem Fenster: eine Kachel pro geöffneter App, nach app_id gruppiert, in der Reihenfolge, in der
die Apps geöffnet wurden, mit dem ersten Buchstaben des App-Namens, bis Apps Symbole mitliefern, und
einem Punkt für laufende Apps. Die Kachel unter dem Zeiger hebt sich, ihr Name darüber, und ein Klick
holt das vorderste Fenster der App nach vorn, ob minimiert oder nicht. Die Minimieren-Schaltfläche der
Titelleiste funktioniert: Ein minimiertes Fenster verlässt den Bildschirm, seine Kachel holt es
zurück, und die Tastatur geht an das Fenster, das dann oben liegt. Der Arbeitsbereich endet 14 px über
dem Dock, so wie Board 09 ein maximiertes Fenster zeichnet. Der Desktop-Test liest das Dock, wechselt
darüber zwischen zwei Apps und minimiert ein Fenster und holt es zurück. Siehe
[Grafik](Graphics-de#das-dock).

## Meilenstein 8e: Größenänderung an den Rändern

*16. Dezember 2026* · [`e03da10`](https://github.com/eQuantic/equantic-os/commit/e03da10)

Die Größe eines gerahmten Fensters wird an seinen Griffen geändert, so wie Board 10 des Design-Canvas
sie zeichnet: ein 8 px breites Band an jeder Seite, 6 px außerhalb des Rahmens und 2 px innerhalb, und
ein 16-px-L an jeder Ecke, das dort gewinnt, wo sich die Seiten treffen, und die weggeschnittene Ecke
einschließt. Der Griff unter dem Zeiger leuchtet in accent-300 entlang des Rahmens auf, und der Zeiger
wird zum Doppelpfeil seiner Richtung. Ein Ziehen konfiguriert den Client einmal pro Stapel von
Eingaben mit dem Zustand `resizing` von xdg-shell, innerhalb seiner Grenzen und einer Untergrenze von
160x80, und hält die nicht gezogenen Seiten an ihrem Platz, während der Client jede Größe übernimmt;
ein Client, der seinen eigenen Rahmen zeichnet, kann dasselbe Ziehen starten. Der Desktop-Test lässt
eine Seite aufleuchten, zieht sie hinaus und zurück, zieht eine Ecke hinaus und zurück und findet an
einem maximierten Fenster keine Griffe. Siehe [Grafik](Graphics-de#größenänderung).

## Meilenstein 8d: Ecken und Schatten

*15. Dezember 2026* · [`bda602c`](https://github.com/eQuantic/equantic-os/commit/bda602c)

Ein gerahmtes Fenster hat rundum 12-px-Ecken, den Radius der kompakten Leiste: Der Compositor schneidet
die Surfaces des Clients mit einem Textur-Shader, der an die Stelle des Standard-Shaders von Smithay
tritt, auf die Kurve zu, wobei er in den eigenen Pixeln des Rahmens rechnet, und zeichnet den Rand als
Ring, der ihr folgt. Jedes Fenster wirft den Schatten des Designs, e2, wenn es aktiv ist, und e1, wenn
nicht, nur außerhalb seiner Form zu sehen; ein maximiertes Fenster hat ungerundete Ecken und keinen.
Der Zeiger erreicht ein Fenster nur auf seiner Form. Der Shader des Schattens ist entlang der Kanten
exakt und tastet nur ab, was die Ecken wegschneiden, und eqos-chrome führt dasselbe Modell auf der CPU
aus, von seinen Tests an der Mathematik gemessen; der Desktop-Test liest die Ecken und den Schatten auf
dem Bildschirm bei den Werten dieses Modells, und ein Klick in eine weggeschnittene Ecke muss den
Desktop erreichen. Siehe [Grafik](Graphics-de#ecken-und-schatten).

## Meilenstein 8c: die obere Leiste

*15. Dezember 2026* · [`9b7a950`](https://github.com/eQuantic/equantic-os/commit/9b7a950)

Der Compositor zeichnet die obere Leiste des Designs eQuantic Glass quer über den oberen Rand des
Bildschirms: das eQuantic-Symbol, den Namen der aktiven App, aus ihrem Desktop-Eintrag oder sonst aus
dem Titel des Fensters, und die Uhr in der Zeitzone des Systems, die geweckt wird, sobald eine Minute
umschlägt und wenn die Uhr gestellt wird. Fenster werden im Bereich darunter platziert, maximiert und
gezogen. Die Leiste wird im Compositor gezeichnet, so wie GNOME Shell seine eigene zeichnet, und ist
deckend, bis das Glas kommt. eqos-chrome hat gelernt, Vektorpfade zu füllen, und zeichnet das Symbol
aus dem eigenen SVG des Design-Canvas. Der Desktop-Test hält den linken Teil der Leiste gegen ein
Referenzbild und verlangt, dass die Uhr die Zeit des Systems zeigt. Dies ist der erste Entwurf, der mit
einem Abschnitt Prior art begann, wie es das Projekt jetzt verlangt. Siehe
[Grafik](Graphics-de#die-obere-leiste).

## Meilenstein 8b: Sitzungen über logind

*15. Dezember 2026* · [`b934e04`](https://github.com/eQuantic/equantic-os/commit/b934e04)

Jedes Image mit systemd hat einen D-Bus-Systembus, den dbus-broker betreibt, und darauf logind; der
Bericht des Boots nennt beide, und ein Boot ohne sie scheitert. Der Compositor läuft in einer
logind-Sitzung vom Typ `wayland` auf seat0 und VT 1: Seine Unit öffnet die Sitzung über einen eigenen
PAM-Dienst, `pam_systemd` von Linux-PAM registriert sie, und libseat, jetzt nur mit dem logind-Backend
gebaut, bezieht die Display- und Eingabegeräte von logind. Der Desktop-Test liest die Sitzung von
logind zurück und verlangt, dass der Benutzerbus der Sitzung antwortet. Linux-PAM wird ohne `pam_unix`
gebaut, da sich noch niemand mit einem Passwort anmeldet, und sein Build braucht libcrypt, das
libxcrypt bereitstellt, seit glibc es nicht mehr mitliefert; expat kommt mit dem Bus. Die Boots des
Disk-Images segnet die eigene Gesundheitsprüfung von systemd, `systemd-boot-check-no-failures`,
die den Bus brauchte, anstelle des Skripts, das sie vertrat. Siehe [Grafik](Graphics-de#der-compositor)
und [Updates](Updates-de#boot-zählung).

## Meilenstein 8a: Fensterrahmen

*14. Dezember 2026* · [`cfd2bb3`](https://github.com/eQuantic/equantic-os/commit/cfd2bb3)

Fenster erhalten den Rahmen des Systems: die kompakte Titelleiste des Designs eQuantic Glass, vom
Compositor für jeden Client gezeichnet, der über xdg-decoration darum bittet. Der Titel steht in Inter,
auf dem Fenster zentriert, und Schließen, Minimieren und Maximieren sitzen links, farbig auf dem aktiven
Fenster und neutral auf den anderen. Ein Ziehen an der Leiste verschiebt das Fenster, Schließen bittet
den Client, sich zu schließen, und Maximieren oder ein Doppelklick lässt das Fenster den Bildschirm
füllen und stellt es wieder her; Minimieren wartet auf das Dock. Den Rahmen zeichnet ein neues Crate,
`eqos-chrome`, dessen Tests auf dem Build-Rechner laufen. Der Desktop-Test hält eine aktive und eine
inaktive Leiste gegen Referenzbilder, zieht, schließt, maximiert und stellt Fenster wieder her und
verlangt, dass jeder Client sagt, was er erhalten hat; die Screen-Schritte von forge können nun ziehen
und doppelklicken. Der erste Doppelklick fand heraus, dass libinput die Tasten des virtuellen Tablets
von QEMU entprellte und den zweiten Klick verlor, sobald der Compositor die Eingabe spät las; das Tablet
ist jetzt als virtuell markiert, wie das von spice. Siehe [Grafik](Graphics-de#fensterrahmen).

## Meilenstein 7b: llvmpipe

*14. Dezember 2026* · [`e0300be`](https://github.com/eQuantic/equantic-os/commit/e0300be)

Mesa zeichnet mit llvmpipe statt softpipe: Shader werden mit LLVM 23 zu x86_64-Code kompiliert, aus dem
Quellcode gebaut, als eine gemeinsame Bibliothek mit nur dem X86-Target, und das Zeichnen verteilt sich
auf jeden Kern. Der Compositor meldet in QEMU `renderer=gles:llvmpipe`, und der GL-Client zeichnet
ebenfalls damit. Der Cross-Build von LLVM braucht Werkzeuge, die auf dem Build-Rechner laufen, daher
baut ein neues Rezept `llvm-native` sie, mit einem `llvm-config`, das das x86_64-LLVM für den Build von
Mesa beschreibt; forge gibt CMake-Projekten nun eine Toolchain-Datei und weigert sich, ein Image
zusammenzusetzen, das Code für eine andere Maschine enthält. Der erste Boot mit llvmpipe fand einen
Fehler im Compositor: Er reihte Bilder ein, ohne darauf zu warten, dass sie gezeichnet waren, wenn KMS
selbst nicht warten kann, was das synchrone Zeichnen von softpipe verdeckt hatte; jetzt wartet er.
Siehe [Grafik](Graphics-de#der-compositor).

## Meilenstein 7a: Text auf dem Desktop

*13. Dezember 2026* · [`bb5a8ef`](https://github.com/eQuantic/equantic-os/commit/bb5a8ef)

Der Compositor zeichnet Text, mit cosmic-text in Rust, aus den Schriften unter `/usr/share/fonts`, und
das Desktop-Image liefert Inter aus, die Schriftart, die das Designsystem für die Oberfläche nennt. Sein
erster Text ist ein Label, "eQuanticOS" in Inter SemiBold, unten links auf dem Desktop, hinter jedem
Fenster. Der Desktop-Test verlangt, dass das Schriftsystem Inter gewählt hat, und hält die Region des
Labels gegen ein Referenzbild, sodass ein anderer String, eine andere Größe, ein anderer Schnitt oder
eine andere Schrift ihn scheitern lässt; ein Screen-Schritt kann so ein `golden` nun benennen. Ein
System ohne Schrift reißt den Compositor nicht mehr mit. In einem Git-Worktree baut `./eqos` in das
`out/` des Haupt-Checkouts. Siehe [Grafik](Graphics-de#text).

## Meilenstein 6b: Clients auf dem GPU-Weg

*13. Dezember 2026* · [`017873b`](https://github.com/eQuantic/equantic-os/commit/017873b)

Clients können in ihren eigenen Fenstern mit EGL und OpenGL ES zeichnen, über die Wayland-Plattform von
Mesa auf libwayland 1.26, und dma-bufs übergeben, die der Compositor über linux-dmabuf in OpenGL ES
importiert. Der Test `desktop` stapelt nun drei Fenster: eines per wl_shm, eines per dma-buf von einem
Client, der seinen eigenen Puffer auf dem Display-Gerät allokiert, und eines mit OpenGL ES gezeichnet,
und liest alle drei vom Bildschirm zurück, bevor der Klick an den GL-Client geht. Der Compositor meldet,
welche Art Puffer jedes Fenster gesendet hat. Neue Rezepte: libffi, wayland, wayland-protocols und
`eqos-probes`; die Toolbox baut ihren eigenen `wayland-scanner`. forge prüft nun Shell-Skripte aus
Overlays mit `sh -n`, nachdem ein kaputtes `boot-check` einen Test sein ganzes Timeout gekostet hat.
Siehe [Grafik](Graphics-de#clients).

## Meilenstein 6a: Zeichnen mit OpenGL ES

*13. Dezember 2026* · [`ae50e3d`](https://github.com/eQuantic/equantic-os/commit/ae50e3d)

Der Compositor zeichnet mit OpenGL ES über Mesa 26.3.2: GBM allokiert die Puffer, die das Display
ausliest, EGL und der `GlesRenderer` von Smithay zeichnen hinein, und der `DrmCompositor` von Smithay
flippt sie. Mesa wird nur mit softpipe gebaut, daher fällt GBM auf dem virtio-gpu von QEMU auf
`kms_swrast` zurück, und derselbe Weg läuft in jedem Test. Der Compositor meldet seinen Renderer, und
der Test `desktop` verlangt `renderer=gles:`, bevor er wie zuvor das Fenster, den Zeiger und den Klick
zurückliest; die Farben stimmen exakt. `gcc-runtime` liefert nun auch `libstdc++` aus, und pixman ging
mit dem Software-Renderer. Siehe [Grafik](Graphics-de).

## Meilenstein 5b: unser eigener Compositor

*13. Dezember 2026* · [`07341ba`](https://github.com/eQuantic/equantic-os/commit/07341ba)

`eqos-compositor`, der eigene Wayland-Compositor von eQuanticOS in Rust auf Smithay, steuert das Display
über KMS an und zeichnet in Software (pixman auf Dumb-Buffern, noch ohne Mesa), mit Eingabe über
libinput, Tastaturbelegungen über xkbcommon und Geräten über libseat. Er zeigt Fenster zentriert, folgt
dem Zeiger und gibt die Tastatur an das angeklickte Fenster. Der Test `desktop` bedient ihn wie ein
Mensch: Ein Wayland-Client zeigt ein Fenster, forge liest es vom Bildschirm zurück, bewegt den Zeiger
über das Tablet von QEMU und liest den Pfeil zurück, klickt dann, und der Klick muss den Client
erreichen. Neue Rezepte: pixman, libevdev, mtdev, libinput, libxkbcommon, xkeyboard-config, seatd und
`eqos-desktop`, das erste aus diesem Repository gebaute (`local`) und das erste in Rust. `kms-probe`
musste dem Compositor weichen. Siehe [Grafik](Graphics-de) und
[Tests](Testing-de#den-bildschirm-prüfen).

## Meilenstein 5a: Pixel auf dem Bildschirm

*13. Dezember 2026* · [`3a22b3a`](https://github.com/eQuantic/equantic-os/commit/3a22b3a)

Der Kernel steuert das Display über Modesetting an, mit DRM und virtio-gpu, und libdrm 2.4.134 wird
gebaut. `kms-probe` setzt den bevorzugten Modus des Displays und malt vier Quadranten, und der Test des
neuen Images `desktop` liest den Bildschirm über QMP von QEMU zurück und scheitert, wenn nicht jeder
Quadrant seine Farbe zeigt. Sein erster Lauf fing auf, dass der Screenshot das Standard-VGA von q35
statt virtio-gpu las. Siehe [Grafik](Graphics-de) und [Tests](Testing-de#den-bildschirm-prüfen).

## Meilenstein 4: signierte Updates über HTTPS

*13. Dezember 2026* · [`810c577`](https://github.com/eQuantic/equantic-os/commit/810c577)

systemd-sysupdate lädt Releases über HTTPS herunter und installiert nichts, wenn das Manifest
`SHA256SUMS` nicht eine gültige Signatur des Release-Schlüssels trägt und jede Datei zu ihm passt. Das
System erhält networkd mit DHCP, resolved ohne eingebauten Fallback-DNS, GnuPG 2.5.24 und seine fünf
Bibliotheken sowie Mozillas CA-Set in `/usr`. forge erzeugt die Entwicklungsschlüssel und die Test-CA,
signiert Manifeste und führt die Szenarien gegen einen echten HTTPS-Server aus, wobei es dem Gast seine
URL und CA als systemd-Credentials über SMBIOS übergibt. Neue Szenarien: `untrusted-signature` und
`corrupt-download`. Siehe [Updates und Rollback](Updates-de) und
[Netzwerk und Vertrauen](NetworkAndTrust-de).

## Meilenstein 3b: atomare A/B-Updates mit automatischem Rollback

*13. Dezember 2026* · [`555e892`](https://github.com/eQuantic/equantic-os/commit/555e892)

systemd-sysupdate installiert eine neue Version in den freien `/usr`-Slot und ihr UKI mit drei
Versuchen. Eine Version, die sauber bootet, wird gesegnet und behalten; eine, die dreimal scheitert,
wird verworfen, und systemd-boot kehrt zur vorherigen Version zurück. `equanticos-health-check`
entscheidet ohne D-Bus, was sauber heißt, und ein abschließendes `disable *`-Preset hält systemd davon
ab, Units zu aktivieren, die niemand gewählt hat. Die ersten Szenarien: `update` und `rollback`. Siehe
[Updates und Rollback](Updates-de#boot-zählung).

## Meilenstein 3a: eine GPT-Disk über UEFI

*13. Dezember 2026* · [`082b311`](https://github.com/eQuantic/equantic-os/commit/082b311)

Das Image `disk`: eine von systemd-repart erzeugte GPT-Disk mit einer ESP, zwei `/usr`-Slots (erofs,
schreibgeschützt) und einem ext4-Root. Es bootet über OVMF, systemd-boot und ein UKI, gebaut vom
`ukify` unseres systemd, mit einem systemd-initrd, das `/usr` aus dem Slot einhängt, den das UKI nennt.
Siehe [Bootvorgang](BootProcess-de) und [Festplattenlayout](DiskLayout-de).

## Meilenstein 2: systemd als PID 1

*13. Dezember 2026* · [`8425336`](https://github.com/eQuantic/equantic-os/commit/8425336)

systemd 262 bootet das Image `base` sauber, mit den Bibliotheken von util-linux darunter. `boot-check`
wartet auf `systemctl is-system-running --wait` und meldet `running` oder jede fehlgeschlagene Unit mit
ihrem Journal. Siehe [Tests](Testing-de#boot-check).

## Meilenstein 1: eine bootfähige Basis aus dem Quellcode

*11. Dezember 2026* · [`2f5d8df`](https://github.com/eQuantic/equantic-os/commit/2f5d8df)

forge, die Toolbox und die ersten Rezepte: Linux 7.3.8, glibc 2.44 und busybox, von einem arm64-Host
per Cross-Compiling für x86_64 gebaut und in QEMU vom Image `minimal` gebootet, dessen Test auf den
Marker besteht, den sein `/init` ausgibt. Jede Quelle per sha256 festgelegt, Merged `/usr` erzwungen.
Siehe [Erste Schritte](GettingStarted-de) und [Rezepte](Recipes-de).
