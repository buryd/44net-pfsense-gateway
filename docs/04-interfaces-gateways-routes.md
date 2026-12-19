# 4. Interfaces, gateways, and routes

This step turns the working tunnel into a routed gateway. It assigns WG44NET, creates the WireGuard gateway, places the routed subnet on LAN44, locks the default route to WAN, and disables NAT for 44Net LAN traffic.

Official references:

- [Assign a WireGuard interface](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/assign.html)
- [WireGuard routing](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/routing.html)
- [Outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
- [Policy routing](https://docs.netgate.com/pfsense/en/latest/multiwan/policy-route.html)

Use the [worked example](../examples/worked-example.md) if you want numeric values beside each field.

## 4.1 Lock the default gateway to WAN

Do this before you assign the WireGuard interface.

1. Open **System > Routing > Gateways**.
2. Set **Default Gateway IPv4** to the WAN gateway, not **Automatic**. On this site that gateway is the home router, `192.168.0.1`.
3. If you use IPv6, set the IPv6 default gateway explicitly as well.
4. Save and apply.

If the default gateway stays Automatic, pfSense can select WG44NET as the default and then lose the path to the Connect endpoint.

## 4.2 Assign and address WG44NET

1. Open **Interfaces > Assignments**.
2. In **Available network ports**, select the WireGuard tunnel (`tun_wg0` or similar). The tunnel description is shown beside it.
3. Click **Add**.
4. Open the new OPT interface.
5. Check **Enable interface**.
6. Set **Description** to `WG44NET`.
7. Set **IPv4 Configuration Type** to **Static IPv4**.
8. Enter the tunnel IPv4 address and prefix `32`.
9. Set **MTU** to the Connect MTU.
10. Set **MSS** to the Connect MTU minus `40`. For MTU `1380`, MSS is `1340`.
11. Next to **IPv4 Upstream Gateway**, click **Add a new gateway**.
12. Name the gateway `WG44NET_GW`.
13. Set the gateway address to the same tunnel IPv4 address, without the prefix. A `/32` WireGuard client in pfSense uses its own tunnel address as the gateway address.
14. Leave **Default Gateway** unchecked on this gateway.
15. Click **Add**.
16. Save and apply.

Then edit the gateway:

1. Open **System > Routing > Gateways**.
2. Edit `WG44NET_GW`.
3. Check **Disable Gateway Monitoring**.
4. Save and apply.

## 4.3 Keep the Connect endpoint on WAN

Resolve the peer endpoint to an IPv4 address and record it.

If that address is inside `44.0.0.0/8`, add a host route before you send any 44Net traffic through the tunnel:

1. Open **System > Routing > Static Routes**.
2. Add a route:
   - **Destination network:** endpoint IPv4 `/32`
   - **Gateway:** WAN gateway
   - **Description:** `Connect endpoint via WAN`
3. Save and apply.

If the endpoint is a public non-44Net address, the WAN default route already covers it. Recheck this if the endpoint hostname later resolves to a different address.

## 4.4 Create LAN44

Three-NIC design:

1. Open **Interfaces > OPT1**, or whichever assignment is `vtnet2`.
2. Check **Enable interface**.
3. Set **Description** to `LAN44`.
4. Set **IPv4 Configuration Type** to **Static IPv4**.
5. Enter the first usable address of the routed subnet and the subnet prefix. Example: `44.60.12.9/29`.
6. Leave **IPv4 Upstream Gateway** set to **None**.
7. Set **MTU** to the Connect MTU.
8. Save and apply.

Two-NIC design:

1. Move administration to the Proxmox console or another path that does not depend on the current LAN address.
2. Open **Interfaces > LAN**.
3. Rename it `LAN44`.
4. Replace `192.168.1.1/24` with the first usable 44Net address and prefix.
5. Leave the upstream gateway empty.
6. Set MTU to the Connect MTU.
7. Save and apply.
8. Reconnect a workstation to `vmbr44`. It will not have a usable address until DHCP is configured in the next document. Use a temporary static 44Net address on the workstation if you need GUI access from LAN44.

Disable the factory LAN DHCP scope if it is still bound to the interface you just converted. Document 5 replaces it with the 44Net pool.

## 4.5 Confirm connected routes

1. Open **Diagnostics > Routes**.
2. Confirm the default route uses the WAN gateway.
3. Confirm the LAN44 subnet is a connected route on the LAN44 interface.
4. Confirm the tunnel `/32` is present on WG44NET.

At this point pfSense knows the LAN subnet. LAN hosts still need DHCP, policy routing, and firewall rules.

## 4.6 Disable outbound NAT for LAN44

LAN hosts must keep their 44Net source addresses.

1. Open **Firewall > NAT > Outbound**.
2. Set **Mode** to **Hybrid Outbound NAT**.
3. Save.
4. Add a rule at the top of the list:
   - **Interface:** `WG44NET`
   - **Address Family:** IPv4
   - **Protocol:** any
   - **Source:** LAN44 subnet
   - **Destination:** any
   - Check **Do not NAT**
   - **Description:** `No NAT for LAN44 via WG44NET`
5. Add a second rule:
   - **Interface:** `WAN`
   - **Source:** LAN44 subnet
   - **Destination:** any
   - Check **Do not NAT**
   - **Description:** `No NAT for LAN44 via WAN`
6. Save and apply.

The WAN rule is a safety catch. LAN44 traffic should never leave on WAN. If a policy-routing mistake occurs, this rule prevents pfSense from translating 44Net sources to the underlay address and creating a confusing half-working path.

Leave automatic NAT in place for any RFC1918 management network that still needs Internet access through WAN.

Do not create port forwards or 1:1 NAT mappings for LAN44 hosts. Those hosts already have public addresses.

## 4.7 Policy-route LAN44 through the tunnel

Static routes alone send traffic by destination. Inbound Internet connections need a stronger rule: every packet sourced from LAN44 and destined off-subnet must leave through WG44NET.

That policy is applied on firewall rules, so it is created in [document 6](06-firewall.md). The requirement is listed here because routing is incomplete without it:

- LAN44 pass rules that allow host traffic set **Gateway** to `WG44NET_GW`.
- A pass rule above those rules allows LAN44 hosts to reach the LAN44 subnet and the firewall itself with **no** policy gateway, so local DHCP, DNS, and GUI traffic stay on LAN44.
- After the rules exist, a LAN44 host default route points at the LAN44 gateway, and pfSense sends that host's Internet traffic into the tunnel.

## 4.8 Optional IPv6

If Connect issued an IPv6 tunnel address and you want IPv6 on this gateway:

1. Assign the IPv6 address on WG44NET.
2. Create `WG44NET_GW6` with the tunnel IPv6 address.
3. Keep the IPv6 default gateway on WAN unless you intend to tunnel all IPv6.
4. Add IPv6 firewall and DHCP rules that match the IPv4 policy.

Finish and verify IPv4 before adding IPv6.

## 4.9 What you should have now

- Default IPv4 gateway locked to WAN
- WG44NET enabled with the tunnel `/32`, MTU, MSS, and `WG44NET_GW`
- Gateway monitoring disabled on `WG44NET_GW`
- LAN44 enabled with the first usable address of the routed subnet
- Hybrid outbound NAT with **Do not NAT** rules for LAN44
- Endpoint `/32` via WAN if the endpoint address is in 44Net space
