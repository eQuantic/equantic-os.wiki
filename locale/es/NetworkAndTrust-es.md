# Red y confianza

> 🌐 Esta página en: [English](NetworkAndTrust) · [Português](NetworkAndTrust-pt-BR) · **Español** · [Français](NetworkAndTrust-fr) · [Deutsch](NetworkAndTrust-de)

## La red

**systemd-networkd** configura las redes cableadas con DHCP, desde
`/usr/lib/systemd/network/89-equanticos-ethernet.network`. El Wi-Fi llega con el hito de hardware.

**systemd-resolved** responde las búsquedas de nombres. `/etc/nsswitch.conf` le envía las búsquedas de
hosts mediante `nss-resolve`, con `nss-myhostname` para el nombre de la propia máquina. systemd se
construye con `-Ddns-servers=`, así que **no hay servidores DNS de reserva** incorporados: la máquina
solo pregunta a los servidores que le da su red, nunca a un tercero que nadie eligió.

El boot nunca espera a la red: `10-equanticos.preset` deshabilita `systemd-networkd-wait-online`.
Lo que necesite la red la espera por sí mismo, como hace `boot-check` en la imagen `disk`
(`expect-network`, hasta 30 segundos para obtener una dirección).

## En quién confía HTTPS

curl, con el que descarga systemd-sysupdate, se construye con OpenSSL y confía en:

- **El conjunto de CA de Mozilla**, la receta `ca-certificates`, tal como lo extrae el proyecto curl,
  instalado en `/usr/share/ca-certificates/ca-bundle.crt`. Vive en `/usr`, así que cada actualización
  del sistema lo renueva.
- **Todo lo que haya en `/etc/ssl/certs`**, las adiciones propias de la máquina, que sobreviven a las
  actualizaciones.

Las pruebas de actualización usan lo segundo: `scenario-step` pone la CA de prueba, que llegó al guest
como una credencial de systemd, en `/etc/ssl/certs` y ejecuta allí `openssl rehash`.

## En quién confían las actualizaciones

HTTPS solo dice que los bytes vinieron del servidor nombrado en la URL. Que una release sea genuina lo
decide su manifiesto firmado, contra las claves de `/usr/lib/systemd/import-pubring.pgp`
([Actualizaciones](Updates-es#claves)). Un servidor comprometido, o una CA que emitió un certificado
que no debía, siguen sin poder instalar nada.
