# How the gateway works

This page explains the design. The numbered build documents implement it.

## What 44Net and 44Net Connect are

`44.0.0.0/8` is AMPRNet address space, commonly called 44Net. ARDC licenses those addresses to amateur radio operators. The addresses are public and globally unique. A host that holds a 44Net address can be reached from the Internet if routing and firewall policy allow it.

[44Net Connect](https://wiki.ampr.org/wiki/44Net_Connect) gives a device or a whole network those public addresses through a WireGuard tunnel over an ordinary Internet connection. ARDC operates the far end of the tunnel at points of presence (PoPs). Connect works behind NAT and CGNAT, which is why a home or lab Proxmox node can host this gateway.

Two address objects matter in this build:

| Object | Typical size | Who uses it |
| --- | --- | --- |
| Tunnel address | IPv4 `/32` | The pfSense WireGuard interface |
| Routed subnet | `/29` to `/25` in Connect | LAN44 interface, DHCP, and LAN hosts |

The tunnel `/32` identifies the gateway to Connect. The routed subnet is a separate allocation. Connect is configured to send that subnet through the same tunnel.

## Gateway model

This project uses the Connect **gateway** model:

- One WireGuard tunnel ends on pfSense.
- Connect routes a block of 44Net addresses to that tunnel.
- pfSense assigns those addresses to LAN hosts with DHCP.
- LAN hosts do not run WireGuard.
- pfSense is the router, DHCP server, and firewall for the subnet.

That is different from a single-device tunnel, where one machine holds one `/32` and makes its own routing decisions.

## Interfaces on the pfSense VM

```
                    Proxmox node
  +------------------------------------------------------+
  |  vmbrWAN          vmbrMGMT           vmbr44          |
  |     |                |                  |            |
  |  vtnet0           vtnet1             vtnet2          |
  |     |                |                  |            |
  |  +----------------------------------------------+    |
  |  | pfSense                                      |    |
  |  |  WAN     MGMT      LAN44      WG44NET        |    |
  |  | underlay  admin   44Net LAN   tunnel /32     |    |
  |  +----------------------------------------------+    |
  +------------------------------------------------------+
```

| pfSense name | Purpose | Address type |
| --- | --- | --- |
| WAN | Reach the Connect endpoint and keep the tunnel alive | DHCP on the home LAN `192.168.0.0/24`, gateway `192.168.0.1` |
| MGMT | pfSense GUI and SSH | `192.168.1.0/24` |
| LAN44 | Default gateway for 44Net hosts | First usable address of the routed subnet |
| WG44NET | Assigned WireGuard tunnel | Connect tunnel IPv4 `/32` |

WAN is an underlay. On this site it is a DHCP client on the home LAN behind `192.168.0.1`. It carries encrypted WireGuard packets through the home router's NAT to the Connect endpoint. It is not the public path that Internet clients use to reach LAN hosts. MGMT stays on `192.168.1.0/24` so administration does not share the home LAN subnet with WAN.

## Address plan inside the routed subnet

Connect allocates a prefix. pfSense and DHCP then divide it.

For a `/29` example `44.60.12.8/29`:

| Address | Use |
| --- | --- |
| `44.60.12.8` | Network address. Not assigned. |
| `44.60.12.9` | LAN44 address on pfSense. DHCP default gateway. |
| `44.60.12.10`–`44.60.12.14` | Hosts. DHCP pool, with static mappings for published services. |
| `44.60.12.15` | Broadcast. Not assigned. |

A `/29` has six usable addresses. One of those is the gateway, so five remain for hosts. Request a larger prefix if you need more hosts. The [addressing worksheet](../examples/addressing-worksheet.md) has a blank plan.

The tunnel `/32` is **not** taken from the routed subnet. Keep the two allocations distinct.

## How a packet reaches a LAN host

Inbound path, from a public Internet client to a LAN service:

1. The client sends a packet to the host's 44Net address, for example `44.60.12.10`.
2. Internet routers deliver that packet to a 44Net Connect PoP. Connect uses anycast, so the entry PoP may differ from the PoP you selected.
3. If needed, the Connect mesh forwards the packet to the PoP that holds your tunnel.
4. The PoP encrypts the packet in WireGuard and sends it to the gateway's WAN address, or to the NAT mapping created by the gateway's keepalive.
5. pfSense decrypts the packet on WG44NET.
6. The WG44NET firewall rules decide whether the new inbound connection is allowed.
7. pfSense routes the packet out LAN44 to the host.

Outbound path, including replies:

1. The LAN host sends the packet to its default gateway, the LAN44 address.
2. A LAN44 firewall rule policy-routes the traffic to the WG44NET gateway.
3. pfSense encrypts the packet and sends it to the Connect endpoint over WAN.
4. The selected Connect PoP decrypts the packet and forwards it to the Internet.

Return traffic for an inbound connection must follow that same tunnel path. If the reply left through WAN, the source address would be a 44Net address on a path that does not own that prefix. The reply would be dropped, and the inbound connection would fail.

## Why LAN44 traffic uses a full tunnel

A split tunnel that sends only `44.0.0.0/8` through WireGuard is enough to reach other 44Net hosts. It is not enough for this gateway.

Internet clients that open connections to your LAN hosts usually have ordinary public addresses, not 44Net addresses. Replies to those clients must still leave through Connect. Connect's own documentation notes that replies from a Connect address to public Internet clients need to use the tunnel.

This build therefore:

- Sets WireGuard `AllowedIPs` to `0.0.0.0/0` so the peer is allowed to carry any IPv4 destination.
- Policy-routes LAN44 traffic to the WireGuard gateway so those destinations actually use the tunnel.
- Leaves the pfSense default gateway on WAN so the firewall itself, and the WireGuard outer packets, still use the underlay.

`AllowedIPs` of `0.0.0.0/0` does not by itself steal the default route. In pfSense it means the peer may send and receive any IPv4 address. The routing table and firewall gateway setting decide what is sent.

## Why NAT is disabled for LAN44

A typical home firewall translates LAN hosts to one WAN address. That would hide the 44Net host addresses. Internet clients would never reach `44.60.12.10`; they would only see the tunnel `/32` or the underlay address.

This gateway therefore routes LAN44 addresses unchanged:

- No outbound NAT from LAN44 to WG44NET.
- No outbound NAT from LAN44 to WAN.
- No port forwards and no 1:1 NAT for published 44Net services.

pfSense automatic outbound NAT will translate traffic that leaves an assigned WireGuard interface. The build switches outbound NAT to Hybrid mode and adds **Do not NAT** rules for the LAN44 subnet.

The tunnel `/32` can still be used by the firewall itself, for example when you ping from pfSense with the WG44NET address as the source.

## DHCP

LAN hosts treat LAN44 like any other Ethernet LAN:

- DHCPDISCOVER on LAN44
- pfSense offers an address from the routed subnet
- The offer includes the LAN44 address as the default gateway
- DNS servers are the pfSense resolver or public resolvers you choose
- Optional DHCP option 26 advertises the tunnel MTU

Published services should use DHCP static mappings so the public address stays stable.

The DHCP server listens on LAN44 only. It does not serve WAN or MGMT in this design. The factory `192.168.1.0/24` LAN DHCP scope is removed or moved to MGMT before LAN44 goes into service.

## Gateways and routes

Four routing facts keep the tunnel and the subnet working together.

1. **Default IPv4 gateway = WAN.** If the default gateway is left at Automatic, pfSense may select the WireGuard interface and then lose the path to the Connect endpoint.
2. **WG44NET has its own gateway.** For a `/32` tunnel, pfSense uses the tunnel address itself as the gateway address. LAN44 policy-routing rules point at that gateway.
3. **The Connect endpoint stays on WAN.** If the endpoint address falls inside `44.0.0.0/8`, add a `/32` static route for that endpoint through the WAN gateway. Otherwise pfSense may try to reach the tunnel endpoint through the tunnel.
4. **LAN44 has no upstream gateway.** Setting an upstream gateway on LAN44 would make pfSense treat it as a WAN-type interface. LAN44 is an inside network.

Gateway monitoring on the WireGuard gateway is disabled. A `/32` WireGuard peer often does not answer the monitor probes pfSense expects, and a false "gateway down" event would break policy routing.

## Firewall

pfSense filters packets on the interface where they enter.

| Traffic | Enters on | What the rules do |
| --- | --- | --- |
| New Internet connection to a LAN host | WG44NET | Pass only published host/port pairs. Drop the rest. |
| LAN host browsing or replying | LAN44 | Pass, and force the WireGuard gateway. |
| DHCP from a LAN host | LAN44 | Allow to the firewall. |
| Admin GUI or SSH | MGMT | Allow from the management subnet only. |
| WireGuard outer packets | WAN | Stateful return traffic for the outbound tunnel. No inbound WAN publish is required. |

Rules belong on the assigned WG44NET tab, not only on the WireGuard group tab. Assigned-interface rules install `reply-to`, which sends replies back out the same tunnel. Group-tab rules are evaluated first and do not provide that return-path guarantee.

44Net Connect does not filter traffic to your addresses. Once the tunnel is up, any port you leave open is reachable from the Internet.

## MTU

WireGuard adds overhead. Connect configurations commonly use an MTU near `1380` or `1420`. LAN hosts that keep Ethernet MTU `1500` can complete small pings and still stall on HTTPS or file transfers.

This build sets:

- The WireGuard tunnel and WG44NET interface to the MTU in the Connect configuration
- The LAN44 interface and the Proxmox `vmbr44` bridge to that same MTU
- TCP MSS on WG44NET to MTU minus 40
- DHCP option 26 so clients that honor it adopt the same MTU

Windows clients often ignore DHCP option 26. Set the MTU on those hosts directly if large transfers stall.

## What encryption does and does not cover

WireGuard encrypts packets between pfSense and the Connect PoP. After the PoP, traffic is ordinary Internet traffic to and from the 44Net addresses. Connect does not provide anonymity, and it does not attach this gateway to the AMPRNet IPIP mesh.

## Failure behavior

| Failure | Effect |
| --- | --- |
| WAN down | Tunnel cannot reach the PoP. LAN44 hosts lose Internet and inbound service. |
| Tunnel down | Same as WAN down for LAN44, because LAN44 is policy-routed to WireGuard. |
| pfSense VM down | DHCP, routing, and inbound access stop for every LAN44 host. |
| A single LAN host down | Only that host's services stop. |

LAN44 is intentionally dependent on the tunnel. That dependency is what keeps public 44Net source addresses and inbound connections working.
