# Roadmap do projeto

> 🌐 Esta página em: [English](Roadmap) · **Português** · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

O que está **adiante**. O que o sistema já faz está documentado nas outras páginas, e o que cada marco
trouxe está no [Changelog](Changelog-pt-BR).

## Agora: o desktop

- **Texto para os clientes**: FreeType, HarfBuzz e fontconfig, com o primeiro toolkit de clientes, e
  a JetBrains Mono com o primeiro texto monoespaçado.
- **O shell**: o resto do design system eQuantic Glass no compositor, depois das molduras das
  janelas, da barra superior, dos cantos e sombras das janelas, do redimensionamento pelas bordas,
  do dock, e do snapping nas bordas da tela com bordas magnéticas, snap assist e bordas
  compartilhadas, do vidro com o seu tom adaptativo, e do menu da janela: os outros efeitos do vidro,
  HiDPI (escalas 2x e fracionárias), a tela cheia e o teclado do menu da janela, o menu do sistema,
  os menus dos apps e os ícones de status, os apps fixados e os ícones dos apps no dock, o launcher e
  as notificações.
- **Onboarding**: a experiência do primeiro boot no lugar do `systemd-firstboot`.
- **Um login**: `agetty` e um login de verdade, no lugar do shell de desenvolvimento no console.

## Hardware

- **Hardware de referência**: notebooks e PCs comuns primeiro, AMD primeiro, para validar a ideia; depois
  uma lista pequena e fixa sobre a qual a qualidade é prometida.
- **GPU real, Wi-Fi, áudio e gerenciamento de energia**: amdgpu com o seu firmware e o radeonsi do Mesa, depois o resto,
  cada um com um teste no hardware que suporta.
- **Instalação em disco**: de uma imagem live para um disco interno, e crescimento da partição raiz no
  primeiro boot com o systemd-repart.

## Releases

- **Uma chave de release mantida fora das máquinas de desenvolvimento**, assinando no pipeline de
  release; as imagens entregam a sua metade pública no lugar da chave de desenvolvimento.
- **`updates.equantic.tech`**: o servidor de atualização de verdade.
- **Quando as atualizações rodam**: como uma pessoa é avisada, e consultada, antes de a máquina instalar
  uma versão e reiniciar.
- **Secure Boot**: UKIs e systemd-boot assinados.

## A toolchain

- **GCC construído a partir do código-fonte**, substituindo o compilador da toolbox e o `gcc-runtime`
  (o fim do [estágio 0](Toolbox-pt-BR#estágio-0)).
- **Um initrd menor**: apenas o que encontrar e montar a raiz e o `/usr` exige.
- **Programas do util-linux**, substituindo os do busybox.
