# Rede e confiança

> 🌐 Esta página em: [English](NetworkAndTrust) · **Português** · [Español](NetworkAndTrust-es) · [Français](NetworkAndTrust-fr) · [Deutsch](NetworkAndTrust-de)

## A rede

O **systemd-networkd** configura redes cabeadas com DHCP, a partir de
`/usr/lib/systemd/network/89-equanticos-ethernet.network`. O Wi-Fi vem com o marco de hardware.

O **systemd-resolved** responde às consultas de nomes. O `/etc/nsswitch.conf` envia as consultas de
host para ele por meio do `nss-resolve`, com o `nss-myhostname` para o nome da própria máquina. O
systemd é construído com `-Ddns-servers=`, então **não há servidores DNS de fallback** embutidos: a
máquina consulta apenas os servidores que a sua rede lhe dá, nunca um terceiro que ninguém escolheu.

O boot nunca espera pela rede: o `systemd-networkd-wait-online` é desabilitado pelo
`10-equanticos.preset`. O que precisa da rede espera por ela por conta própria, como faz o
`boot-check` na imagem `disk` (`expect-network`, até 30 segundos por um endereço).

## Em quem o HTTPS confia

O curl, por meio do qual o systemd-sysupdate faz downloads, é construído com OpenSSL e confia em:

- **O conjunto de CAs da Mozilla**, a receita `ca-certificates`, como extraído pelo projeto curl,
  instalado em `/usr/share/ca-certificates/ca-bundle.crt`. Ele fica em `/usr`, então toda
  atualização do SO o renova.
- **Qualquer coisa em `/etc/ssl/certs`**, as adições da própria máquina, que sobrevivem às
  atualizações.

Os testes de atualização usam a segunda: o `scenario-step` coloca a CA de teste, que chegou ao guest
como uma credencial do systemd, em `/etc/ssl/certs` e executa `openssl rehash` ali.

## Quem atualiza a confiança

O HTTPS só diz que os bytes vieram do servidor nomeado na URL. Se uma release é genuína é decidido
pelo seu manifesto assinado, contra as chaves em `/usr/lib/systemd/import-pubring.pgp`
([Atualizações](Updates-pt-BR#chaves)). Um servidor comprometido, ou uma CA que emitiu um certificado
que não deveria, ainda assim não consegue instalar nada.
