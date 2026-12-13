# Roadmap do projeto

> 🌐 Esta página em: [English](Roadmap) · **Português** · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

O que está **adiante**. O que o sistema já faz está documentado nas outras páginas, e o que cada marco
trouxe está no [Changelog](Changelog-pt-BR).

## Agora: clientes na GPU (marco 6b)

O compositor desenha com OpenGL ES pelo Mesa ([Gráficos](Graphics-pt-BR)). A seguir, os seus clientes:

- **A plataforma Wayland do Mesa** (wayland, wayland-protocols), para que um cliente possa desenhar
  com EGL na sua própria janela, e **linux-dmabuf** no compositor, para que ele mostre esses buffers
  sem copiá-los.
- **llvmpipe**, o renderer por software mais rápido do Mesa, como fallback em máquinas sem GPU
  suportada; ele precisa do LLVM, construído a partir do código-fonte.
- **Um teste** com um cliente desenhando por EGL, lido de volta a partir da tela.

## Depois: o desktop

- **Fontes e texto**: FreeType, HarfBuzz, fontconfig.
- **D-Bus e logind**: sessões, seats e os serviços que os desktops esperam.
- **O shell**: o design system eQuantic Glass aplicado ao compositor, painéis, launcher e
  notificações.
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
