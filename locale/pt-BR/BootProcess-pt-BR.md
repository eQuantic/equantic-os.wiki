# Processo de boot

> 🌐 Esta página em: [English](BootProcess) · **Português** · [Español](BootProcess-es) · [Français](BootProcess-fr) · [Deutsch](BootProcess-de)

Esta página acompanha a imagem `disk` do momento em que se liga a máquina até um sistema em
execução. É o caminho que o SO seguirá em hardware real. As imagens initramfs (`minimal`, `base`,
`desktop`) pulam a primeira metade: o QEMU carrega diretamente o kernel e o initramfs delas, e o
systemd inicia a partir do initramfs como PID 1.

## A cadeia

```
UEFI firmware
 └─ systemd-boot          EFI/BOOT/BOOTX64.EFI on the ESP
     └─ UKI               EFI/Linux/equanticos_<version>.efi
         ├─ kernel
         ├─ initrd        systemd, udev, mount tools
         └─ cmdline       mount.usr=PARTLABEL=equanticos_<version> ...
             └─ systemd in the initrd: mounts / and /usr, switches root
                 └─ systemd, PID 1 of the real system
```

### 1. Firmware

O UEFI lê a GPT, encontra a EFI System Partition (ESP) e executa o seu loader de fallback,
`EFI/BOOT/BOOTX64.EFI`, que é o systemd-boot. No QEMU o firmware é o OVMF; o seu armazenamento de
variáveis fica ao lado do disco (`out/images/disk/efivars.fd`), de modo que as entradas de boot
persistem entre execuções como em uma máquina real.

### 2. systemd-boot

`loader/loader.conf` diz `timeout 0` e `editor no`: sem menu, sem edição da linha de comando. O
systemd-boot lista as UKIs em `EFI/Linux/`, ordena-as por versão e dá boot na mais nova que ainda
tem tentativas restantes ([contagem de boots](Updates-pt-BR#contagem-de-boots)). Ele deixa o seu nome
na variável EFI `LoaderInfo`, que é como o `boot-check` sabe que a máquina realmente deu boot por
ele.

### 3. A UKI

Uma **unified kernel image** é um único executável EFI que contém o kernel, o initrd, a linha de
comando do kernel e o `os-release`, construído pelo `ukify` do systemd em torno do EFI stub do
systemd. Como a linha de comando está dentro dela, uma UKI não pode ser convencida a montar outra
coisa, e a UKI de cada versão nomeia o seu próprio `/usr`:

```
root=PARTLABEL=equanticos-root rootfstype=ext4 rw
mount.usr=PARTLABEL=equanticos_0.1 mount.usrfstype=erofs mount.usrflags=ro
console=ttyS0 panic=-1
```

Então trocar de versão é dar boot em outra UKI, e abandonar uma versão ruim é dar boot na antiga.

Os boots de teste acrescentam à linha de comando por SMBIOS (`io.systemd.stub.kernel-cmdline-extra`),
que o stub anexa enquanto o Secure Boot está desligado. As mesmas strings SMBIOS carregam credenciais
do systemd (`io.systemd.credential.binary:<name>=<base64>`), que os testes de atualização usam para
entregar ao guest o endereço do servidor de atualização.

### 4. O initrd

O initrd é pequeno e tem uma única tarefa: encontrar as partições raiz e `/usr`, montá-las e passar o
controle. Ele contém glibc, as bibliotecas do util-linux, busybox e systemd, com `/init` apontando
para o systemd e `/etc/initrd-release` dizendo ao systemd que é um initrd. O udev cria
`/dev/disk/by-partlabel/*` (ele lê os rótulos pela libblkid), o systemd monta `/sysroot` e
`/sysroot/usr` a partir dos rótulos na linha de comando e troca a raiz.

O initrd precisa de usuários e grupos que as suas units nomeiam (`systemd-journal`, ...). Nada roda
nele para criá-los, então o build grava o seu `/etc/passwd` e `/etc/group` com o
`systemd-sysusers --root` da toolbox, que apenas lê `sysusers.d` e grava arquivos.

### 5. O sistema em execução

O systemd, agora PID 1 do sistema real, inicia o `multi-user.target`:

- `/` é a partição raiz ext4: `/etc`, `/var`, `/home`.
- `/usr` é o slot erofs somente leitura que a UKI nomeou: o SO inteiro.
- O `systemd-gpt-auto-generator` encontra a ESP e a monta em `/boot`.
- O systemd-networkd e o systemd-resolved sobem a rede ([Rede e confiança](NetworkAndTrust-pt-BR)).
- O dbus-broker roda o barramento do sistema, e o logind inicia nele.
- O `systemd-boot-check-no-failures.service` roda antes do `boot-complete.target`, que decide se
  este boot conta ([Atualizações](Updates-pt-BR#contagem-de-boots)).
- Em um boot de teste, o `boot-check` informa o estado e desliga ([Testes](Testing-pt-BR#boot-check)).

## Primeiro boot

A partição raiz sai do build apenas com o que os overlays colocam em `/etc`. No primeiro boot, o
systemd aplica os presets ([Imagens](Images-pt-BR#presets)), grava `/etc/machine-id` e cria usuários
a partir de `sysusers.d`. O `systemd-firstboot` está mascarado: as suas perguntas (locale, fuso
horário, senha do root) serão o onboarding do eQuanticOS.
