# 6. Firewall rules

This step opens selected inbound connections from the public Internet to LAN44 hosts, lets those hosts use the tunnel, and keeps management access off the public addresses.

Official references:

- [WireGuard rules and NAT](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/rules.html)
- [Firewalling basics for 44Net](https://wiki.ampr.org/wiki/Firewalling_Basics)

44Net Connect does not filter traffic to your addresses. After the tunnel is up, the rules on this page are the security boundary.

## 6.1 Rule placement

Create tunnel rules on the assigned **WG44NET** tab.

- Assigned-interface rules install `reply-to`, which sends replies back through the tunnel.
- The WireGuard group tab is evaluated first and does not provide that return path.
- Remove or disable any broad pass rule on the WireGuard group tab before you rely on WG44NET rules.

pfSense filters on the interface where a packet enters:

- Internet packets toward LAN hosts enter on WG44NET.
- Packets from LAN hosts enter on LAN44.
- Administration packets enter on MGMT.

## 6.2 Aliases

Create these aliases first under **Firewall > Aliases**.

| Alias | Type | Contents |
| --- | --- | --- |
| `LAN44_NET` | Network | Routed subnet, for example `44.60.12.8/29` |
| `LAN44_HOSTS` | Hosts | Published host addresses |
| `RFC1918` | Networks | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| `MGMT_ADMINS` | Hosts or network | Management workstations on `192.168.1.0/24` |
| `WEB44` | Host | Example published host, `44.60.12.14` |

Add one host alias per published machine if that is clearer than a single list.

## 6.3 WAN rules

Leave the WAN tab at default deny for inbound connections.

This gateway initiates WireGuard to Connect. Do not publish the GUI, SSH, or LAN hosts on the WAN address.

If a later design requires inbound WireGuard on a public WAN, add a single UDP rule to the listen port. The client-style Connect tunnel in this guide does not need that rule.

## 6.4 WG44NET rules

These rules decide what the Internet may start toward the gateway and the LAN hosts.

Create them in this order:

1. **Pass ICMP to LAN44 during testing**
   - Action: Pass
   - Interface: WG44NET
   - Protocol: ICMP
   - Source: any
   - Destination: `LAN44_NET`
   - Description: `Test ICMP to LAN44`
2. **Pass each published service**
   - Action: Pass
   - Interface: WG44NET
   - Protocol: TCP, UDP, or TCP/UDP as required
   - Source: any, unless the service is limited to known clients
   - Destination: the host alias and port
   - Description: `Publish web44 HTTPS`
3. **Optional: pass ICMP to the tunnel address** if you want the `/32` to answer ping
4. Leave the implicit default deny in place for every other inbound packet

Example for the worked host:

| Action | Protocol | Destination | Port |
| --- | --- | --- | --- |
| Pass | TCP | `WEB44` | `80` |
| Pass | TCP | `WEB44` | `443` |

A lab host that must accept every inbound port can use one WG44NET pass rule with destination set to that host alias and protocol set to any. Prefer per-port rules for any host that will stay in service.

On each WG44NET pass rule, open advanced options and set **Maximum MSS** to the tunnel MTU minus `40` if you did not already set MSS on the interface.

Do not allow Internet sources to reach the pfSense GUI, SSH, or DNS Resolver on the tunnel `/32` or the LAN44 gateway address.

## 6.5 LAN44 rules

LAN44 rules have two jobs: allow local services, and force off-subnet traffic through WG44NET.

Create them in this order:

1. **Pass DHCP to the firewall**
   - Action: Pass
   - Protocol: UDP
   - Source: LAN44 subnet, or any if clients start from `0.0.0.0`
   - Destination: LAN44 address, port `67`
   - Description: `LAN44 DHCP`
   - Gateway: none
2. **Pass DNS to the firewall** if clients use the pfSense resolver
   - Protocol: TCP/UDP
   - Destination: LAN44 address, port `53`
   - Gateway: none
3. **Pass management from LAN44 only if you must administer from that LAN**
   - Destination: LAN44 address, ports `443` and optionally `22`
   - Prefer MGMT instead
   - Gateway: none
4. **Pass LAN44 to LAN44**
   - Source: LAN44 subnet
   - Destination: LAN44 subnet
   - Gateway: none
   - Description: `LAN44 local traffic`
5. **Reject LAN44 to RFC1918**
   - Action: Reject
   - Source: LAN44 subnet
   - Destination: `RFC1918`
   - Description: `Block LAN44 to private networks`
6. **Pass LAN44 Internet traffic through the tunnel**
   - Action: Pass
   - Protocol: any
   - Source: LAN44 subnet
   - Destination: any
   - Open **Display Advanced** and set **Gateway** to `WG44NET_GW`
   - Description: `LAN44 via WG44NET`

The local-traffic rule must sit above the policy-routed rule. Otherwise DHCP replies, DNS, and host-to-host traffic can be forced toward the tunnel.

The reject rule keeps 44Net hosts from using the gateway as a path into the management or home LAN. If a specific management flow is required, add a narrow pass rule above the reject.

After the last pass rule, unmatched LAN44 traffic is denied.

## 6.6 MGMT rules

1. Pass TCP `443` from `MGMT_ADMINS` to the MGMT address.
2. Pass TCP `22` from `MGMT_ADMINS` only if SSH is enabled.
3. Pass DNS and NTP from MGMT if those workstations use the firewall for those services.
4. Optionally pass MGMT to LAN44 so administrators can reach hosts without using a public path.
5. Deny MGMT sources that are not administrators.

Keep the factory anti-lockout rule until MGMT access is proven. Then restrict GUI access under **System > Advanced > Admin Access** if you want the GUI bound to MGMT only.

## 6.7 Host firewalls

A pass rule on pfSense delivers the packet to the LAN host. The host still needs its service listening and its own firewall open for that port.

During testing, confirm both layers. A closed host firewall looks the same as a missing pfSense rule from the Internet client's point of view.

## 6.8 Apply and review

1. Apply the firewall changes.
2. Open **Firewall > Rules** and review each tab.
3. Confirm WG44NET has no leftover allow-all rule.
4. Confirm the LAN44 Internet rule shows `WG44NET_GW` in the gateway column.
5. Confirm outbound NAT still shows the **Do not NAT** rules from document 4.

## 6.9 What you should have now

- WAN closed to unsolicited inbound traffic
- WG44NET default-deny, with explicit rules for test ICMP and each published service
- LAN44 able to use DHCP, DNS, local hosts, and the tunnel
- LAN44 blocked from RFC1918 unless you added a narrow exception
- GUI and SSH limited to MGMT
- Policy routing in place so LAN44 replies leave through the tunnel
