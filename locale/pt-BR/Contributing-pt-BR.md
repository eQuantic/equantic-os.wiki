# Contribuindo

> 🌐 Esta página em: [English](Contributing) · **Português** · [Español](Contributing-es) · [Français](Contributing-fr) · [Deutsch](Contributing-de)

Como uma mudança chega ao eQuanticOS, da issue até o merge. As regras em si são a seção Workflow do
[CLAUDE.md](https://github.com/eQuantic/equantic-os/blob/main/CLAUDE.md) do repositório, o mesmo
texto do [AGENTS.md](https://github.com/eQuantic/equantic-os/blob/main/AGENTS.md); pessoas e agentes
seguem as mesmas, e ferramentas verificam a maioria delas.

## O quadro

O trabalho fica no [quadro do eQuanticOS](https://github.com/orgs/eQuantic/projects/18): épicos (The
desktop, Reference hardware, Releases, The toolchain, Engineering workflow) e, sob eles, features,
histórias, tarefas e bugs. Toda mudança começa por uma issue ali.

- **Pegar uma issue** é atribuí-la a você e movê-la para In progress. Uma que já está In progress é
  de alguém; uma com o rótulo `good first issue` é reservada para uma primeira contribuição.
- **Criar uma issue** é feito com `scripts/new-issue.py`, que a cria inteira ou não a cria: o seu
  tipo, o épico ou a feature a que pertence e os seus pontos (1, 2, 3, 5, 8 ou 13; o que é maior é
  dividido), ou a prioridade de um épico. Ele coloca a issue no quadro e a lê de volta.

```bash
python3 scripts/new-issue.py --type Task --parent 22 --points 3 --title 'What it delivers' --body-file body.md
```

- **O status acompanha o trabalho:** In progress quando a branch começa, In review quando o pull
  request abre, Done quando é mesclado. `python3 scripts/roadmap.py` informa as datas do quadro e a
  previsão do que falta.

## Branches e commits

- **Uma branch por mudança**, `<type>/<slug>`, em um worktree só seu: `feat/clients-draw-with-egl`,
  `fix/the-initrd-finds-its-partitions`. Os tipos são `feat`, `fix`, `chore`, `refactor`, `docs`,
  `test`, `ci`, `perf` e `build`. Nada vai direto para a `main`.
- **Commits** em inglês, `emoji type: description`: ✨ feat · 🐛 fix · 📝 docs · ♻️ refactor ·
  ✅ test · 🔧 chore · 👷 ci · ⚡ perf · 📦 build · 💄 style.
- **Nenhuma atribuição de ferramenta** em um commit ou em um pull request: nada de coautoria para um
  assistente, nenhum link de sessão, nenhuma linha "generated with". O CI lê cada mensagem de commit
  e falha se achar uma.

## Pull requests

1. **Prove.** Toda imagem que a mudança pode alcançar passa em `./eqos test <image>` na branch
   ([Testes](Testing-pt-BR)). A Proof do pull request nomeia as imagens e o que elas imprimiram.
2. **Revise você mesmo e depois abra.** O título vira o assunto do commit de squash, e o corpo segue
   o template e diz `Closes #N`.
3. **O Copilot revisa**, no máximo três rodadas: um defeito é corrigido e provado e ganha outra
   rodada; um nit é corrigido ou registrado; um apontamento errado é respondido com o que o mostra.
   Quando o Copilot não consegue rodar, uma revisão secundária toma o lugar dele, na máquina do
   mantenedor.
4. **É mesclado por squash** quando o CI está verde e há aprovação. Os pull requests do próprio dono
   são aprovados por um workflow que confere que todo commit é do dono; o de quem contribui espera a
   revisão do dono.

O CI roda no GitHub Actions em todo pull request:

| Job | Verifica |
|---|---|
| `commit-messages` | nenhuma mensagem de commit traz atribuição ou restos de uma ferramenta |
| `workflow-section` | `CLAUDE.md` e `AGENTS.md` trazem a mesma seção Workflow |
| `openspec` | toda mudança e toda spec do OpenSpec valida em modo estrito |
| `forge` | o forge compila com as suas dependências fixadas |
| `roadmap` | a aritmética dos scripts do quadro |
| `scripts` | todo script shell é interpretado sem erro, e os hooks de sessão ainda discriminam |

Os boots ainda não rodam ali ([#24](https://github.com/eQuantic/equantic-os/issues/24)): até
rodarem, quem os executa é o autor.

## Especificações

Uma mudança que cria ou altera comportamento começa com uma proposta OpenSpec no mesmo pull request
(`/opsx:propose` no Claude Code), em `openspec/changes/`, e é arquivada antes do merge com
`openspec archive <change> --yes`, que grava os seus requisitos em `openspec/specs/`. Assim as specs
da `main` sempre correspondem ao código da `main`. Uma capacidade ganha a sua spec na primeira vez
que uma mudança a toca. A CLI é fixada por `tools/openspec/package-lock.json` e roda por
`scripts/openspec.sh`.

## Estado da arte

Antes de um design fixar um mecanismo, ele pergunta primeiro o que o projeto upstream já oferece
(systemd, Mesa, Smithay, as especificações do UAPI group) e usa isso, a menos que diga por que não.
Depois pergunta como o Fedora, a distribuição de referência, resolve o problema, e lê como Fedora,
Debian e Ubuntu, e os pares mais próximos do eQuanticOS naquela área, o construíram, na documentação
e no código-fonte. O [docs/PRIOR-ART.md](https://github.com/eQuantic/equantic-os/blob/main/docs/PRIOR-ART.md) lista todos área por área, com os arquivos a ler:

| Área | Os pares mais próximos |
|---|---|
| O build e a toolchain | Buildroot, Yocto, Arch, NixOS, Alpine |
| Boot, layout do disco, atualizações, confiança, primeiro boot | GNOME OS, Fedora Silverblue, CoreOS e bootc, ChromeOS, SteamOS, Ubuntu Core |
| Gráficos, o compositor e o shell, entrada, texto, sessões | GNOME Shell e Mutter, KWin, cosmic-comp, niri, wlroots e Sway; o macOS é a régua de qualidade |
| Rede | as escolhas das três distribuições, e o que os pares acima entregam |

O design, o `design.md` de uma mudança OpenSpec, abre com uma seção Prior art: o que cada um faz, por
quê, e o que o eQuanticOS faz melhor ou de outro jeito. Só a ideia é aproveitada, nunca o código: o
eQuanticOS é MIT e a maior parte do que essas distribuições entregam é GPL, então as flags de
configure que um `.spec` passa são um fato que podemos usar, enquanto um patch, um script ou um
arquivo de unit copiado traz outra licença.

## A wiki

A documentação acompanha a mudança. Uma página muda nos cinco idiomas, em um commit em uma branch do
repositório da wiki com exatamente o mesmo nome da branch do pull request, e essa branch é mesclada
na master da wiki quando o pull request é mesclado. A seção [Para quem contribui](Home-pt-BR#para-quem-contribui)
da Home diz como as páginas e as suas traduções são organizadas.

## Sessões

As sessões do Claude Code começam pelo `.claude/settings.json` do repositório: toda atribuição
desligada, e hooks que colocam a CLI fixada do OpenSpec no PATH, recusam uma branch com nome fora da
convenção e recusam uma issue criada de qualquer jeito que não seja `scripts/new-issue.py`. Em um
contêiner na nuvem, o hook de início também define a identidade git do dono e desliga a assinatura.

## Governança e segurança

O [GOVERNANCE.md](https://github.com/eQuantic/equantic-os/blob/main/GOVERNANCE.md) diz quem decide e
como. Uma vulnerabilidade é reportada em privado, como o
[SECURITY.md](https://github.com/eQuantic/equantic-os/blob/main/SECURITY.md) explica, nunca em uma
issue pública.
