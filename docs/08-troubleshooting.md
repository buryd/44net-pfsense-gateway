# 8. Troubleshooting

Start with the earliest failing check in [Verification](07-verification.md). Change one thing at a time.

## Tunnel will not handshake

| Symptom | What to check |
| --- | --- |
| No handshake | WAN has a `192.168.0.0/24` address, can ping `192.168.0.1`, DNS works, endpoint host and port match, keepalive is set |
| Handshake then drop | NAT timeout on the underlay router; confirm keepalive is `25` or the Connect value |
| Peer rejected | Public keys swapped, pre-shared key mismatch, Connect still showing the old gateway public key |
| Works on a laptop, fails on pfSense | **Dynamic Endpoint** still checked, or the tunnel address was entered as `/24` instead of `/32` |

Useful pfSense pages: **Status > WireGuard**, **Diagnostics > Ping** to the endpoint from WAN, **Diagnostics > DNS Lookup**.

## Handshake works, firewall itself cannot ping out the tunnel

- WG44NET is assigned, enabled, and addressed with the tunnel `/32`
- `WG44NET_GW` exists and monitoring is disabled
- A WG44NET or WireGuard rule allows the firewall's own test traffic, or you are testing from a LAN host instead
- Outbound policy is not required for traffic sourced from the firewall itself; the firewall uses its routing table
- If you added 44Net static routes for a split-tunnel experiment, confirm the Connect endpoint is not being routed into the tunnel

## Handshake works, LAN host has no DHCP lease

- The host NIC is on `vmbr44`
- LAN44 is enabled and uses the routed subnet
- DHCP is enabled on the LAN44 tab, and the pool is inside that subnet
- The factory `192.168.1.0/24` scope is not still bound to this interface
- DHCP Relay is off
- The LAN44 DHCP pass rule exists if you replaced the automatic rules
- Kea has bound to the interface; check **Status > DHCP Leases** and the DHCP log

## LAN host has an address but no Internet

- Default gateway on the host is the LAN44 address
- LAN44 Internet rule is present and uses gateway `WG44NET_GW`
- Local LAN44 and DHCP rules sit above that policy-routed rule
- **Do not NAT** rules match the LAN44 subnet on WG44NET
- `WG44NET_GW` is up
- DNS works when you query by address first

If `curl https://ifconfig.me` shows the tunnel `/32`, NAT is still on. If it shows the WAN address, policy routing is missing and traffic is leaking out the underlay.

## Outbound works, inbound fails

- The subnet is attached to the tunnel in the Connect dashboard
- The outside client is using the LAN host address, not the tunnel `/32`
- WG44NET has a pass rule for that host and port
- Rules are on the WG44NET tab, not only on the WireGuard group tab
- The host service is listening, and the host firewall allows the port
- Replies are policy-routed back through WG44NET
- You are testing from outside your underlay network

A common failure is a successful outbound test followed by an inbound test from another machine on the same home LAN. That path never enters Connect. Use cellular data or another external network.

## Ping works, web pages stall

This is almost always MTU or MSS.

- Connect MTU is set on the WireGuard tunnel, WG44NET, LAN44, and `vmbr44`
- MSS is MTU minus `40`
- DHCP option 26 is set
- Windows hosts have a manual MTU if they ignore option 26
- After a reboot, recheck that the WG44NET MTU is still the configured value

## Tunnel died after routes were added

- Default gateway is still WAN
- If the Connect endpoint is a 44Net address, the endpoint `/32` route through WAN is present
- The endpoint hostname still resolves to the address used in that route

## GUI lockout after LAN cutover

- Use the Proxmox console
- Restore MGMT or the previous LAN address from the console menu if needed
- Keep a configuration backup from before the cutover

## Connect shows the tunnel up, LAN hosts are unreachable

- Subnet attachment was saved on the tunnel
- LAN44 prefix matches the allocation exactly
- No overlapping route on the Proxmox node or a downstream switch is stealing the prefix
- pfSense is actually forwarding: LAN44 and WG44NET are both up

## Logs and packet captures

- **Status > System Logs > Firewall** shows which rule passed or blocked a test packet
- **Diagnostics > Packet Capture** on WG44NET shows decrypted tunnel traffic
- **Diagnostics > Packet Capture** on WAN shows only encrypted UDP to the Connect endpoint
- **Diagnostics > States** shows whether a LAN44 flow egresses on WG44NET

When you ask for help, include the source address, destination address, protocol, port, and the verification step that failed. Do not paste private keys or a full `config.xml`.
