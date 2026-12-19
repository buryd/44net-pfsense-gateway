# Addressing worksheet

Copy this page into a private note. Do not commit the filled-in copy if it contains live allocations you do not want published. Never add private keys.

## Site

| Field | Value |
| --- | --- |
| Callsign | |
| Proxmox node | |
| pfSense hostname | `gw44` |
| pfSense version | |
| Connect PoP / region | |

## Underlay and management

| Field | Value |
| --- | --- |
| WAN bridge | |
| WAN address / DHCP | |
| WAN gateway | |
| MGMT bridge | |
| MGMT subnet | |
| pfSense MGMT address | |
| Admin workstation | |

## 44Net Connect

| Field | Value |
| --- | --- |
| Tunnel name | |
| Tunnel IPv4 `/32` | |
| Tunnel IPv6, if used | |
| Tunnel MTU | |
| Peer endpoint host | |
| Peer endpoint IPv4 | |
| Peer endpoint port | |
| Persistent keepalive | |
| Pre-shared key in use? | yes / no |
| Routed subnet CIDR | |
| Network address | |
| LAN44 gateway (first usable) | |
| First DHCP address | |
| Last DHCP address | |
| Broadcast address | |

## Hosts

| Hostname | MAC | DHCP mapping | Published ports | Notes |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |
| | | | | |

## pfSense object names used in this guide

| Object | Name |
| --- | --- |
| WireGuard tunnel | `tun_44connect` |
| Assigned tunnel interface | `WG44NET` |
| WireGuard gateway | `WG44NET_GW` |
| 44Net LAN interface | `LAN44` |
| Management interface | `MGMT` |
