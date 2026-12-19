# 3. WireGuard tunnel

This step finishes the pfSense tunnel, adds the Connect peer, and confirms a handshake. Interface assignment and LAN routing are in the next document.

Official references:

- [44Net Connect on pfSense](https://wiki.ampr.org/wiki/44Net_Connect/pfSense)
- [44Net Connect pfSense Quick Start](https://wiki.ampr.org/wiki/44Net_Connect/Quick_Start/PFsense)
- [Configure a WireGuard tunnel](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/configure.html)

## 3.1 Finish the tunnel

1. Open **VPN > WireGuard > Tunnels**.
2. Edit `tun_44connect`.
3. Confirm the tunnel is enabled.
4. Confirm the private key is the key whose public key you pasted into Connect.
5. Under **Interface Addresses**, add the tunnel IPv4 address with prefix `32`.
6. If you are configuring IPv6 now, add the Connect IPv6 address with the prefix from the config.
7. If the tunnel form has an MTU field, enter the Connect MTU.
8. Save the tunnel.

Use `/32` for the IPv4 tunnel address. The routed subnet is configured on LAN44, not on the tunnel.

## 3.2 Add the Connect peer

1. Edit the same tunnel and click **Add Peer**.
2. Check **Enable**.
3. Set **Tunnel** to `tun_44connect`.
4. Set **Description** to the Connect PoP name.
5. Uncheck **Dynamic Endpoint**. The Connect endpoint is fixed.
6. Enter the endpoint hostname or address from the config.
7. Enter the endpoint port.
8. Paste the Connect peer **Public Key**.
9. If the config includes `PresharedKey`, paste it into **Pre-shared Key**.
10. Set **Keep Alive** to the `PersistentKeepalive` value, commonly `25`.
11. Under **Allowed IPs**, add `0.0.0.0/0`.
12. If you configured IPv6, add `::/0` as a second Allowed IPs row.
13. Save the peer.

Keepalive is required when the gateway is behind NAT or CGNAT. It keeps the underlay mapping open so Connect can send inbound packets back to the gateway.

## 3.3 Enable WireGuard

1. Open **VPN > WireGuard > Settings**.
2. Check **Enable WireGuard**.
3. Save.
4. Apply changes if a banner asks you to.

## 3.4 Confirm the handshake

1. Open **Status > WireGuard**.
2. Expand `tun_44connect`.
3. Confirm the peer shows a recent handshake.
4. In the Connect dashboard, confirm the tunnel shows as connected.

A handshake proves the keys, endpoint, and underlay path. It does not prove that LAN hosts can pass traffic. Interface assignment, routes, NAT, and firewall rules still have to be built.

## 3.5 WAN firewall note

This gateway initiates WireGuard toward Connect and refreshes the session with keepalive. You do not need to publish the WireGuard listen port on WAN for that client role.

Leave WAN default-deny. Do not add a WAN rule that exposes the pfSense GUI, SSH, or LAN hosts on the underlay address.

## 3.6 If the handshake fails

Check these before changing keys:

- WAN can resolve and reach the endpoint hostname
- **Dynamic Endpoint** is unchecked
- Endpoint host, port, and keepalive match the Connect config
- The public key in Connect is the pfSense tunnel public key
- The peer public key in pfSense is the Connect `[Peer] PublicKey`
- The pre-shared key matches on both sides, or is empty on both sides
- The system clock is correct

More cases are in [Troubleshooting](08-troubleshooting.md).

## 3.7 What you should have now

- Enabled WireGuard tunnel with the Connect `/32`
- Peer with static endpoint, keepalive, and `AllowedIPs` `0.0.0.0/0`
- Recent handshake in pfSense and a connected state in the Connect dashboard
