# Atualizações e rollback

> 🌐 Esta página em: [English](Updates) · **Português** · [Español](Updates-es) · [Français](Updates-fr) · [Deutsch](Updates-de)

O eQuanticOS atualiza o SO inteiro de uma vez. Uma nova versão é gravada ao lado da que está rodando,
recebe boot e só é mantida se der boot limpo. Se não der, a máquina volta sozinha para a versão
anterior, sem ninguém no teclado.

## Uma release

Uma release são dois arquivos de uma versão, servidos por HTTPS ao lado de um manifesto assinado:

| Arquivo | O quê |
|---|---|
| `equanticos_<version>.usr-x86-64.raw` | a imagem erofs de `/usr` |
| `equanticos_<version>.efi` | a UKI que dá boot nela |
| `SHA256SUMS` | o sha256 de todos os arquivos da pasta |
| `SHA256SUMS.gpg` | uma assinatura OpenPGP destacada do `SHA256SUMS` |

O local de produção é `https://updates.equantic.tech/os/x86-64/`.

## Instalando uma versão

O **systemd-sysupdate** faz o trabalho, guiado por dois arquivos de transferência em
`/usr/lib/sysupdate.d/`:

- `10-usr.transfer` grava a imagem de `/usr` em uma partição usr: a rotulada `_empty`, ou a versão
  mais antiga, **nunca** a que está rodando (`ProtectVersion=%A`).
- `20-uki.transfer` grava a UKI em `EFI/Linux/` na ESP, como `equanticos_<version>+3-0.efi`: três
  tentativas restantes, nenhuma gasta. Ele mantém duas UKIs, esta versão e a anterior.

Ambos têm `Verify=yes`. Antes de baixar qualquer outra coisa, o sysupdate busca o `SHA256SUMS` e a sua
assinatura e verifica a assinatura com o gpg contra `/usr/lib/systemd/import-pubring.pgp`, as chaves
da versão que está rodando. Depois, todo arquivo que ele baixa precisa conferir com o manifesto. Uma
assinatura inválida o interrompe antes de qualquer imagem ser buscada; um arquivo que não confere o
interrompe antes de a UKI ser gravada, de modo que nada dará boot no `/usr` parcial.

Enquanto uma partição está sendo gravada, o seu tipo GPT é um tipo "parcial" derivado que nada monta.
Um download que falha a deixa assim, e a próxima execução a recupera.

## Contagem de boots

Uma nova versão chega com três tentativas no nome do arquivo da sua UKI. A partir daí, o boot loader e
duas units decidem o seu destino:

1. O systemd-boot dá boot na entrada mais nova com tentativas restantes e gasta uma renomeando o
   arquivo (`+3-0` vira `+2-1`).
2. O `boot-complete.target` só é alcançado quando o `equanticos-health-check.service` tem sucesso:
   nenhuma unit falhou. (O próprio `systemd-boot-check-no-failures` do systemd pergunta por D-Bus,
   que a imagem ainda não tem.)
3. Quando é alcançado, o `systemd-bless-boot` remove o contador (`equanticos_0.2.efi`): a versão é
   mantida em definitivo.
4. Uma versão cujos boots nunca se completam fica sem tentativas (`equanticos_0.2+0-3.efi`), e o
   systemd-boot a ordena atrás da versão anterior, que dá boot de novo.

A UKI é instalada com permissão de escrita (`Mode=0644`) de propósito: o systemd-boot não conta
tentativas em um arquivo somente leitura.

## Nada roda sem ser pedido

O systemd traz timers que verificam atualizações e reiniciam para instalá-las. Nenhuma imagem os
habilita: toda unit fica desabilitada a menos que um preset a nomeie ([Imagens](Images-pt-BR#presets)).
Quando as atualizações rodam, e como uma pessoa é consultada, serão parte do desktop.

## Chaves

A assinatura do manifesto é a raiz de confiança das atualizações. O forge guarda as chaves que cria em
`out/keys/`, que nunca é commitado:

| Arquivo | Função |
|---|---|
| `release.secret.pgp` | assina os manifestos de release; a sua metade pública vira o `import-pubring.pgp` de toda imagem |
| `untrusted.secret.pgp` | uma chave em que nenhuma imagem confia, para o cenário `untrusted-signature` |
| `tls/` | a CA de teste e o certificado do servidor de atualização de teste (para `10.0.2.2`) |

`release.secret.pgp` é uma **chave de desenvolvimento**, criada no primeiro build na máquina da pessoa
desenvolvedora. Uma release destinada a outras pessoas precisa ser assinada com uma chave mantida fora
das máquinas de desenvolvimento (nos segredos do pipeline de release, por exemplo), e entregar a metade
pública dessa chave no lugar.

Os homes do gpg que o forge usa ficam no tmpfs de build, nunca no disco do host: o gpg-agent precisa de
um socket, e nada da chave deve ficar ali.

## Os cenários

Os `[[scenario]]` da imagem `disk` testam tudo o que foi dito acima. Cada um é uma execução do QEMU em
que o guest reinicia a si mesmo, com um servidor HTTPS na toolbox servindo as releases que o forge
construiu para ele. O guest enxerga o servidor como `10.0.2.2` e descobre a sua URL e a CA de teste por
credenciais do systemd via SMBIOS, de modo que a imagem sob teste é a imagem que será entregue: nada
nela aponta para o servidor de teste.

| Cenário | Prova |
|---|---|
| `update` | a 0.1 instala a 0.2, dá boot nela, e a 0.2 é abençoada (blessed) |
| `rollback` | uma 0.2 com uma unit que sempre falha é abandonada após três boots, e a 0.1 volta |
| `untrusted-signature` | um manifesto assinado por uma chave em que a imagem não confia é recusado antes de qualquer download; o slot B continua `_empty` |
| `corrupt-download` | uma imagem de `/usr` alterada depois da assinatura falha no checksum; nenhuma UKI é gravada, e o slot B mantém o tipo parcial |

```toml
[[scenario]]
name = "untrusted-signature"
releases = [{ version = "0.2" }]
signing_key = "untrusted"
steps = [
    "state=running usr=erofs:equanticos_0.1",
    "EQUANTICOS_UPDATE_REFUSED stage=check running=0.1 ukis=equanticos_0.1.efi slots=_empty equanticos_0.1",
]
fail = ["EQUANTICOS_UPDATE installed", "EQUANTICOS_BOOT_FAIL", "Kernel panic"]
timeout_secs = 900
```

| Campo | Significado |
|---|---|
| `releases` | versões que o forge constrói e serve; cada uma pode adicionar `overlays` (a release do rollback adiciona uma unit que sempre falha) |
| `signing_key` | `release` (o padrão, confiável) ou qualquer outro nome, uma chave que a imagem nunca viu |
| `corrupt` | altera um byte no meio de cada imagem de `/usr` depois da assinatura |
| `steps` | textos que precisam chegar ao console nesta ordem, ao longo de todos os boots |
| `fail` | qualquer um destes encerra o cenário na hora |

Em um boot de cenário, o `boot-check` passa o controle para `/usr/lib/equanticos/scenario-step`, que
instala a CA de teste, aponta o sysupdate para o servidor de teste, o executa e relata o que aconteceu
em uma linha:
`EQUANTICOS_UPDATE installed=<version>`, `EQUANTICOS_UPDATE_REFUSED stage=<check|install> ...` com as
UKIs e os slots que ele enxerga, ou `EQUANTICOS_ROLLBACK_OK` quando o systemd-boot já voltou.
