# Prerequisites

Collect the items on this page before you create the VM. Fill in the [addressing worksheet](../examples/addressing-worksheet.md) as values become available.

## Operator requirements

- A current amateur radio license that authorizes station operation
- Age and eligibility required by the 44Net Portal (the Portal EULA requires operators to be 18 or older)
- Agreement to the [ARDC terms of service](https://www.ardc.net/about/legal/terms-of-service/)
- Use of the addresses for amateur radio, experimentation, education, or another use ARDC permits

44Net is an amateur radio resource. A networking interest alone is not sufficient.

## Accounts

| Account | URL | Purpose |
| --- | --- | --- |
| 44Net Portal | https://portal.ampr.org/ | Identity, callsign verification, EULA |
| 44Net Connect | https://connect.44net.cloud/ | Tunnels, routed subnets, WireGuard configs |
| Netgate Store | https://shop.netgate.com/ | Free Netgate Installer download |

Create the Portal account first and verify the callsign. Connect uses the same Portal credentials. Callsign verification can take time; start it before the Proxmox work if the account is new.

## Lab and network requirements

- Proxmox VE node with enough capacity for a firewall VM
- Home Internet router at `192.168.0.1`, serving `192.168.0.0/24`
- Internet access from that node, including during pfSense installation if you use the Netgate Installer
- Outbound UDP from the home LAN to the Connect endpoint (commonly UDP `51820`, but use the port in your Connect config)
- Ability to reach the pfSense GUI from a management workstation
- Optional: a spare physical NIC if physical machines, not only VMs, will join LAN44

The home router NATs `192.168.0.0/24` to the ISP. pfSense WAN joins that same LAN as a DHCP client. Do not give MGMT or LAN44 an address in `192.168.0.0/24`. pfSense cannot route two interfaces on the same subnet, and the 44Net LAN must stay off the home network.

Recommended pfSense VM size for a small gateway:

| Resource | Recommendation |
| --- | --- |
| CPU | 2 vCPU, type `host` |
| Memory | 2048 MB |
| Disk | 32 GB, VirtIO Block |
| NICs | 3 × VirtIO: WAN, MGMT, LAN44 |

1 vCPU and 1024 MB can boot pfSense. 2 vCPU and 2048 MB leave room for WireGuard, logging, and the GUI.

## Software

- Proxmox VE, current stable release
- Netgate Installer AMD64 ISO, or a current pfSense CE / Plus image you are licensed to use
- WireGuard package on pfSense (required on current CE and Plus releases)
- `qemu-guest-agent` package on pfSense after install

Download the installer from the [Netgate Store](https://shop.netgate.com/products/netgate-installer). The download is free and uses a store account. Verify the SHA-256 checksum before upload. The installer needs Internet access during installation.

## Information to collect

From 44Net Connect, after the tunnel and subnet exist:

| Item | Where it appears | Used for |
| --- | --- | --- |
| Tunnel IPv4 `/32` | `[Interface] Address` | WireGuard tunnel and WG44NET |
| Tunnel private key | `[Interface] PrivateKey` | WireGuard tunnel. Prefer generating this on pfSense. |
| Tunnel MTU | `[Interface] MTU` | WireGuard, LAN44, DHCP, Proxmox bridge |
| Peer public key | `[Peer] PublicKey` | WireGuard peer |
| Peer endpoint host and port | `[Peer] Endpoint` | WireGuard peer |
| Persistent keepalive | `[Peer] PersistentKeepalive` | WireGuard peer |
| Pre-shared key, if any | `[Peer] PresharedKey` | WireGuard peer |
| Routed subnet CIDR | Connect network allocation | LAN44 and DHCP |
| AllowedIPs | `[Peer] AllowedIPs` | Use `0.0.0.0/0` for this gateway |

From your lab:

| Item | Example | Used for |
| --- | --- | --- |
| Home router | `192.168.0.1` | WAN default gateway |
| Home LAN | `192.168.0.0/24` | Underlay for WAN, Proxmox, and home PCs |
| WAN bridge | `vmbr0` or `vmbrWAN` | pfSense WAN on the home LAN |
| WAN addressing | DHCP from `192.168.0.1` | Underlay |
| MGMT bridge and subnet | `vmbrMGMT`, `192.168.1.0/24` | pfSense administration |
| pfSense MGMT address | `192.168.1.1/24` | GUI and SSH |
| LAN44 bridge | `vmbr44` | 44Net hosts |
| Management workstation address | `192.168.1.20` | GUI access from MGMT |

## Decisions to make now

1. **Three NICs or two.** Use WAN + MGMT + LAN44 unless the node cannot provide a management network.
2. **LAN44 hosts.** List every VM, container, or physical device that will receive a 44Net address, and which of them will publish a service.
3. **Published services.** For each service, record host, protocol, and port. The firewall starts closed.
4. **DNS.** Use the pfSense DNS Resolver, or hand out public resolvers such as `1.1.1.1` and `9.9.9.9`.
5. **Subnet size.** A `/29` is enough for a first lab. Requests up to `/28` are commonly auto-approved. Ask only for the space you will use.

## Safety checks before cutover

- You can open the Proxmox console for the pfSense VM.
- You have a current backup plan for the pfSense configuration.
- You will not commit Connect configs, private keys, or `config.xml` to this repository.
- A management path to pfSense will still exist after LAN is changed from `192.168.1.1/24` to the 44Net subnet.
