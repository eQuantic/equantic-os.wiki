# Forge

> 🌐 Esta página em: [English](Forge) · **Português** · [Español](Forge-es) · [Français](Forge-fr) · [Deutsch](Forge-de)

O **forge** é a ferramenta de build do eQuanticOS, escrita em Rust, em `forge/`. Ele constrói receitas
em pacotes, monta pacotes em imagens, dá boot nas imagens no QEMU e julga o resultado. O `./eqos` o
compila e o executa dentro da [toolbox](Toolbox-pt-BR); esta página mostra como ele é feito por dentro.

## Módulos

| Arquivo | Faz |
|---|---|
| `main.rs` | a linha de comando: `list`, `build`, `image`, `run`, `test` |
| `recipe.rs` | carrega `recipes/*/recipe.toml`, verifica dependências, as ordena, calcula chaves de build |
| `build.rs` | constrói uma receita: fetch, sysroot, arquivos de toolchain, o script de build, a verificação do `/usr` mesclado, o pacote |
| `image.rs` | carrega `image.toml`, monta imagens initramfs e de disco, constrói releases de atualização |
| `boot.rs` | executa o QEMU: interativo, testes de boot único, cenários com o servidor de atualização |
| `display.rs` | executa os passos de tela por QMP: lê a tela de volta e verifica pixels, move o ponteiro, clica |
| `keys.rs` | chaves de assinatura de desenvolvimento, assinaturas de manifesto, a CA de teste |
| `util.rs` | pequenos auxiliares compartilhados: executar comandos, calcular hashes, descompactar |

## Onde ele funciona

O forge roda a partir da raiz do repositório (ou de `FORGE_ROOT`). Ele grava:

| Caminho | O quê |
|---|---|
| `out/sources/` | downloads, verificados uma vez |
| `out/pkgs/` | pacotes, `<name>-<key>.tar.zst` |
| `out/logs/` | o log do último build de cada receita |
| `out/images/` | imagens montadas, logs de boot, capturas de tela, releases de atualização |
| `out/keys/` | chaves ([Atualizações](Updates-pt-BR#chaves)) |
| `FORGE_WORK` | espaço de rascunho para builds e montagem de imagens; o `eqos` o aponta para um tmpfs |

Os pacotes são tarballs zstd em vez de pastas porque o volume do host pode não diferenciar maiúsculas
de minúsculas (o padrão do macOS), e os headers do kernel têm arquivos cujos nomes diferem apenas pela
caixa. Tudo o que precisa de nomes que diferenciam maiúsculas de minúsculas fica dentro do tmpfs ou
dentro de um tarball.

## Construindo uma receita

Para cada receita em ordem de dependência, a menos que o seu pacote já exista:

1. **Fetch.** Baixa a fonte uma vez para `out/sources/`, recusa-a a menos que o sha256 confira e a
   descompacta sem o diretório de nível superior (ou a copia, quando `unpack = false`). Uma fonte `local` é copiada do repositório.
2. **Sysroot.** Descompacta o pacote de cada dependência, recursivamente, em uma pasta de sysroot.
3. **Arquivos de toolchain.** Grava `toolchain.env` e `meson-cross.ini`, ambos apontando para os
   compiladores cruzados e o sysroot.
4. **Build.** Executa o script da receita sob `bash -e -u -o pipefail` com as
   [variáveis](Recipes-pt-BR#o-que-o-script-de-build-recebe), com toda a saída em `out/logs/<name>.log`.
   Em caso de falha, imprime as últimas 60 linhas.
5. **Verificação.** Recusa caminhos reservados (`bin`, `sbin`, `lib`, `lib64`, `usr/sbin`,
   `usr/lib64`) a menos que a receita seja `filesystem`: remove-os quando estão vazios, falha quando
   contêm algo.
6. **Empacotamento.** Faz tar e zstd do `DESTDIR` no pacote.

A chave é um sha256 dos arquivos da receita, das chaves das suas dependências e de `FORGE_ABI`
([Receitas](Recipes-pt-BR#a-chave-de-build)).

## Montando uma imagem

[Imagens](Images-pt-BR#como-uma-imagem-é-montada) e [Layout de disco](DiskLayout-pt-BR#como-o-disco-é-construído)
descrevem os passos. Três detalhes importam ao alterá-los:

- Uma imagem de disco recusa definições do repart com `Type=usr` ou `Type=root` simples, que
  significariam a arquitetura da máquina de build.
- O `systemd-repart` roda com `TMPDIR` no tmpfs de trabalho; por padrão, ele gravaria os seus arquivos
  temporários na própria camada do contêiner.
- Os scripts de shell (`#!/bin/sh`) de cada overlay são verificados com `sh -n` antes de serem
  copiados, então um script que não faz parse derruba a imagem, e não o boot.

## Dando boot e julgando

O `boot.rs` monta uma linha de comando do QEMU para todos os usos: q35, `-cpu max`, 1 GiB, duas CPUs,
`-nographic` com o console serial no stdio. Uma imagem de disco acrescenta o código do OVMF e uma cópia
do seu armazenamento de variáveis, o disco como virtio, strings SMBIOS para credenciais e linha de
comando extra, e `-snapshot` para testes. Um teste com passos de tela acrescenta virtio-gpu, `-vga none`, um tablet e
teclado virtio, e um socket QMP.

O `watch` lê stdout e stderr linha por linha, grava cada uma no log, falha na hora diante de um texto
de `fail`, avança pelos passos esperados em ordem, executa cada passo de tela quando a sua linha aparece
e exige que o QEMU saia de forma limpa depois do último passo, com todos os passos de tela feitos. Um
timeout nomeia o passo que estava sendo esperado.

Para cenários, o forge primeiro constrói cada release (um `/usr` erofs com os overlays da release e a
sua UKI), grava o `SHA256SUMS`, o assina com a chave do cenário, opcionalmente corrompe cada imagem de
`/usr` e serve a pasta por HTTPS a partir de um pequeno servidor Python na porta 8443 durante o
cenário.

## Chaves

O `keys.rs` cria chaves no primeiro uso e guarda as suas metades secretas em `out/keys/` com modo 0600.
O gpg roda com um home no tmpfs de trabalho, criado de novo a partir da chave exportada a cada vez, de
modo que nenhum socket de agente nem chaveiro permaneça no disco do host. Ele assina com chaves
ed25519 e exporta chaveiros públicos para as imagens. A CA de teste e o certificado do servidor são
P-256, criados com o openssl, com o certificado válido para o IP `10.0.2.2`.
