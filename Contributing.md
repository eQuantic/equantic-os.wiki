# Contributing

> 🌐 This page in: **English** · [Português](Contributing-pt-BR) · [Español](Contributing-es) · [Français](Contributing-fr) · [Deutsch](Contributing-de)

How a change reaches eQuanticOS, from the issue to the merge. The rules themselves are the Workflow
section of the repository's [CLAUDE.md](https://github.com/eQuantic/equantic-os/blob/main/CLAUDE.md),
the same text as [AGENTS.md](https://github.com/eQuantic/equantic-os/blob/main/AGENTS.md); people and
agents follow the same ones, and tools check most of them.

## The board

The work is on the [eQuanticOS board](https://github.com/orgs/eQuantic/projects/18): epics (The
desktop, Reference hardware, Releases, The toolchain, Engineering workflow), and under them features,
stories, tasks and bugs. Every change starts from an issue there.

- **Take an issue** by assigning it to yourself and moving it to In progress. One already In progress
  is someone's; one labelled `good first issue` is kept for a first contribution.
- **Create an issue** with `scripts/new-issue.py`, which creates it whole or not at all: its type, the
  epic or feature it belongs to, and its points (1, 2, 3, 5, 8 or 13; bigger is split), or an epic's
  priority. It puts the issue on the board and reads it back.

```bash
python3 scripts/new-issue.py --type Task --parent 22 --points 3 --title 'What it delivers' --body-file body.md
```

- **The status moves with the work:** In progress when the branch starts, In review when the pull
  request opens, Done when it merges. `python3 scripts/roadmap.py` reports the board's dates and the
  forecast of the rest.

## Branches and commits

- **A branch per change**, `<type>/<slug>`, in a worktree of your own: `feat/clients-draw-with-egl`,
  `fix/the-initrd-finds-its-partitions`. The types are `feat`, `fix`, `chore`, `refactor`, `docs`,
  `test`, `ci`, `perf` and `build`. Nothing goes to `main` directly.
- **Commits** in English, `emoji type: description`: ✨ feat · 🐛 fix · 📝 docs · ♻️ refactor ·
  ✅ test · 🔧 chore · 👷 ci · ⚡ perf · 📦 build · 💄 style.
- **No attribution of any tool** in a commit or a pull request: no co-authorship for an assistant, no
  session link, no "generated with" line. CI reads every commit message and fails on one.

## Pull requests

1. **Prove it.** Every image the change can reach passes `./eqos test <image>` on the branch
   ([Testing](Testing)). The pull request's Proof names the images and what they printed.
2. **Review it yourself, then open it.** The title becomes the squash commit's subject, the body
   follows the template and says `Closes #N`.
3. **Copilot reviews it**, three rounds at most: a defect is fixed and proved and earns another round;
   a nit is fixed or filed; a wrong finding is answered with what shows it. When Copilot cannot run, a
   secondary review takes its place on the maintainer's machine.
4. **It merges by squash** once CI is green and it is approved. The owner's own pull requests are
   approved by a workflow that checks every commit is the owner's; a contributor's waits for the
   owner's review.

CI runs on GitHub Actions on every pull request:

| Job | Checks |
|---|---|
| `commit-messages` | no commit message carries a tool's attribution or leftovers |
| `workflow-section` | `CLAUDE.md` and `AGENTS.md` carry the same Workflow section |
| `openspec` | every OpenSpec change and spec validates strictly |
| `forge` | forge builds with its pinned dependencies |
| `roadmap` | the board scripts' arithmetic |
| `scripts` | every shell script parses, and the session hooks still discriminate |

The boots do not run there yet ([#24](https://github.com/eQuantic/equantic-os/issues/24)): until they
do, they are the author's to run.

## Specs

A change that creates or changes behaviour starts with an OpenSpec proposal in the same pull request
(`/opsx:propose` in Claude Code), under `openspec/changes/`, and is archived before the merge with
`openspec archive <change> --yes`, which writes its requirements into `openspec/specs/`. So the specs
on `main` always match the code on `main`. A capability gets its spec the first time a change touches
it. The CLI is pinned by `tools/openspec/package-lock.json` and runs through `scripts/openspec.sh`.

## Prior art

Before a design settles a mechanism, it asks first what the upstream project already provides
(systemd, Mesa, Smithay, the UAPI group's specifications) and takes it unless it says why not. Then it
asks how Fedora, the reference distribution, solves it, and reads how Fedora, Debian and Ubuntu, and
the peers closest to eQuanticOS in that area, built it, in their documentation and their source.
[docs/PRIOR-ART.md](https://github.com/eQuantic/equantic-os/blob/main/docs/PRIOR-ART.md) lists them area by area, with the files to read:

| Area | The closest peers |
|---|---|
| The build and the toolchain | Buildroot, Yocto, Arch, NixOS, Alpine |
| Boot, disk layout, updates, trust, first boot | GNOME OS, Fedora Silverblue, CoreOS and bootc, ChromeOS, SteamOS, Ubuntu Core |
| Graphics, the compositor and the shell, input, text, sessions | GNOME Shell and Mutter, KWin, cosmic-comp, niri, wlroots and Sway; macOS is the quality bar |
| Networking | the three distributions' own choices, and what the peers above ship |

The design, an OpenSpec change's `design.md`, opens with a Prior art section: what each does, why,
and what eQuanticOS does better or differently. Only the idea is taken, never code: eQuanticOS is MIT
and most of what these distributions ship is GPL, so the configure flags a `.spec` passes are a fact
we may use, while a patch, a script or a unit file copied in brings another licence.

## The wiki

The documentation moves with the change. A page changes in all five languages, in one commit on a
branch of the wiki repository named exactly like the pull request's branch, and that branch is merged
into the wiki's master when the pull request merges. Home's [For contributors](Home#for-contributors)
says how the pages and their translations are laid out.

## Sessions

Claude Code sessions start from the repository's `.claude/settings.json`: every attribution off, and
hooks that put the pinned OpenSpec CLI on PATH, refuse a branch named outside the convention, and
refuse an issue created any way but `scripts/new-issue.py`. In a cloud container the start hook also
sets the owner's git identity and turns signing off.

## Governance and security

[GOVERNANCE.md](https://github.com/eQuantic/equantic-os/blob/main/GOVERNANCE.md) says who decides and
how. A vulnerability is reported privately, as
[SECURITY.md](https://github.com/eQuantic/equantic-os/blob/main/SECURITY.md) says, never in a public
issue.
