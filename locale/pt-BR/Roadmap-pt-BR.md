# Roadmap do projeto

> 🌐 Esta página em: [English](Roadmap) · **Português** · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

O que está **adiante**. O que o sistema já faz está documentado nas outras páginas, e o que cada marco
trouxe está no [Changelog](Changelog-pt-BR).

## Agora: o compositor (marco 5b)

O compositor Wayland próprio do eQuanticOS, em Rust sobre o [Smithay](https://github.com/Smithay/smithay).
O primeiro passo é um compositor que roda sobre as interfaces cruas do kernel e é provado de ponta a
ponta em um boot de teste:

- o vídeo por KMS, desenhado por software com pixman em dumb buffers;
- entrada pelo libinput, mapas de teclado pelo xkbcommon e xkeyboard-config, dispositivos pelo libseat;
- um cliente Wayland real desenhando uma janela;
- um teste que lê a janela de volta a partir da tela, move o ponteiro e clica pelo QEMU, e verifica que
  o cursor se moveu e que o clique chegou ao cliente.

As bibliotecas por baixo dele já estão construídas: pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config e seatd. O forge está ganhando receitas em Rust, compiladas de forma cruzada contra a
biblioteca padrão do alvo.

## Depois: o desktop

- **Renderização por GPU**: Mesa, com radeonsi para hardware AMD e llvmpipe como fallback por software.
- **Fontes e texto**: FreeType, HarfBuzz, fontconfig.
- **D-Bus e logind**: sessões, seats e os serviços que os desktops esperam.
- **O shell**: o design system eQuantic Glass aplicado ao compositor, painéis, launcher e
  notificações.
- **Onboarding**: a experiência do primeiro boot no lugar do `systemd-firstboot`.
- **Um login**: `agetty` e um login de verdade, no lugar do shell de desenvolvimento no console.

## Hardware

- **Hardware de referência**: notebooks e PCs comuns primeiro, AMD primeiro, para validar a ideia; depois
  uma lista pequena e fixa sobre a qual a qualidade é prometida.
- **GPU real, Wi-Fi, áudio e gerenciamento de energia**: amdgpu com o seu firmware, depois o resto,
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
