# Network and Trust

> 🌐 This page in: **English** · [Português](NetworkAndTrust-pt-BR) · [Español](NetworkAndTrust-es) · [Français](NetworkAndTrust-fr) · [Deutsch](NetworkAndTrust-de)

## The network

**systemd-networkd** configures wired networks with DHCP, from
`/usr/lib/systemd/network/89-equanticos-ethernet.network`. Wi-Fi comes with the hardware milestone.

**systemd-resolved** answers name lookups. `/etc/nsswitch.conf` sends host lookups to it through
`nss-resolve`, with `nss-myhostname` for the machine's own name. systemd is built with
`-Ddns-servers=`, so there are **no fallback DNS servers** built in: the machine asks only the
servers its network gives it, never a third party nobody chose.

The boot never waits for the network: `systemd-networkd-wait-online` is disabled by
`10-equanticos.preset`. Whatever needs the network waits for it itself, as `boot-check` does in the
`disk` image (`expect-network`, up to 30 seconds for an address).

## Who HTTPS trusts

curl, which systemd-sysupdate downloads through, is built with OpenSSL and trusts:

- **Mozilla's CA set**, the `ca-certificates` recipe, as extracted by the curl project, installed at
  `/usr/share/ca-certificates/ca-bundle.crt`. It lives in `/usr`, so every OS update refreshes it.
- **Anything in `/etc/ssl/certs`**, the machine's own additions, which survive updates.

The update tests use the second: `scenario-step` puts the test CA, which reached the guest as a
systemd credential, into `/etc/ssl/certs` and runs `openssl rehash` there.

## Who updates trust

HTTPS only says the bytes came from the server named in the URL. Whether a release is genuine is
decided by its signed manifest, against the keys in `/usr/lib/systemd/import-pubring.pgp`
([Updates](Updates#keys)). A compromised server, or a CA that issued a certificate it should not
have, still cannot install anything.
