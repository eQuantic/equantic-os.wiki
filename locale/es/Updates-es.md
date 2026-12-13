# Actualizaciones y rollback

> 🌐 Esta página en: [English](Updates) · [Português](Updates-pt-BR) · **Español** · [Français](Updates-fr) · [Deutsch](Updates-de)

eQuanticOS actualiza todo el sistema de una vez. Una versión nueva se escribe junto a la que está en
ejecución, se arranca y solo se conserva si arranca bien. Si no, la máquina vuelve sola a la versión
anterior, sin nadie en el teclado.

## Una release

Una release son dos archivos para una versión, servidos por HTTPS junto a un manifiesto firmado:

| Archivo | Qué |
|---|---|
| `equanticos_<version>.usr-x86-64.raw` | la imagen erofs de `/usr` |
| `equanticos_<version>.efi` | la UKI que la arranca |
| `SHA256SUMS` | el sha256 de cada archivo de la carpeta |
| `SHA256SUMS.gpg` | una firma OpenPGP separada de `SHA256SUMS` |

La ubicación de producción es `https://updates.equantic.tech/os/x86-64/`.

## Instalar una versión

**systemd-sysupdate** hace el trabajo, guiado por dos archivos de transferencia en
`/usr/lib/sysupdate.d/`:

- `10-usr.transfer` escribe la imagen de `/usr` en una partición usr: la etiquetada `_empty`, o la
  versión más antigua, **nunca** la que está en ejecución (`ProtectVersion=%A`).
- `20-uki.transfer` escribe la UKI en `EFI/Linux/` de la ESP, como `equanticos_<version>+3-0.efi`:
  tres intentos restantes, ninguno gastado. Conserva dos UKI, esta versión y la anterior.

Ambos tienen `Verify=yes`. Antes de descargar nada más, sysupdate obtiene `SHA256SUMS` y su firma y
comprueba la firma con gpg contra `/usr/lib/systemd/import-pubring.pgp`, las claves de la versión que
está en ejecución. Después cada archivo que descarga debe coincidir con el manifiesto. Una firma mala
lo detiene antes de descargar ninguna imagen; un archivo que no coincide lo detiene antes de que se
escriba la UKI, de modo que nada arrancará el `/usr` parcial.

Mientras se escribe una partición, su tipo GPT es un tipo «parcial» derivado que nada monta. Una
descarga fallida la deja así, y la siguiente ejecución la recupera.

## Conteo de boots

Una versión nueva llega con tres intentos en el nombre de archivo de su UKI. A partir de ahí, el
cargador de arranque y dos unidades deciden su destino:

1. systemd-boot arranca la entrada más nueva con intentos restantes, y gasta uno renombrando el
   archivo (`+3-0` pasa a `+2-1`).
2. `boot-complete.target` solo se alcanza cuando `equanticos-health-check.service` tiene éxito:
   ninguna unidad ha fallado. (El propio `systemd-boot-check-no-failures` de systemd pregunta por
   D-Bus, que la imagen todavía no tiene.)
3. Cuando se alcanza, `systemd-bless-boot` elimina el contador (`equanticos_0.2.efi`): la versión se
   conserva definitivamente.
4. Una versión cuyos boots nunca se completan se queda sin intentos (`equanticos_0.2+0-3.efi`), y
   systemd-boot la ordena detrás de la versión anterior, que vuelve a arrancar.

La UKI se instala con permiso de escritura (`Mode=0644`) a propósito: systemd-boot no cuenta
intentos en un archivo de solo lectura.

## Nada se ejecuta sin que se pida

systemd incluye timers que buscan actualizaciones y reinician para aplicarlas. Ninguna imagen los
habilita: cada unidad está deshabilitada salvo que un preset la nombre ([Imágenes](Images-es#presets)).
Cuándo se ejecutan las actualizaciones, y cómo se le pregunta a una persona, será parte del
escritorio.

## Claves

La firma del manifiesto es la raíz de confianza de las actualizaciones. forge guarda las claves que
genera en `out/keys/`, que nunca se commitea:

| Archivo | Función |
|---|---|
| `release.secret.pgp` | firma los manifiestos de release; su mitad pública se convierte en el `import-pubring.pgp` de cada imagen |
| `untrusted.secret.pgp` | una clave en la que ninguna imagen confía, para el escenario `untrusted-signature` |
| `tls/` | la CA de prueba y el certificado del servidor de actualizaciones de prueba (para `10.0.2.2`) |

`release.secret.pgp` es una **clave de desarrollo**, creada en el primer build en la máquina del
desarrollador. Una release destinada a otras personas debe firmarse con una clave guardada fuera de
las máquinas de desarrollo (en los secretos del pipeline de release, por ejemplo), y distribuir en su
lugar la mitad pública de esa clave.

Los homes de gpg que usa forge viven en el tmpfs del build, nunca en el disco del host: gpg-agent
necesita un socket, y nada de la clave debe quedarse ahí.

## Los escenarios

Los `[[scenario]]` de la imagen `disk` prueban todo lo anterior. Cada uno es una ejecución de QEMU en
la que el guest se reinicia solo, con un servidor HTTPS en la toolbox que sirve releases que forge
construyó para él. El guest ve el servidor como `10.0.2.2`, y conoce su URL y la CA de prueba
mediante credenciales de systemd por SMBIOS, de modo que la imagen bajo prueba es la imagen que se
distribuye: nada en ella apunta al servidor de prueba.

| Escenario | Demuestra |
|---|---|
| `update` | 0.1 instala 0.2, lo arranca, y 0.2 queda bendecida |
| `rollback` | una 0.2 con una unidad que siempre falla se abandona tras tres boots, y 0.1 vuelve |
| `untrusted-signature` | un manifiesto firmado con una clave en la que la imagen no confía se rechaza antes de cualquier descarga; el slot B sigue `_empty` |
| `corrupt-download` | una imagen de `/usr` cambiada tras la firma falla su checksum; no se escribe ninguna UKI, y el slot B conserva el tipo parcial |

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
| `releases` | versiones que forge construye y sirve; cada una puede añadir `overlays` (la release del rollback añade una unidad que siempre falla) |
| `signing_key` | `release` (la de por defecto, de confianza) o cualquier otro nombre, una clave que la imagen nunca ha visto |
| `corrupt` | cambia un byte en medio de cada imagen de `/usr` después de firmar |
| `steps` | textos que deben llegar a la consola en este orden, a lo largo de todos los boots |
| `fail` | cualquiera de estos termina el escenario al instante |

En un boot de escenario, `boot-check` cede el control a `/usr/lib/equanticos/scenario-step`, que
instala la CA de prueba, apunta sysupdate al servidor de prueba, lo ejecuta, e informa de lo ocurrido
en una línea: `EQUANTICOS_UPDATE installed=<version>`, `EQUANTICOS_UPDATE_REFUSED
stage=<check|install> ...` con las UKI y los slots que ve, o `EQUANTICOS_ROLLBACK_OK` una vez que
systemd-boot ha vuelto atrás.
