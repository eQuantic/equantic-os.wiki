# Gráficos

> 🌐 Esta página em: [English](Graphics) · **Português** · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

O desktop está sendo construído de baixo para cima, e cada camada é provada pelo que chega à tela.
Hoje a camada de baixo está pronta: os pixels chegam ao vídeo por meio de kernel modesetting. O
compositor é o trabalho em andamento ([Roadmap](Roadmap-pt-BR)).

## Kernel modesetting

O kernel controla os vídeos por conta própria (**KMS**, kernel modesetting): ele conhece os
conectores, os seus modos e os buffers que eles exibem. A `libdrm` é a única biblioteca entre um
programa e ele.

O kernel é construído com `CONFIG_DRM` e `CONFIG_DRM_VIRTIO_GPU`, o vídeo do QEMU. Os drivers das GPUs
reais, o amdgpu primeiro, vêm com o marco de hardware, junto com o seu firmware. A receita `linux` faz
o build falhar se o Kconfig descartar qualquer uma das opções.

## A prova: kms-probe

O `kms-probe` (`recipes/eqos-kms-probe`) é um programa C de cerca de 150 linhas que usa apenas a
libdrm:

1. Abre o primeiro `/dev/dri/card*` com um vídeo conectado que tenha um modo.
2. Escolhe o modo preferido do conector e uma CRTC que consiga acioná-lo.
3. Cria um dumb buffer desse tamanho, pinta os seus quatro quadrantes com cores fixas e define o modo
   com ele.
4. Imprime `EQUANTICOS_KMS_OK card=card0 connector=Virtual-1 mode=1280x800@75`, mantém a imagem
   exibida pelos segundos que recebeu e restaura o que havia antes.

| Quadrante | Cor |
|---|---|
| superior esquerdo | `#e0352b` |
| superior direito | `#2bb24c` |
| inferior esquerdo | `#1e5eff` |
| inferior direito | `#f5f5f7` |

A imagem `desktop` o executa a partir do `boot-check` (`/etc/equanticos/expect-display`), e o seu teste
lê a tela de volta: quando `EQUANTICOS_KMS_OK` chega ao console, o forge tira uma captura de tela do
vídeo virtio-gpu por QMP e falha a menos que cada quadrante mostre a sua cor
([Testes](Testing-pt-BR#verificando-a-tela)).

```bash
./eqos test desktop
```

```
  screen  1280x800, 4 pixels as expected (/eqos/out/images/desktop/screen.ppm)
  step 1/1  EQUANTICOS_BOOT_OK ... display=Virtual-1:1280x800@75
  PASS
```

A verificação já se pagou: na sua primeira execução, encontrou a captura preta e com 720x400, porque o
VGA padrão do q35 era a tela que o QEMU mostrava, não o virtio-gpu em que o probe desenhou. Os boots
de teste com vídeo agora não têm VGA padrão.

## O que vem a seguir

O compositor é do próprio eQuanticOS, escrito em Rust sobre o [Smithay](https://github.com/Smithay/smithay):
a tela, as janelas, a entrada e a animação são onde se sente a qualidade do sistema, e ser dono deles é
o que permite que o design system eQuantic Glass seja mais do que um tema. Ele começa com renderização
por software (pixman em dumb buffers), entrada pelo libinput, mapas de teclado pelo xkbcommon e acesso
ao seat pelo libseat, para que todo o caminho possa ser provado antes de a aceleração por GPU (Mesa)
chegar. O seu teste vai desenhar uma janela a partir de um cliente Wayland real, mover o ponteiro pelo
QEMU e clicar, e ler cada resultado de volta a partir da tela.
