# Comandos

> 🌐 Esta página em: [English](Commands) · **Português** · [Español](Commands-es) · [Français](Commands-fr) · [Deutsch](Commands-de)

Todo comando passa pelo `./eqos`, a partir da raiz do repositório. Ele executa o forge dentro da
[toolbox](Toolbox-pt-BR) com os mesmos argumentos.

## list

```bash
./eqos list
```

Toda receita com a sua versão, e `built` quando o pacote para a sua chave atual existe.

## build

```bash
./eqos build <recipe>...
```

Constrói as receitas e tudo de que elas dependem, em ordem de dependência. Uma receita cujo pacote
existe para a sua chave atual diz `cached` e é ignorada. Uma falha imprime as últimas 60 linhas do log;
o log inteiro está em `out/logs/<recipe>.log`.

## image

```bash
./eqos image <image>
```

Constrói todos os pacotes de que a imagem precisa e a monta em `out/images/<image>/`: `vmlinuz` e
`initramfs.cpio.gz`, ou `disk.raw` para uma imagem de disco.

## run

```bash
./eqos run <image>
```

```bash
./eqos run <image> --display
```

Monta a imagem e dá boot nela com o console serial no seu terminal. Fora de um boot de teste, as imagens
com systemd dão um shell root ali. `Ctrl-A X` encerra o QEMU. Uma imagem de disco dá boot de verdade:
o que muda no disco e nas variáveis do firmware permanece.

Com `--display`, a imagem também ganha uma tela, um teclado e um tablet (virtio-gpu, um teclado
virtio e um tablet virtio), e o QEMU serve a tela por VNC. Antes do boot, o forge imprime o endereço
e uma senha criada para este boot:

```text
  screen  vnc://localhost:5901  password k7mq2xae
          macOS: open 'vnc://:k7mq2xae@localhost:5901'
          later, from another terminal: ./eqos screen
```

Em um Mac, a linha `open` abre a tela no Compartilhamento de Tela; qualquer visualizador VNC serve. O
`./eqos` publica a porta apenas no `127.0.0.1` do host, e só para `run --display`
([Toolbox](Toolbox-pt-BR#como-o-eqos-a-executa)). O console continua no terminal, e `Ctrl-A X` ainda
encerra o QEMU.

## screen

```bash
./eqos screen
```

```bash
./eqos screen --url
```

Abre a tela do boot que o `run --display` está servindo, a partir de outro terminal, depois que o log
do boot fez rolar para fora de vista o endereço que o forge imprimiu. Ele roda só no host: encontra o
contêiner da toolbox que publica a `EQOS_VNC_PORT`, lê ali a senha do boot e abre
`vnc://:<password>@localhost:<port>` no Compartilhamento de Tela. Com `--url`, ou em um host sem o
`open` do macOS, ele imprime o endereço em vez disso. Sem um boot desses rodando, ele avisa e sai com
status 1.

## test

```bash
./eqos test <image>
```

```bash
./eqos test <image> --only <boot|scenario>
```

Monta a imagem, dá boot nela sem interface gráfica e só passa quando ela imprime o seu marcador de
sucesso e se desliga; depois executa cada um dos seus cenários. `--only boot` executa o teste de boot
único, `--only <name>` um cenário. Logs e capturas de tela vão para `out/images/<image>/`
([Testes](Testing-pt-BR)).

## Ambiente

| Variável | Padrão | Significado |
|---|---|---|
| `EQOS_WORK_SIZE` | `12g` | o tamanho do tmpfs de build |
| `EQOS_VNC_PORT` | `5901` | a porta do host para a tela de `run --display`, em `127.0.0.1` |
| `FORGE_UPDATE_GOLDENS` | não definida | `1` escreve a imagem de referência de cada passo de tela a partir da tela, em vez de comparar ([Testes](Testing-pt-BR#verificando-a-tela)) |

Em um git worktree, o `./eqos` constrói no `out/` do checkout principal: os downloads, as chaves e os
pacotes, que são guardados pelas suas chaves de build, então um worktree reaproveita tudo o que já foi
construído. Dois worktrees testando a mesma imagem ao mesmo tempo compartilham o seu
`out/images/<image>`.
