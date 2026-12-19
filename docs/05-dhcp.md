# 5. DHCP server

LAN hosts receive their public 44Net addresses from pfSense. This step replaces any leftover RFC1918 scope on the 44Net interface and publishes gateway, DNS, and MTU options.

Official reference: [DHCPv4 Server](https://docs.netgate.com/pfsense/en/latest/services/dhcp/ipv4.html).

## 5.1 Choose the DHCP backend

1. Open **System > Advanced > Networking**.
2. Note whether the DHCP backend is **Kea** or **ISC**.
3. For a new build, Kea is the current default on recent pfSense releases.

The pool, gateway, and DNS settings are the same on both backends. Custom MTU option entry differs, and that difference is covered below.

## 5.2 Enable DHCP on LAN44

1. Open **Services > DHCP Server**.
2. Select the **LAN44** tab. If you converted the factory LAN, this may still be labeled **LAN** until the interface rename is reflected.
3. Check **Enable DHCP server on LAN44 interface**.
4. Confirm the displayed subnet is the routed 44Net prefix.
5. Set the address pool to the usable host range, excluding:
   - the network address
   - the LAN44 gateway address
   - the broadcast address
   - any addresses you want to reserve outside the dynamic pool
6. Leave **Gateway** empty. pfSense then advertises the LAN44 interface address.
7. Set **DNS Servers** or leave them empty:
   - Empty: clients receive the pfSense address and use the DNS Resolver
   - Filled: clients receive the resolvers you enter, for example `1.1.1.1` and `9.9.9.9`
8. Set **Domain Name** to a local name such as `lan44.example` if you want one.
9. Leave lease times at the defaults unless you have a reason to change them.
10. Save.

Example for `44.60.12.8/29` with gateway `44.60.12.9`:

| Field | Value |
| --- | --- |
| Range from | `44.60.12.10` |
| Range to | `44.60.12.13` |
| Gateway | empty |
| Static mapping host | `44.60.12.14` |

Do not include the gateway address in the pool.

## 5.3 Advertise the tunnel MTU

Set DHCP option 26 (`interface-mtu`) to the Connect MTU so clients that honor it avoid 1500-byte packets.

ISC backend:

1. On the LAN44 DHCP tab, open **Additional BOOTP/DHCP Options**.
2. Add a custom option:
   - **Number:** `26`
   - **Type:** unsigned 16-bit integer
   - **Value:** the Connect MTU, for example `1380`
3. Save.

Kea backend:

1. On the LAN44 DHCP tab, find **Custom Configuration**.
2. Enter:

```json
{
  "option-data": [
    {
      "name": "interface-mtu",
      "data": "1380"
    }
  ]
}
```

3. Replace `1380` with your Connect MTU.
4. Save.

Windows clients often ignore option 26. If a Windows host can ping but stalls on large transfers, set that host's interface MTU to the same value.

Also set the Proxmox `vmbr44` MTU and the LAN44 interface MTU to this value, as in documents 1 and 4.

## 5.4 Add static mappings for published hosts

A public service should keep the same 44Net address after a reboot.

1. On the LAN44 DHCP tab, add a static mapping.
2. Enter the host MAC address.
3. Enter an address inside the subnet and outside, or inside, the dynamic pool. An address outside the pool is easier to audit.
4. Enter a hostname.
5. Save and apply.

Record each mapping on the worksheet. Firewall rules in the next document refer to these addresses.

## 5.5 Disable leftover scopes

1. If MGMT has its own DHCP scope, leave that scope on RFC1918 space.
2. If any tab still serves `192.168.1.0/24` on the 44Net interface, disable it.
3. Confirm **Services > DHCP Relay** is disabled. Relay and the DHCP server cannot run together.

## 5.6 Attach a test host

1. Create a VM or container with its NIC on `vmbr44`.
2. Leave the guest NIC on DHCP.
3. Start the guest and confirm it received:
   - an address from the LAN44 pool
   - mask matching the routed prefix
   - default gateway equal to the LAN44 address
   - the DNS servers you configured
4. In pfSense, open **Status > DHCP Leases** and confirm the lease.

If the guest received no lease, see [Troubleshooting](08-troubleshooting.md).

## 5.7 What you should have now

- DHCPv4 enabled only for the intended interfaces
- LAN44 pool inside the routed subnet, excluding network, gateway, and broadcast
- Gateway and DNS options that match the design
- MTU option configured, with a note for clients that ignore it
- Static mappings for every host that will publish a service
- At least one test host with a 44Net lease
