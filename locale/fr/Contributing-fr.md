# Contribuer

> 🌐 Cette page en : [English](Contributing) · [Português](Contributing-pt-BR) · [Español](Contributing-es) · **Français** · [Deutsch](Contributing-de)

Comment un changement arrive dans eQuanticOS, de l'issue à la fusion. Les règles elles-mêmes sont la
section Workflow du [CLAUDE.md](https://github.com/eQuantic/equantic-os/blob/main/CLAUDE.md) du dépôt,
le même texte que [AGENTS.md](https://github.com/eQuantic/equantic-os/blob/main/AGENTS.md) ; les
personnes et les agents suivent les mêmes, et des outils en vérifient la plupart.

## Le tableau

Le travail est sur le [tableau eQuanticOS](https://github.com/orgs/eQuantic/projects/18) : des epics (The
desktop, Reference hardware, Releases, The toolchain, Engineering workflow), et dessous des features, des
stories, des tasks et des bugs. Tout changement part d'une issue du tableau.

- **Prendre une issue**, c'est se l'assigner et la passer à In progress. Une issue déjà In progress est
  à quelqu'un ; une issue avec le label `good first issue` est gardée pour une première contribution.
- **Créer une issue** se fait avec `scripts/new-issue.py`, qui la crée entière ou pas du tout : son
  type, l'epic ou la feature dont elle dépend, et ses points (1, 2, 3, 5, 8 ou 13 ; plus gros, on
  découpe), ou la priorité d'un epic. Il place l'issue sur le tableau et la relit.

```bash
python3 scripts/new-issue.py --type Task --parent 22 --points 3 --title 'What it delivers' --body-file body.md
```

- **Le statut suit le travail :** In progress quand la branche démarre, In review quand la pull request
  s'ouvre, Done quand elle est fusionnée. `python3 scripts/roadmap.py` donne les dates du tableau et la
  prévision pour le reste.

## Branches et commits

- **Une branche par changement**, `<type>/<slug>`, dans un worktree à vous : `feat/clients-draw-with-egl`,
  `fix/the-initrd-finds-its-partitions`. Les types sont `feat`, `fix`, `chore`, `refactor`, `docs`,
  `test`, `ci`, `perf` et `build`. Rien ne va directement sur `main`.
- **Les commits** en anglais, `emoji type: description` : ✨ feat · 🐛 fix · 📝 docs · ♻️ refactor ·
  ✅ test · 🔧 chore · 👷 ci · ⚡ perf · 📦 build · 💄 style.
- **Aucune attribution d'outil** dans un commit ni dans une pull request : pas de co-auteur pour un
  assistant, pas de lien de session, pas de ligne « generated with ». La CI lit chaque message de commit
  et échoue sur un seul.

## Pull requests

1. **Le prouver.** Chaque image que le changement peut atteindre réussit `./eqos test <image>` sur la
   branche ([Tests](Testing-fr)). La section Proof de la pull request nomme les images et ce qu'elles
   ont affiché.
2. **La relire soi-même, puis l'ouvrir.** Le titre devient le sujet du commit de squash, le corps suit
   le modèle et dit `Closes #N`.
3. **Copilot la relit**, trois tours au plus : un défaut est corrigé et prouvé, et mérite un autre
   tour ; un détail est corrigé ou consigné dans une issue ; une remarque erronée reçoit une réponse
   avec ce qui le montre. Quand Copilot ne peut pas tourner, une relecture secondaire prend sa place sur
   la machine du mainteneur.
4. **Elle est fusionnée par squash** quand la CI est verte et qu'elle est approuvée. Les pull requests du
   propriétaire sont approuvées par un workflow qui vérifie que chaque commit est du propriétaire ; celle
   d'un contributeur attend la relecture du propriétaire.

La CI tourne sur GitHub Actions à chaque pull request :

| Job | Vérifie |
|---|---|
| `commit-messages` | aucun message de commit ne porte l'attribution d'un outil ni de restes |
| `workflow-section` | `CLAUDE.md` et `AGENTS.md` portent la même section Workflow |
| `openspec` | chaque changement et chaque spec OpenSpec se valide en mode strict |
| `forge` | forge se construit avec ses dépendances épinglées |
| `roadmap` | l'arithmétique des scripts du tableau |
| `scripts` | chaque script shell s'analyse, et les hooks de session discriminent toujours |

Les démarrages ne tournent pas encore là ([#24](https://github.com/eQuantic/equantic-os/issues/24)) :
d'ici là, c'est à l'auteur de les lancer.

## Specs

Un changement qui crée ou modifie un comportement commence par une proposition OpenSpec dans la même
pull request (`/opsx:propose` dans Claude Code), sous `openspec/changes/`, et est archivé avant la
fusion avec `openspec archive <change> --yes`, qui écrit ses exigences dans `openspec/specs/`. Ainsi
les specs de `main` correspondent toujours au code de `main`. Une capacité reçoit sa spec la première
fois qu'un changement la touche. La CLI est épinglée par `tools/openspec/package-lock.json` et se lance
via `scripts/openspec.sh`.

## État de l'art

Avant qu'une conception arrête un mécanisme, elle demande d'abord ce que le projet upstream fournit
déjà (systemd, Mesa, Smithay, les spécifications du UAPI group) et le prend, sauf si elle dit
pourquoi non. Ensuite elle demande comment Fedora, la distribution de référence, le résout, et lit
comment Fedora, Debian et Ubuntu, et les pairs les plus proches d'eQuanticOS dans ce domaine, l'ont
construit, dans leur documentation et dans leur code source. [docs/PRIOR-ART.md](https://github.com/eQuantic/equantic-os/blob/main/docs/PRIOR-ART.md) les liste
domaine par domaine, avec les fichiers à lire :

| Domaine | Les pairs les plus proches |
|---|---|
| Le build et la toolchain | Buildroot, Yocto, Arch, NixOS, Alpine |
| Démarrage, disposition du disque, mises à jour, confiance, premier démarrage | GNOME OS, Fedora Silverblue, CoreOS et bootc, ChromeOS, SteamOS, Ubuntu Core |
| Graphisme, le compositeur et le shell, saisie, texte, sessions | GNOME Shell et Mutter, KWin, cosmic-comp, niri, wlroots et Sway ; macOS est l'étalon de qualité |
| Réseau | les choix des trois distributions, et ce que livrent les pairs ci-dessus |

La conception, le `design.md` d'un changement OpenSpec, s'ouvre sur une section Prior art : ce que
fait chacun, pourquoi, et ce qu'eQuanticOS fait mieux ou autrement. Seule l'idée est reprise, jamais
le code : eQuanticOS est sous MIT et l'essentiel de ce que livrent ces distributions est sous GPL,
donc les options de configure qu'un `.spec` passe sont un fait que nous pouvons utiliser, alors qu'un
patch, un script ou un fichier d'unit copié apporte une autre licence.

## Le wiki

La documentation avance avec le changement. Une page change dans les cinq langues, dans un seul commit
sur une branche du dépôt du wiki nommée exactement comme la branche de la pull request, et cette branche
est fusionnée dans le master du wiki quand la pull request est fusionnée. La section
[Pour les contributeurs](Home-fr#pour-les-contributeurs) de l'Accueil dit comment les pages et leurs
traductions sont organisées.

## Sessions

Les sessions Claude Code démarrent depuis le `.claude/settings.json` du dépôt : toute attribution
désactivée, et des hooks qui mettent la CLI OpenSpec épinglée dans le PATH, refusent une branche nommée
hors de la convention, et refusent une issue créée autrement que par `scripts/new-issue.py`. Dans un
conteneur cloud, le hook de démarrage fixe aussi l'identité git du propriétaire et désactive la
signature.

## Gouvernance et sécurité

[GOVERNANCE.md](https://github.com/eQuantic/equantic-os/blob/main/GOVERNANCE.md) dit qui décide et
comment. Une vulnérabilité se signale en privé, comme le dit
[SECURITY.md](https://github.com/eQuantic/equantic-os/blob/main/SECURITY.md), jamais dans une issue
publique.
