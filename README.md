# 44Net Gateway on pfSense

This repository is a complete build guide for a **44Net Gateway**: a pfSense router, hosted as a virtual machine on Proxmox VE, that terminates a **44Net Connect** WireGuard tunnel and serves a **routable 44Net subnet** to LAN hosts.

LAN hosts receive public `44.0.0.0/8` addresses from DHCP. They do not run WireGuard. The gateway routes their traffic through 44Net Connect and can accept inbound connections from the public Internet to those hosts, subject to firewall rules.

44Net (AMPRNet) address space is administered by [Amateur Radio Digital Communications (ARDC)](https://www.ardc.net/). 44Net Connect is available to operators with a verified amateur radio callsign.

## What this build includes

| Component | Role |
| --- | --- |
| Proxmox VE | Hosts the pfSense VM and the 44Net LAN bridge |
| pfSense | Gateway, DHCP server, firewall, and WireGuard endpoint |
| 44Net Connect | Provides the WireGuard tunnel, a tunnel `/32`, and a routed subnet |
| WireGuard | Encrypted underlay from the gateway to a Connect point of presence |
| DHCPv4 | Hands LAN hosts addresses from the routed 44Net subnet |
| Gateways and routes | Keep the tunnel reachable on WAN and send 44Net LAN traffic through the tunnel |
| Firewall rules | Allow selected inbound connections to LAN hosts and deny everything else |

## How to use this repository

Read the documents in order for a first build. After the gateway is in service, use the verification and operations pages. The [build checklist](BUILD.md) is the short runbook for the same sequence.

| Document | Contents |
| --- | --- |
| [Build checklist](BUILD.md) | Ordered runbook for the full gateway build |
| [How the gateway works](docs/how-it-works.md) | Packet paths, addressing, routing, NAT, and why each piece exists |
| [Prerequisites](docs/prerequisites.md) | Accounts, licenses, hardware, and information to collect |
| [1. Proxmox and pfSense](docs/01-proxmox-pfsense.md) | Bridges, VM, install, and first login |
| [2. 44Net Connect](docs/02-44net-connect.md) | Portal account, tunnel, and routed subnet |
| [3. WireGuard tunnel](docs/03-wireguard.md) | Keys, peer, and handshake |
| [4. Interfaces, gateways, and routes](docs/04-interfaces-gateways-routes.md) | WAN lock, LAN44, WireGuard gateway, policy routing, and no-NAT |
| [5. DHCP server](docs/05-dhcp.md) | Pool, gateway, DNS, MTU, and static mappings |
| [6. Firewall rules](docs/06-firewall.md) | Inbound Internet access to LAN hosts and management lockdown |
| [7. Verification](docs/07-verification.md) | Handshake, DHCP, outbound, and inbound tests |
| [8. Troubleshooting](docs/08-troubleshooting.md) | Handshake, routing, MTU, DHCP, and inbound failures |
| [9. Operations](docs/09-operations.md) | Backups, updates, adding hosts, and publishing a service |

Worksheets and sample files:

- [Addressing worksheet](examples/addressing-worksheet.md)
- [Worked numeric example](examples/worked-example.md)
- [Sample WireGuard configuration](examples/wireguard.conf.example)

## Reference design

```
Internet clients
        |
        v
44Net Connect PoPs  (anycast + internal mesh)
        |
        |  WireGuard
        v
+------------------+     WAN underlay      +----------------------+
| pfSense gateway  | <------------------> | Home router          |
|  WG44NET  /32    |   192.168.0.0/24     | 192.168.0.1          |
|  LAN44    subnet |                      +----------------------+
+--------+---------+
         |
         |  public 44Net DHCP
         v
   LAN hosts / VMs / radios
```

This site sits behind a home router at `192.168.0.1`. The home LAN is `192.168.0.0/24`. pfSense WAN is a DHCP client on that LAN. The WireGuard tunnel runs through the home router's NAT.

The recommended VM has three virtual NICs:

1. **WAN** — DHCP on `192.168.0.0/24`, default gateway `192.168.0.1`.
2. **MGMT** — `192.168.1.0/24`, used only to administer pfSense. This subnet stays separate from the home LAN.
3. **LAN44** — the routed 44Net subnet.

A two-NIC design (WAN + LAN44) is documented as a fallback. Keep Proxmox console access available if you use it.

## Design rules this guide follows

- LAN hosts keep their own 44Net addresses. The gateway does **not** NAT LAN44 traffic onto the tunnel `/32`.
- All LAN44 Internet traffic, including replies to inbound connections, leaves through the WireGuard tunnel. Replies sent out WAN with a `44.x.x.x` source address will fail.
- The pfSense default IPv4 gateway stays on WAN so the WireGuard endpoint remains reachable.
- Inbound access is default-deny. Open only the ports a published service needs.
- 44Net Connect does not filter traffic to your addresses. The gateway firewall is the security boundary.

## Requirements in brief

- A current amateur radio license and a verified [44Net Portal](https://portal.ampr.org/) account
- A [44Net Connect](https://connect.44net.cloud/) tunnel with a routed subnet attached
- A Proxmox VE node that can run a pfSense VM
- pfSense CE or pfSense Plus with the WireGuard package installed
- Outbound UDP from the WAN underlay to the Connect endpoint

## Legal and acceptable use

44Net addresses are licensed for amateur radio communications, experimentation, education, and related uses permitted by ARDC. They are not a commercial ISP allocation. Follow the [ARDC terms of service](https://www.ardc.net/about/legal/terms-of-service/), your local amateur radio regulations, and the 44Net Connect acceptable-use rules.

WireGuard encrypts traffic between this gateway and the Connect point of presence. Confirm that your jurisdiction allows that encryption for the amateur services you intend to run.

## Official references

- [44Net Connect](https://wiki.ampr.org/wiki/44Net_Connect)
- [44Net Connect on pfSense](https://wiki.ampr.org/wiki/44Net_Connect/pfSense)
- [Routed subnet model](https://wiki.ampr.org/wiki/44Net_Connect/Routed_Subnet)
- [Connect routing](https://wiki.ampr.org/wiki/44Net_Connect/Routing)
- [pfSense on Proxmox VE](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)
- [pfSense WireGuard](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/)

## License

The documentation in this repository is released under the [MIT License](LICENSE).
