# 9. Operations

## Daily checks

- **Status > WireGuard** shows a recent handshake
- **Status > Gateways** shows WAN online
- **Status > DHCP Leases** shows the expected LAN44 hosts
- Published services still answer from an outside client after any firewall change

## Add a LAN host

1. Attach the host NIC to `vmbr44`.
2. Use DHCP, or add a static mapping if the host will publish a service.
3. Confirm the lease, gateway, and outbound public address.
4. Leave inbound ports closed until a WG44NET rule is added.

## Publish a service

1. Give the host a static mapping.
2. Start the service and open the host firewall for that port.
3. Add a WG44NET pass rule for that host, protocol, and port.
4. Test from an outside client.
5. Record the host and port on the worksheet.

Remove the rule when the service is retired.

## Change the routed subnet

1. Request or select the new allocation in Connect.
2. Attach it to the tunnel and save.
3. Update LAN44, DHCP, aliases, static mappings, and firewall destinations.
4. Renew host leases.
5. Retest outbound and inbound paths.

## Rotate WireGuard keys

1. Generate a new keypair on pfSense, or follow the current Connect key-rotation procedure.
2. Update the public key in Connect.
3. Confirm a new handshake.
4. Download a fresh pfSense configuration backup.

If Connect issued a pre-shared key, rotate that value on both sides in the same change window.

## Updates

1. Read the pfSense and WireGuard package release notes.
2. Download a configuration backup.
3. Snapshot the VM in Proxmox if you use snapshots.
4. Update pfSense, then the WireGuard package if it is separate.
5. Reboot if the update requires it.
6. Recheck handshake, MTU, DHCP, outbound address, and one inbound service.

Proxmox updates are independent. Reboot the node only after the pfSense VM is shut down cleanly through the guest agent or the pfSense GUI.

## Backups

| Item | Contains secrets | Where to keep it |
| --- | --- | --- |
| pfSense `config.xml` | Yes, including the WireGuard private key | Offline, encrypted storage |
| Proxmox VM backup | Yes | Private backup storage |
| Connect config download | Yes | Private storage, not this repository |
| This documentation | No, if you left the examples unchanged | Git |

After every material change, download a new pfSense backup.

## Monitoring ideas

- Alert if the WireGuard handshake is older than a few minutes
- Alert if WAN or `WG44NET_GW` is down
- Periodically fetch a published service from outside the underlay network
- Watch pfSense firewall logs for unexpected WG44NET passes

## Decommission

1. Remove published DNS names.
2. Stop LAN44 services.
3. Disable the Connect tunnel.
4. Release or retain the subnet according to current ARDC / Connect practice.
5. Destroy or archive backups that contain keys, according to your retention policy.
