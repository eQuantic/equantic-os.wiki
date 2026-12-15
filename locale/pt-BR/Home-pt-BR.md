# Wiki de Documentação do eQuanticOS

> 🌐 Esta página em: [English](Home) · **Português** · [Español](Home-es) · [Français](Home-fr) · [Deutsch](Home-de)

O **eQuanticOS** é uma distribuição Linux construída a partir do código-fonte, com o objetivo de
atingir qualidade no nível do macOS em um conjunto pequeno de hardware de referência. Todo
componente, do kernel e da biblioteca C até o agente de atualização e a pilha de vídeo, é construído
aqui a partir de uma fonte fixada e verificada, por uma ferramenta de build própria,
o [forge](Forge-pt-BR), escrita em Rust.

O sistema é feito para ser **selado** e **atualizado de forma atômica**:

- O `/usr`, o SO inteiro, é uma imagem erofs somente leitura em uma partição própria. Há duas
  partições assim, A e B: uma nova versão é gravada na que não está rodando, e trocar de versão é
  dar boot em outra imagem de kernel.
- As atualizações chegam por HTTPS com um manifesto assinado. Uma versão que não dá boot limpo três
  vezes é abandonada, e a máquina volta sozinha para a anterior.
- Toda mudança é provada por um **boot**: o forge dá boot na imagem no QEMU e só passa quando a
  própria imagem informa, no console serial, que chegou ao estado esperado. Uma tela é provada
  lendo de volta os seus pixels.

Tudo isso é construído em um laptop, só com Docker:

```bash
./eqos test disk
```

Esse comando constrói todos os componentes de que a imagem `disk` precisa, monta um disco GPT
inicializável, dá boot nele por firmware UEFI e então executa os seus cenários de atualização:
instalação, rollback, uma assinatura forjada e um download adulterado.

## Por onde começar

Leia estas páginas em ordem na primeira vez. Cada uma se apoia na anterior:

1. [Primeiros passos](GettingStarted-pt-BR): do que você precisa, o primeiro build e o primeiro boot.
2. [Tutorial](Tutorial-pt-BR): adicione um componente, coloque-o em uma imagem e prove-o com um boot.
3. [Receitas](Recipes-pt-BR): como um componente é construído.
4. [Imagens](Images-pt-BR): como os componentes viram um sistema inicializável.
5. [Testes](Testing-pt-BR): o que um boot de teste verifica e como escrever um.
6. [Processo de boot](BootProcess-pt-BR): o que acontece do firmware até um sistema em execução.
7. [Layout de disco](DiskLayout-pt-BR): as partições e por que o `/usr` tem duas.
8. [Atualizações e rollback](Updates-pt-BR): como uma nova versão chega e como uma ruim vai embora.

A barra lateral mantém essa ordem e depois traz as seções para abrir quando precisar: **O sistema em
execução** (rede, confiança e gráficos), **Como funciona** (a arquitetura, o forge e o contêiner de
build), **Referência** (todos os comandos e todos os pacotes) e **Projeto** (o que cada marco
trouxe, o que vem a seguir e como contribuir).

## Status

O eQuanticOS hoje dá boot, atualiza e faz rollback no QEMU, e tem o seu próprio compositor Wayland,
que mostra as janelas dos seus clientes em molduras próprias, com cantos arredondados e sombras, cujas
barras de título as movem, fecham, maximizam e restauram e cujas bordas as redimensionam,
acompanha o ponteiro e desenha com OpenGL ES pelo llvmpipe do Mesa; os clientes
desenham com EGL ou entregam dma-bufs, e ele desenha texto em Inter e uma barra superior com o app
ativo e o relógio. Ele roda em uma sessão do logind, no barramento do sistema que toda imagem com
systemd agora tem. Ainda não tem um desktop que
as pessoas usariam: o resto do shell vem a seguir. O [Changelog](Changelog-pt-BR) lista o que cada marco
trouxe, e o [Roadmap](Roadmap-pt-BR) o que vem a seguir, incluindo o primeiro hardware de referência.

## Regras que o projeto mantém

Elas vêm do `CLAUDE.md` do repositório, e todas as páginas daqui as pressupõem:

- **A prova é um boot.** Uma mudança em uma receita, em uma imagem ou no forge está concluída quando `./eqos test
  <image>` passa, não quando compila.
- **Falhe de forma explícita.** Depois de uma etapa de build que pode descartar algo em silêncio,
  uma receita verifica isso e faz o build falhar.
- **Toda fonte é fixada por sha256**, tirado do checksum assinado ou publicado pelo próprio projeto.
  Quando não há nenhum, a página diz como a fonte foi verificada (veja [Pacotes](Packages-pt-BR)).
- **Somente a receita `filesystem`** grava `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr/sbin` ou
  `/usr/lib64`: com um `/usr` mesclado, eles são symlinks.
- **Material de chaves nunca é commitado nem impresso.**

## Para quem contribui

A wiki acompanha a branch principal de
[eQuantic/equantic-os](https://github.com/eQuantic/equantic-os). Uma mudança que quem constrói ou
usa o SO notaria atualiza a página que a descreve no mesmo pull request, em uma branch desta wiki
com exatamente o mesmo nome da branch do pull request, mesclada na master quando o pull request é
mesclado; um marco adiciona a sua entrada ao [Changelog](Changelog-pt-BR).
[Contribuindo](Contributing-pt-BR) conta o caminho inteiro de uma mudança, da issue no quadro até o
merge.

As páginas são escritas primeiro em inglês. Cada tradução fica em `locale/<idioma>/` como
`<Página>-<idioma>.md`, com os mesmos títulos na mesma ordem, e toda página começa com a linha de
idiomas acima.
