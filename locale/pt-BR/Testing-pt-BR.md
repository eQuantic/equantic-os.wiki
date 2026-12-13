# Testes

> 🌐 Esta página em: [English](Testing) · **Português** · [Español](Testing-es) · [Français](Testing-fr) · [Deutsch](Testing-de)

**A prova é um boot.** Uma mudança em uma receita, em uma imagem ou no forge está concluída quando
`./eqos test <image>` passa, não quando compila. Um teste dá boot na imagem no QEMU, sem interface
gráfica, e lê o seu console serial linha por linha. Ele só passa quando a própria imagem imprime o
seu marcador de sucesso e depois se desliga.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` executa um teste de uma imagem: `boot` para o teste de boot único, ou o nome de um cenário.

## O teste de boot único

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Campo | Significado |
|---|---|
| `pass` | o boot só passa quando este texto chega ao console |
| `fail` | qualquer um destes no console faz o boot falhar na hora |
| `timeout_secs` | quanto esperar por `pass` |
| `cmdline` | acrescentado à linha de comando do kernel nos boots de teste |
| `[test.display]` | verifica o que a imagem desenha na sua tela ([abaixo](#verificando-a-tela)) |

Depois de `pass`, o QEMU precisa sair de forma limpa: a imagem se desliga sozinha. Um teste que
atinge o seu marcador mas deixa o QEMU rodando, ou sai com um erro, falha. Toda linha do console é
gravada em `out/images/<image>/boot.log`.

Uma imagem de disco dá boot com `-snapshot`, para que o disco continue como foi construído, e recebe
a linha de comando extra por SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), porque a sua linha de
comando está selada dentro da UKI.

## boot-check

`equanticos.test=1` na linha de comando é o que transforma um boot em um boot de teste. Nas imagens
com systemd, o `equanticos-boot-check.service` executa `/usr/lib/equanticos/boot-check` quando o
boot termina. Ele espera por `systemctl is-system-running --wait`, coleta fatos, imprime uma linha e,
em um boot de teste, desliga a máquina:

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot net=10.0.2.15/24
```

ou, quando o estado não é `running` ou algum fato está errado:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

seguida de cada unit que falhou e das últimas linhas do seu journal, para que uma falha possa ser
corrigida sem rodar de novo.

O que ele verifica depende de arquivos que o overlay da imagem coloca em `/etc/equanticos/`:

| Arquivo | Verifica |
|---|---|
| `expect-disk` | `/usr` é erofs, montado a partir de um slot usr; `/` é ext4; o systemd-boot deu boot nele (a sua variável EFI `LoaderInfo`) |
| `expect-network` | o DHCP deu um endereço IPv4 em até 30 segundos |
| `expect-display` | o `kms-probe` definiu um modo e desenhou ([Gráficos](Graphics-pt-BR)) |

Um novo tipo de fato segue o mesmo caminho: um arquivo que diz que a imagem o espera, uma verificação
no `boot-check` e uma palavra em `problems` quando falha.

## Verificando a tela

Uma linha de console dizendo "eu desenhei" não prova nada sobre a tela. `[test.display]` lê a tela
de volta a partir do dispositivo de vídeo do QEMU e verifica os seus pixels:

```toml
[test.display]
after = "EQUANTICOS_KMS_OK"
pixels = [
    { at = [0.25, 0.25], rgb = "#e0352b" },
    { at = [0.75, 0.25], rgb = "#2bb24c" },
    { at = [0.25, 0.75], rgb = "#1e5eff" },
    { at = [0.75, 0.75], rgb = "#f5f5f7" },
]
```

Com ele, o QEMU dá boot com um vídeo virtio-gpu (e sem o VGA padrão, que de outro modo seria a tela
lida) e um socket QMP. Quando `after` chega ao console, o forge tira um `screendump`, e o teste falha
a menos que cada pixel esteja dentro de `tolerance` (8 por padrão) da sua cor em todos os canais. As
posições são frações da tela, então a verificação vale seja qual for o modo que o guest escolheu. Ele
tenta de novo por alguns segundos, já que o host pode mostrar um quadro atrasado, e o teste também
falha se `after` nunca chegou. A captura de tela fica em `out/images/<image>/screen.ppm`.

## Cenários

Uma imagem de disco também pode ter `[[scenario]]`s: vários boots em uma execução do QEMU, com o guest
reiniciando a si mesmo, cada cenário com `steps` ordenados que precisam todos chegar ao console em
ordem. Eles testam atualizações e rollbacks, e [Atualizações e rollback](Updates-pt-BR#os-cenários) os descreve.

## Quando um teste falha

O forge imprime a linha que o fez falhar, ou o passo que esperava quando deu timeout, e o caminho do
log. Ler o log de baixo para cima costuma bastar: o `boot-check` imprime as units que falharam com as
suas próprias palavras.
