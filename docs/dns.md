# Manually specifying DNS on the host

This host runs NetworkManager, which normally takes DNS servers from DHCP. This doc explains how to override them with fixed servers.

This is particularly useful when using Podman containers on Macvlan networks as DNS providers. A host can't reach a container on a macvlan network on its own parent interface, so if a host is trying to use a Pi-hole, for example, that it is running on a Macvlan network, those DNS queries will fail.

## Find the connection name

```bash
nmcli -f NAME,DEVICE,TYPE connection show --active
```

Note the profile name for the wired interface (for example `Wired connection 1` on `end0`). Replace `"Wired connection 1"` in the commands below with that name. Also replace `1.1.1.1` (Cloudflare) and `9.9.9.9` (Quad9) with whatever DNS servers you'd like.

## Set the DNS servers

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes ipv4.dns "1.1.1.1 9.9.9.9"
sudo nmcli connection up "Wired connection 1"
```

- `ipv4.ignore-auto-dns yes` stops NetworkManager from using the DNS servers sent by DHCP.
- `ipv4.dns` sets the servers the host uses, in order.

The `connection up` briefly reconfigures the interface, so an SSH session may drop.

## Verify

Replace `"Wired connection 1"` and `end0` as necessary.

```bash
nmcli -f ipv4.dns,ipv4.ignore-auto-dns connection show "Wired connection 1"
resolvectl status end0
resolvectl query example.com
```

Expected results:

- `ipv4.dns` lists the servers you set, and `ipv4.ignore-auto-dns` is `yes`.
- `resolvectl status end0` lists only those servers under `DNS Servers`.
- `resolvectl query example.com` returns addresses.

## Roll back

To return to DHCP-provided DNS:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns no ipv4.dns ""
sudo nmcli connection up "Wired connection 1"
```

## Notes

- **Failover is slow.** If the first server stops answering, `systemd-resolved` waits for a timeout before trying the next one. Lookups stall for a few seconds instead of failing.
- **Containers.** Bridge containers copy the host's resolvers unless their compose file sets `dns:`.
- **Persistence on bootc.** The profile is stored under `/etc/NetworkManager/system-connections/`, which is mutable state. It survives image updates, but a fresh install won't have it.
