# Befehle

> 🌐 Diese Seite auf: [English](Commands) · [Português](Commands-pt-BR) · [Español](Commands-es) · [Français](Commands-fr) · **Deutsch**

Jeder Befehl läuft über `./eqos`, vom Wurzelverzeichnis des Repositorys aus. Es führt forge in der
[Toolbox](Toolbox-de) mit denselben Argumenten aus.

## list

```bash
./eqos list
```

Jedes Rezept mit seiner Version und `built`, wenn das Paket für seinen aktuellen Key existiert.

## build

```bash
./eqos build <recipe>...
```

Baut die Rezepte und alles, wovon sie abhängen, in Abhängigkeitsreihenfolge. Ein Rezept, dessen Paket
für seinen aktuellen Key existiert, meldet `cached` und wird übersprungen. Ein Fehler gibt die letzten
60 Zeilen des Logs aus; das ganze Log liegt in `out/logs/<recipe>.log`.

## image

```bash
./eqos image <image>
```

Baut jedes Paket, das das Image braucht, und setzt es in `out/images/<image>/` zusammen: `vmlinuz` und
`initramfs.cpio.gz`, oder `disk.raw` bei einem Disk-Image.

## run

```bash
./eqos run <image>
```

```bash
./eqos run <image> --display
```

Setzt das Image zusammen und bootet es mit der seriellen Konsole in Ihrem Terminal. Außerhalb eines
Test-Boots geben die systemd-Images dort eine Root-Shell. `Ctrl-A X` beendet QEMU. Ein Disk-Image
bootet wirklich: Was sich auf der Disk und in den Variablen der Firmware ändert, bleibt.

Mit `--display` bekommt das Image außerdem einen Bildschirm, eine Tastatur und ein Tablet
(virtio-gpu, eine virtio-Tastatur und ein virtio-Tablet), und QEMU stellt den Bildschirm über VNC
bereit. Vor dem Boot gibt forge die Adresse und ein für diesen Boot erzeugtes Passwort aus:

```text
  screen  vnc://localhost:5901  password k7mq2xae
          macOS: open 'vnc://:k7mq2xae@localhost:5901'
          later, from another terminal: ./eqos screen
```

Auf einem Mac öffnet die Zeile `open` den Bildschirm in der Bildschirmfreigabe; jeder VNC-Viewer
genügt. `./eqos` veröffentlicht den Port nur auf dem `127.0.0.1` des Hosts und auch nur für
`run --display` ([Toolbox](Toolbox-de#wie-eqos-sie-ausführt)). Die Konsole bleibt im Terminal, und
`Ctrl-A X` beendet QEMU weiterhin.

## screen

```bash
./eqos screen
```

```bash
./eqos screen --url
```

Öffnet den Bildschirm des Boots, den `run --display` bereitstellt, von einem anderen Terminal aus,
sobald das Log des Boots die von forge ausgegebene Adresse aus dem Blick gescrollt hat. Der Befehl
läuft nur auf dem Host: Er findet den Container der Toolbox, der `EQOS_VNC_PORT` veröffentlicht,
liest dort das Passwort des Boots und öffnet `vnc://:<password>@localhost:<port>` in der
Bildschirmfreigabe. Mit `--url`, oder auf einem Host ohne das `open` von macOS, gibt er stattdessen
die Adresse aus. Läuft kein solcher Boot, sagt er das und endet mit Status 1.

## test

```bash
./eqos test <image>
```

```bash
./eqos test <image> --only <boot|scenario>
```

Setzt das Image zusammen, bootet es headless und besteht nur, wenn es seinen Pass-Marker ausgibt und
sich ausschaltet; führt dann jedes seiner Szenarien aus. `--only boot` führt den Single-Boot-Test aus,
`--only <name>` ein Szenario. Logs und Screenshots landen in `out/images/<image>/`
([Tests](Testing-de)).

## Umgebung

| Variable | Standard | Bedeutung |
|---|---|---|
| `EQOS_WORK_SIZE` | `12g` | die Größe des Build-tmpfs |
| `EQOS_VNC_PORT` | `5901` | der Port des Hosts für den Bildschirm von `run --display`, auf `127.0.0.1` |
| `FORGE_UPDATE_GOLDENS` | nicht gesetzt | `1` schreibt das Referenzbild jedes Screen-Schritts vom Bildschirm, statt zu vergleichen ([Tests](Testing-de#den-bildschirm-prüfen)) |

In einem Git-Worktree baut `./eqos` in das `out/` des Haupt-Checkouts: die Downloads, die Schlüssel und
die Pakete, die nach ihren Build-Schlüsseln abgelegt sind, sodass ein Worktree alles wiederverwendet,
was bereits gebaut ist. Zwei Worktrees, die gleichzeitig dasselbe Image testen, teilen sich dessen
`out/images/<image>`.
