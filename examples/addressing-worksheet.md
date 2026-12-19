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
| Home router | `192.168.0.1` |
| Home LAN | `192.168.0.0/24` |
| WAN bridge | |
| WAN address / DHCP | DHCP from `192.168.0.1` |
| WAN gateway | `192.168.0.1` |
| MGMT bridge | |
| MGMT subnet | `192.168.1.0/24` |
| pfSense MGMT address | `192.168.1.1/24` |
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
