# Layout de disco

> 🌐 Esta página em: [English](DiskLayout) · **Português** · [Español](DiskLayout-es) · [Français](DiskLayout-fr) · [Deutsch](DiskLayout-de)

`./eqos image disk` grava `out/images/disk/disk.raw`, um disco GPT que dá boot como um SO de sistema
selado: o SO é uma única imagem somente leitura, e os dados da própria máquina ficam separados dela.

| Partição | Tipo GPT | Sistema de arquivos | Tamanho | Contém |
|---|---|---|---|---|
| ESP (`ESP`) | `esp` | vfat | 512M | systemd-boot e uma UKI por versão instalada |
| slot usr A (`equanticos_<version>`) | `usr-x86-64` | erofs, somente leitura | 1G | `/usr`: o SO inteiro |
| slot usr B (`_empty`) | `usr-x86-64` | ainda nenhum | 1G | onde a próxima versão será gravada |
| raiz (`equanticos-root`) | `root-x86-64` | ext4 | 512M | `/etc`, `/var`, `/home` |

## Por que /usr é uma partição

Tudo o que o SO entrega está em `/usr`: programas, bibliotecas, units, configuração padrão, o bundle
de CAs, a chave que assina as atualizações. Fazer dele um sistema de arquivos separado, somente
leitura e comprimido traz:

- **Uma versão é um arquivo.** Uma release é a imagem de `/usr` mais a sua UKI, gravada inteira e
  verificada inteira. Não há estado de gerenciador de pacotes para divergir.
- **Nada muda o SO pelas costas dele.** O erofs é somente leitura por projeto; um sistema em execução
  não pode modificar a imagem a partir da qual deu boot.
- **Duas versões lado a lado.** Com dois slots, uma nova versão é gravada no que não está rodando e
  dar boot nela é uma escolha feita no boot loader. A antiga continua inicializável até que a nova
  tenha se provado ([Atualizações](Updates-pt-BR)).

A partição raiz guarda apenas o que é da própria máquina: `/etc` para a configuração local sobre os
padrões em `/usr`, `/var` para estado, `/home` para os arquivos das pessoas. Uma atualização nunca
grava ali.

## Como o disco é construído

As partições são definidas em `images/disk/repart.d/` e gravadas pelo **systemd-repart**, offline,
sem root nem dispositivos loop:

```ini
# /usr slot A: the version this image ships, read-only.
[Partition]
Type=usr-x86-64
Label=equanticos_@VERSION@
Format=erofs
CopyFiles=/usr:/
ReadOnly=yes
SizeMinBytes=1G
SizeMaxBytes=1G
```

O forge preenche `@VERSION@` com a versão da imagem (`[disk] version` no `image.toml`). O tipo precisa
nomear a arquitetura: um `Type=usr` simples significa a da máquina de build (arm64 em um host Apple
Silicon), e o forge o recusa.

Antes de o repart rodar, o forge monta uma versão do SO:

1. Descompacta os pacotes e overlays em uma árvore, acrescenta `IMAGE_ID` e `IMAGE_VERSION` ao
   `os-release` e coloca a metade pública da chave de release em `/usr/lib/systemd/import-pubring.pgp`.
2. Move o `/usr` para fora da árvore: ele vira o slot A. O resto vira a partição raiz, com pontos de
   montagem `/usr` e `/efi` vazios.
3. Constrói o initrd a partir de `[disk] initrd_packages` e `images/disk/initrd-overlay/`.
4. Preenche a ESP: o systemd-boot como `EFI/BOOT/BOOTX64.EFI`, `images/disk/esp/` (a configuração do
   loader) e a UKI construída pelo `ukify` do nosso systemd.

A ESP tem 512M porque um sistema de arquivos FAT32 precisa de clusters suficientes para o firmware
lê-lo; com 256M ela saiu pequena demais e o OVMF a ignorou.

## Dando boot nele

```bash
./eqos test disk
```

```bash
./eqos run disk
```

Um boot de teste usa `-snapshot`: o disco continua como foi construído. O `run` dá boot de verdade, e
o que muda (a partição raiz, uma segunda versão no slot B, contadores de boot) permanece.
