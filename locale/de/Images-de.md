# Images

> 🌐 Diese Seite auf: [English](Images) · [Português](Images-pt-BR) · [Español](Images-es) · [Français](Images-fr) · **Deutsch**

Ein **Image** ist ein bootfähiges System aus Paketen: `images/<name>/image.toml` sagt, welche Rezepte
hineinkommen, in welcher Reihenfolge, mit welchen Dateien obendrauf und welcher Kernel-Kommandozeile,
und wie sein Boot getestet wird.

## Die Images

| Image | PID 1 | Bootet von | Sein Test besteht, wenn |
|---|---|---|---|
| `minimal` | ein busybox-Shellskript | initramfs | `/init` glibc selbst ausführt |
| `base` | systemd | initramfs | `systemctl is-system-running --wait` `running` meldet: keine Unit ist gescheitert, und der Systembus und logind laufen |
| `disk` | systemd | eine GPT-Disk, über UEFI | wie `base`, dazu ist `/usr` erofs aus einem usr-Slot, root ist ext4, systemd-boot hat es gebootet und DHCP hat eine Adresse vergeben; danach seine [Update-Szenarien](Updates-de#die-szenarien) |
| `desktop` | systemd | initramfs | wie `base`, dazu [der Compositor](Graphics-de) in einer logind-Sitzung auf seat0 und VT 1, der mit OpenGL ES zeichnet, seine obere Leiste und sein Dock auf Glas, mit einer Tönung, die dem folgt, was hinter ihnen liegt, die Fenster dreier Clients (wl_shm, linux-dmabuf, EGL) in seinen Rahmen, den Zeiger und den Klick, über das Dock gewechselte Apps, zwei Fenster, über den Einrast-Assistenten nebeneinandergelegt und an ihrer gemeinsamen Seite zusammen in der Größe geändert, sowie ein Fenster, das gezogen, geschlossen, an einer Hälfte und einem Viertel eingerastet und wieder herausgezogen, mit seiner Hilfslinie an eine Seite angezogen und bei gedrückter Alt-Taste wieder davon weggezogen, ins Dock minimiert und zurückgeholt, maximiert und wiederhergestellt, über das Fenstermenü an seiner Maximieren-Schaltfläche und mit den Super-Tastenkürzeln platziert wird, jeweils auf dem Bildschirm geprüft |

Jedes baut auf dem darüber auf, und jedes existiert, weil es etwas beweist, was die anderen nicht
beweisen.

## image.toml

```toml
name = "base"
kernel = "linux"
# busybox before systemd: where both ship a tool (init, poweroff, halt...)
# systemd's must win.
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Feld | Bedeutung |
|---|---|
| `name` | muss der Name des Ordners sein |
| `kernel` | das Rezept, das `/boot/vmlinuz` installiert |
| `packages` | Rezepte, die ins Root-Dateisystem entpackt werden, **in dieser Reihenfolge**: Ein späteres Paket überschreibt die Dateien eines früheren |
| `cmdline` | die Kernel-Kommandozeile; in einem Disk-Image wird `@VERSION@` zur Version des Images |
| `overlays` | Ordner, relativ zu `images/`, der Reihe nach über das Root-Dateisystem kopiert; der Standard ist das eigene `overlay/` des Images |
| `strip_dev` | Header, statische Bibliotheken und Objektdateien, man- und info-Seiten sowie Dokumentation weglassen |
| `[disk]` | vorhanden bei einem [GPT-Disk-Image](DiskLayout-de); nicht vorhanden bei Kernel und initramfs |
| `[test]` | der Single-Boot-Test ([Tests](Testing-de)) |
| `[[scenario]]` | Multi-Boot-Tests eines Disk-Images ([Updates](Updates-de#die-szenarien)) |

Jede Abhängigkeit eines aufgeführten Pakets wird gebaut, aber nur die aufgeführten Pakete kommen ins
Image. Eine Bibliothek, die ein Paket zur Laufzeit braucht, muss ebenfalls aufgeführt werden: Das
Image `disk` führt zlib, xz, OpenSSL und curl auf, weil systemd-sysupdate sie lädt.

## Overlays

Ein Overlay ist ein Dateibaum, der nach den Paketen über das Root-Dateisystem kopiert wird: Units,
Presets, Skripte, Konfiguration. Images teilen sie: `disk` und `desktop` beginnen beide bei
`base/overlay` und fügen ihr eigenes hinzu.

forge prüft jedes Shell-Skript in einem Overlay mit `sh -n`, bevor es kopiert wird: Ein Skript, das sich
nicht parsen lässt, lässt den Build scheitern, statt beim Boot zu scheitern und einen Test sein Timeout
abwarten zu lassen.

Ein Image enthält nur x86_64-Code. Sobald seine Pakete und Overlays an ihrem Platz sind, liest forge den
Header jeder Datei im Root-Dateisystem und scheitert, wenn eine ELF-Datei für eine andere Maschine gebaut
ist, und nennt sie: Ein Werkzeug für den Build-Rechner (`llvm-native`) oder eine Bibliothek der Toolbox
würde sonst ins Image gelangen und erst scheitern, wenn etwas sie ausführt. Firmware unter
`/usr/lib/firmware` bleibt außen vor: Sie ist Code für die eigenen Prozessoren der Geräte.

Was `base/overlay` enthält:

| Datei | Warum |
|---|---|
| `/init` | ein Link auf systemd, zum Booten aus einem initramfs |
| `etc/systemd/system/default.target` | `multi-user.target` |
| `getty.target`, `systemd-firstboot.service` | maskiert: Es gibt noch kein `agetty`, und die Fragen beim ersten Boot werden das Onboarding von eQuanticOS sein |
| `equanticos-console.service` | eine Root-Shell auf der seriellen Konsole, außerhalb von Test-Boots |
| `equanticos-boot-check.service` und `usr/lib/equanticos/boot-check` | meldet den Zustand des Boots auf der Konsole ([Tests](Testing-de#boot-check)) |
| `usr/lib/systemd/system-preset/` | welche Units aktiviert sind ([unten](#presets)) |
| `usr/lib/systemd/network/89-equanticos-ethernet.network` | DHCP in kabelgebundenen Netzwerken ([Netzwerk und Vertrauen](NetworkAndTrust-de)) |
| `etc/nsswitch.conf` | Namensauflösung über systemd-resolved |

Was `desktop/overlay` hinzufügt:

| Datei | Warum |
|---|---|
| `etc/equanticos/expect-desktop` | die Desktop-Fakten von `boot-check`, in einem Test-Boot ([Tests](Testing-de#boot-check)) |
| `multi-user.target.wants/eqos-compositor.service` | der Compositor startet bei jedem Boot |
| `equanticos-session.service` | übergibt außerhalb eines Test-Boots, sobald der Compositor bereit ist, dessen Wayland-Socket an den Benutzer-Manager der Sitzung und startet dort `equanticos-session.target` |
| `etc/systemd/user/equanticos-session.target` | das eigene Target der Sitzung: Es bindet `graphical-session.target` und will `xdg-desktop-autostart.target` |
| `etc/xdg/autostart/eqos-probe-client.desktop`, `eqos-probe-dmabuf.desktop` | die Fenster, die ein interaktiver Boot öffnet, vom XDG-Autostart-Generator von systemd zu Benutzer-Units gemacht: das des Software-Probes, dann das des dma-buf-Probes |
| `etc/systemd/user/app-eqos\x2dprobe\x2ddmabuf@autostart.service.d/` | öffnet das dma-buf-Fenster, sobald das Software-Fenster gezeichnet ist, sodass es über dem größeren landet |

So zeigt `./eqos run desktop --display` ([Befehle](Commands-de#run)) die obere Leiste, das Dock mit
zwei Apps und deren zwei Fenster. Ein Test-Boot startet keine davon: Seine eigenen Clients, von
`boot-check` gestartet, sind die einzigen Fenster, in der Reihenfolge, in der der Test sie bedient.

### Presets

systemd aktiviert Units beim ersten Boot anhand von Presets und liefert kein abschließendes
`disable *` mit: Ohne eines würde der erste Boot jede Unit mit einem `[Install]`-Abschnitt aktivieren,
auch die Timer für automatische Updates und Neustarts. `99-equanticos-default.preset` ist dieses
`disable *`, sodass eine Unit nur läuft, wenn ein Preset oder ein Overlay sie aktiviert.
`10-equanticos.preset` deaktiviert `systemd-networkd-wait-online`, sodass der Boot nie auf das
Netzwerk wartet.

## Wie ein Image zusammengesetzt wird

`./eqos image <name>` baut jedes Paket, das es braucht, und dann:

- **Kernel und initramfs** (`minimal`, `base`, `desktop`): Die Pakete und Overlays werden in einen
  Baum entpackt, der neben `vmlinuz` zu `out/images/<name>/initramfs.cpio.gz` wird.
- **Disk** (`disk`): Derselbe Baum wird in `/usr` und den Rest geteilt, `/usr` wird zu einem
  erofs-Image, ein systemd-initrd und ein UKI werden gebaut, und systemd-repart schreibt eine
  GPT-Disk, `out/images/disk/disk.raw`. [Festplattenlayout](DiskLayout-de) erzählt das Ganze.

Die Werkzeuge, die Dateisysteme schreiben (systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat,
systemd-sysusers), kommen aus der Toolbox. Sie schreiben nur Dateien; keines davon wird im Image
ausgeliefert.
