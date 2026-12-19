# Build checklist

Use this page as the ordered runbook. Each step points at the detailed document.

## Prepare

- [ ] Read [How the gateway works](docs/how-it-works.md)
- [ ] Confirm license, Portal, and lab requirements in [Prerequisites](docs/prerequisites.md)
- [ ] Start the [addressing worksheet](examples/addressing-worksheet.md)
- [ ] Confirm the home router is `192.168.0.1` and the home LAN is `192.168.0.0/24`

## Build

- [ ] Create Proxmox bridges and the pfSense VM ([1](docs/01-proxmox-pfsense.md))
- [ ] Install pfSense, disable checksum offload, install WireGuard ([1](docs/01-proxmox-pfsense.md))
- [ ] Verify the Portal callsign, create the Connect tunnel, request and attach the subnet ([2](docs/02-44net-connect.md))
- [ ] Finish the WireGuard tunnel and confirm a handshake ([3](docs/03-wireguard.md))
- [ ] Lock the default gateway to WAN ([4](docs/04-interfaces-gateways-routes.md))
- [ ] Assign WG44NET, create `WG44NET_GW`, and create LAN44 ([4](docs/04-interfaces-gateways-routes.md))
- [ ] Add **Do not NAT** rules for the LAN44 subnet ([4](docs/04-interfaces-gateways-routes.md))
- [ ] Enable DHCP on LAN44 and lease a test host ([5](docs/05-dhcp.md))
- [ ] Add WAN, WG44NET, LAN44, and MGMT firewall rules, including LAN44 policy routing ([6](docs/06-firewall.md))

## Prove

- [ ] Handshake, DHCP, outbound 44Net source address, inbound service, and GUI isolation ([7](docs/07-verification.md))
- [ ] Download a private pfSense configuration backup
- [ ] Remove temporary test rules and listeners

If a check fails, use [Troubleshooting](docs/08-troubleshooting.md) before changing keys or rebuilding the VM.
