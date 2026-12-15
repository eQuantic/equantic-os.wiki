# Mitwirken

> 🌐 Diese Seite auf: [English](Contributing) · [Português](Contributing-pt-BR) · [Español](Contributing-es) · [Français](Contributing-fr) · **Deutsch**

Wie eine Änderung zu eQuanticOS gelangt, vom Issue bis zum Merge. Die Regeln selbst stehen im
Abschnitt Workflow der [CLAUDE.md](https://github.com/eQuantic/equantic-os/blob/main/CLAUDE.md) des
Repositorys, im selben Wortlaut wie [AGENTS.md](https://github.com/eQuantic/equantic-os/blob/main/AGENTS.md);
Menschen und Agenten befolgen dieselben, und Werkzeuge prüfen die meisten davon.

## Das Board

Die Arbeit liegt auf dem [eQuanticOS-Board](https://github.com/orgs/eQuantic/projects/18): Epics (The
desktop, Reference hardware, Releases, The toolchain, Engineering workflow) und darunter Features,
Stories, Tasks und Bugs. Jede Änderung beginnt mit einem Issue dort.

- **Ein Issue übernehmen:** Weisen Sie es sich selbst zu und setzen Sie es auf In progress. Ein Issue,
  das schon In progress ist, gehört jemandem; eines mit dem Label `good first issue` ist für einen
  ersten Beitrag reserviert.
- **Ein Issue anlegen:** mit `scripts/new-issue.py`, das es ganz oder gar nicht anlegt: seinen Typ,
  das Epic oder Feature, zu dem es gehört, und seine Punkte (1, 2, 3, 5, 8 oder 13; Größeres wird
  geteilt) oder die Priorität eines Epics. Es setzt das Issue auf das Board und liest es zurück.

```bash
python3 scripts/new-issue.py --type Task --parent 22 --points 3 --title 'What it delivers' --body-file body.md
```

- **Der Status folgt der Arbeit:** In progress, wenn der Branch beginnt, In review, wenn der Pull
  Request geöffnet wird, Done, wenn er gemergt wird. `python3 scripts/roadmap.py` meldet die Termine
  des Boards und die Prognose für den Rest.

## Branches und Commits

- **Ein Branch pro Änderung**, `<type>/<slug>`, in einem eigenen Worktree: `feat/clients-draw-with-egl`,
  `fix/the-initrd-finds-its-partitions`. Die Typen sind `feat`, `fix`, `chore`, `refactor`, `docs`,
  `test`, `ci`, `perf` und `build`. Nichts geht direkt nach `main`.
- **Commits** auf Englisch, `emoji type: description`: ✨ feat · 🐛 fix · 📝 docs · ♻️ refactor ·
  ✅ test · 🔧 chore · 👷 ci · ⚡ perf · 📦 build · 💄 style.
- **Keine Nennung irgendeines Werkzeugs** in einem Commit oder einem Pull Request: keine Co-Autorenschaft
  für einen Assistenten, kein Sitzungslink, keine „generated with“-Zeile. CI liest jede Commit-Nachricht
  und scheitert bei einer solchen.

## Pull Requests

1. **Beweisen Sie es.** Jedes Image, das die Änderung erreichen kann, besteht `./eqos test <image>` auf
   dem Branch ([Tests](Testing-de)). Der Proof des Pull Requests nennt die Images und was sie
   ausgegeben haben.
2. **Prüfen Sie es selbst, dann öffnen Sie es.** Der Titel wird zum Betreff des Squash-Commits, der
   Text folgt dem Template und enthält `Closes #N`.
3. **Copilot prüft es**, höchstens drei Runden: Ein Defekt wird behoben und bewiesen und verdient eine
   weitere Runde; ein Nit wird behoben oder erfasst; ein falscher Befund wird mit dem beantwortet, was
   ihn widerlegt. Kann Copilot nicht laufen, tritt ein sekundäres Review auf dem Rechner des
   Maintainers an seine Stelle.
4. **Er wird per Squash gemergt**, sobald CI grün ist und er genehmigt wurde. Die Pull Requests des
   Owners genehmigt ein Workflow, der prüft, dass jeder Commit vom Owner stammt; der eines Mitwirkenden
   wartet auf das Review des Owners.

CI läuft bei jedem Pull Request auf GitHub Actions:

| Job | Prüft |
|---|---|
| `commit-messages` | keine Commit-Nachricht trägt die Nennung eines Werkzeugs oder Überreste davon |
| `workflow-section` | `CLAUDE.md` und `AGENTS.md` tragen denselben Abschnitt Workflow |
| `openspec` | jede OpenSpec-Änderung und jede Spec validiert streng |
| `forge` | forge baut mit seinen festgelegten Abhängigkeiten |
| `roadmap` | die Arithmetik der Board-Skripte |
| `scripts` | jedes Shell-Skript lässt sich parsen, und die Session-Hooks unterscheiden weiterhin richtig |

Die Boots laufen dort noch nicht ([#24](https://github.com/eQuantic/equantic-os/issues/24)): Bis sie
es tun, muss der Autor sie ausführen.

## Specs

Eine Änderung, die Verhalten schafft oder ändert, beginnt mit einem OpenSpec-Vorschlag im selben Pull
Request (`/opsx:propose` in Claude Code) unter `openspec/changes/` und wird vor dem Merge mit
`openspec archive <change> --yes` archiviert, was ihre Anforderungen in `openspec/specs/` schreibt.
So entsprechen die Specs auf `main` immer dem Code auf `main`. Eine Fähigkeit bekommt ihre Spec, wenn
eine Änderung sie zum ersten Mal berührt. Die CLI ist durch `tools/openspec/package-lock.json`
festgelegt und läuft über `scripts/openspec.sh`.

## Stand der Technik

Bevor ein Entwurf einen Mechanismus festlegt, fragt er zuerst, was das Upstream-Projekt schon
bereitstellt (systemd, Mesa, Smithay, die Spezifikationen der UAPI group), und nimmt es, außer er
sagt, warum nicht. Dann fragt er, wie Fedora, die Referenzdistribution, es löst, und liest, wie
Fedora, Debian und Ubuntu und die eQuanticOS in diesem Bereich nächsten Projekte es gebaut haben, in
ihrer Dokumentation und in ihrem Quellcode. [docs/PRIOR-ART.md](https://github.com/eQuantic/equantic-os/blob/main/docs/PRIOR-ART.md) führt sie Bereich für Bereich
auf, mit den Dateien, die zu lesen sind:

| Bereich | Die nächsten Projekte |
|---|---|
| Der Build und die Toolchain | Buildroot, Yocto, Arch, NixOS, Alpine |
| Boot, Plattenlayout, Updates, Vertrauen, erster Start | GNOME OS, Fedora Silverblue, CoreOS und bootc, ChromeOS, SteamOS, Ubuntu Core |
| Grafik, der Compositor und die Shell, Eingabe, Text, Sitzungen | GNOME Shell und Mutter, KWin, cosmic-comp, niri, wlroots und Sway; macOS ist der Qualitätsmaßstab |
| Netzwerk | die Entscheidungen der drei Distributionen und was die Projekte oben ausliefern |

Der Entwurf, das `design.md` einer OpenSpec-Änderung, beginnt mit einem Abschnitt Prior art: was
jedes Projekt tut, warum, und was eQuanticOS besser oder anders macht. Übernommen wird nur die Idee,
nie Code: eQuanticOS steht unter MIT, und das meiste, was diese Distributionen ausliefern, unter GPL.
Welche configure-Optionen eine `.spec` setzt, ist also eine Tatsache, die wir nutzen dürfen; ein
kopierter Patch, ein Skript oder eine Unit-Datei bringt eine andere Lizenz mit.

## Das Wiki

Die Dokumentation wandert mit der Änderung. Eine Seite ändert sich in allen fünf Sprachen, in einem
Commit auf einem Branch des Wiki-Repositorys, der genauso heißt wie der Branch des Pull Requests, und
dieser Branch wird in den master des Wikis gemergt, wenn der Pull Request gemergt wird. Der Abschnitt
[Für Mitwirkende](Home-de#für-mitwirkende) der Startseite sagt, wie die Seiten und ihre Übersetzungen
aufgebaut sind.

## Sessions

Claude-Code-Sessions starten mit der `.claude/settings.json` des Repositorys: jede Nennung
abgeschaltet, und Hooks, die das festgelegte OpenSpec-CLI in den PATH legen, einen Branch außerhalb der
Konvention ablehnen und ein Issue ablehnen, das auf anderem Weg als mit `scripts/new-issue.py` angelegt
wird. In einem Cloud-Container setzt der Start-Hook außerdem die Git-Identität des Owners und schaltet
das Signieren ab.

## Governance und Sicherheit

[GOVERNANCE.md](https://github.com/eQuantic/equantic-os/blob/main/GOVERNANCE.md) sagt, wer wie
entscheidet. Eine Sicherheitslücke wird privat gemeldet, wie
[SECURITY.md](https://github.com/eQuantic/equantic-os/blob/main/SECURITY.md) es beschreibt, nie in einem
öffentlichen Issue.
