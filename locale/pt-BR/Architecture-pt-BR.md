# Visão geral da arquitetura

> 🌐 Esta página em: [English](Architecture) · **Português** · [Español](Architecture-es) · [Français](Architecture-fr) · [Deutsch](Architecture-de)

## A ideia

O eQuanticOS busca a qualidade que as pessoas esperam do macOS em um hardware que elas já têm. Duas
escolhas decorrem desse objetivo, e a maior parte desta wiki trata delas:

- **Uma base própria, construída a partir do código-fonte.** Todo componente é construído aqui a
  partir de uma fonte fixada e verificada, com as opções escolhidas para este sistema, e nada herdado
  das decisões de outra distribuição. Quando algo se comporta mal, a causa está neste repositório.
- **Um sistema selado, atualizado por inteiro.** O SO é uma única imagem somente leitura que é
  substituída, nunca remendada no lugar. Uma máquina roda uma versão que foi construída e testada como
  um todo, e sempre pode voltar para a anterior.

O trabalho começa em notebooks e PCs comuns (AMD primeiro), para validar a ideia, e se estreita para
um conjunto pequeno de hardware de referência, que é como o nível de qualidade se torna alcançável.

## As peças

```
recipes/   ──forge build──▶  out/pkgs/*.tar.zst  ──forge image──▶  out/images/<image>/
  one folder                    one package per                    initramfs, or a GPT
  per component                 recipe and key                     disk with A/B /usr
                                                                         │
                                                                   forge test
                                                                         ▼
                                                          QEMU boot: serial markers,
                                                          screenshots, update scenarios
```

| Parte | Onde | Página |
|---|---|---|
| **Receitas**: como cada componente é construído | `recipes/<name>/` | [Receitas](Recipes-pt-BR) |
| **Imagens**: quais pacotes formam um sistema, e os seus arquivos por cima | `images/<name>/` | [Imagens](Images-pt-BR) |
| **forge**: constrói receitas, monta imagens, dá boot nelas e as testa | `forge/` (Rust) | [Forge](Forge-pt-BR) |
| **A toolbox**: o contêiner em que todo build roda | `toolbox/Containerfile` | [Toolbox](Toolbox-pt-BR) |
| **`eqos`**: executa o forge na toolbox a partir do host | `eqos` | [Comandos](Commands-pt-BR) |

## O sistema que ele constrói

| Camada | Componente | Página |
|---|---|---|
| Do firmware ao kernel | UEFI, systemd-boot, uma UKI por versão | [Processo de boot](BootProcess-pt-BR) |
| Armazenamento | GPT: ESP, dois slots `/usr` erofs, raiz ext4 | [Layout de disco](DiskLayout-pt-BR) |
| Kernel | Linux 7.3, nossa configuração sobre o defconfig x86_64 | [Pacotes](Packages-pt-BR) |
| Biblioteca C | glibc 2.44 | [Pacotes](Packages-pt-BR) |
| Init e serviços | systemd 262 | [Processo de boot](BootProcess-pt-BR) |
| Atualizações | systemd-sysupdate, manifestos assinados, contagem de boots | [Atualizações e rollback](Updates-pt-BR) |
| Rede | systemd-networkd, systemd-resolved, curl e OpenSSL | [Rede e confiança](NetworkAndTrust-pt-BR) |
| Vídeo e entrada | KMS, Mesa (GBM, EGL, OpenGL ES), libinput, xkbcommon, libseat pelo logind; `eqos-compositor`, nosso, em Rust, em uma sessão do logind | [Gráficos](Graphics-pt-BR) |

## Princípios

**A prova é um boot.** Compilar prova pouco sobre um SO. Toda imagem tem um teste que dá boot nela e
passa apenas com o que a imagem relata sobre si mesma: que o systemd chegou a `running` sem nenhuma
unit com falha, que `/usr` é o slot erofs que deveria ser, que a tela mostra o que foi desenhado. Uma
mudança está concluída quando o teste da sua imagem passa.

**Falhe de forma explícita.** Os defeitos que mais custam são os que compilam sem problemas: uma opção
que o Kconfig descartou, um recurso que o configure desabilitou porque não encontrou uma biblioteca, um
binário linkado contra as bibliotecas da máquina de build. As receitas os verificam no fim do build, e
os testes verificam fatos, não códigos de saída.

**Fontes verificadas.** Toda fonte é fixada por sha256, e a receita diz de onde veio esse checksum: um
checksum assinado ou publicado, uma tag assinada ou dois mirrors que concordam.

**Compilado de forma cruzada, nunca emulado.** Os builds rodam nativamente na arquitetura do host e
compilam de forma cruzada para x86_64. Um build nunca executa um binário do alvo, o que o mantém rápido
em um laptop arm64 e honesto sobre o que é construído para onde.

**Próprio onde importa.** Onde uma camada define como o sistema é sentido (o compositor, o shell, o
onboarding), ela é nossa. Onde uma camada é infraestrutura bem feita em outro lugar (o kernel, o
systemd, o libinput), nós a construímos a partir do código-fonte e a configuramos, sem fazer fork dela.

## Estágio 0

Duas coisas ainda vêm da toolbox em vez de vir de receitas:

- **O compilador.** O GCC cruzado é o do Debian, e o `gcc-runtime` copia o seu `libgcc_s` e o
  `libstdc++` para a imagem em vez de construí-los.
- **As ferramentas de imagem.** systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat e systemd-sysusers
  gravam sistemas de arquivos na máquina de build. Nenhuma delas vai na imagem.

Ambas estão no [Roadmap](Roadmap-pt-BR): a toolchain será construída a partir do código-fonte como todo
o resto.
