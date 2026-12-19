# Worked numeric example

These values are **examples only**. Replace every address, key, and endpoint with the values from your Connect dashboard and your lab.

## Allocations

| Item | Example |
| --- | --- |
| Tunnel IPv4 | `44.60.12.1/32` |
| Routed subnet | `44.60.12.8/29` |
| LAN44 gateway | `44.60.12.9/29` |
| DHCP pool | `44.60.12.10` – `44.60.12.13` |
| Reserved for a static mapping | `44.60.12.14` |
| Broadcast | `44.60.12.15` |
| Tunnel MTU | `1380` |
| TCP MSS | `1340` |
| Home router | `192.168.0.1` |
| Home LAN | `192.168.0.0/24` |
| WAN | DHCP from `192.168.0.1` |
| MGMT | `192.168.1.1/24` |

A `/29` has usable addresses `.9` through `.14`. This example keeps `.14` out of the dynamic pool so a published host can receive a static mapping.

## Host plan

| Host | Address | Service |
| --- | --- | --- |
| `web44` | `44.60.12.14` static mapping | TCP `80` and `443` from the Internet |
| `lab44` | DHCP `44.60.12.10`–`.13` | No inbound ports |

## Policy

- Internet clients may open TCP `80` and `443` to `44.60.12.14`.
- Internet clients may ping LAN44 hosts during testing. Remove that ICMP rule after verification if you do not want the hosts to answer public pings.
- LAN44 hosts may initiate any outbound connection through WG44NET.
- The pfSense GUI is reachable on MGMT only.
