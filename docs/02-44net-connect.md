# 2. 44Net Connect

This step creates the Portal identity, the WireGuard tunnel, and the routed subnet that LAN hosts will use.

Official references:

- [44Net Connect](https://wiki.ampr.org/wiki/44Net_Connect)
- [Quick Start](https://wiki.ampr.org/wiki/44Net_Connect/Quick_Start)
- [Connect user guide](https://connect.44net.cloud/help/)

## 2.1 Create and verify the Portal account

1. Open https://portal.ampr.org/ and register.
2. Verify the email address.
3. Accept the current EULA.
4. Add your callsign and submit verification with a license document that shows your name, callsign, and issuing authority.
5. Wait until the callsign status is verified.

Connect will not issue production resources until the Portal identity is verified.

## 2.2 Sign in to Connect

1. Open https://connect.44net.cloud/.
2. Sign in with the Portal account.
3. Bookmark the dashboard. Tunnel configs and subnet attachments live here, not in the Portal.

## 2.3 Generate the gateway keypair on pfSense

Create the keypair on the firewall so the private key never has to be copied from a downloaded config.

1. In pfSense, open **VPN > WireGuard > Tunnels**.
2. Click **Add Tunnel**.
3. Check **Enable Tunnel**.
4. Set **Description** to `tun_44connect`.
5. Leave **Listen Port** at the default unless you have a reason to change it. This gateway initiates the session.
6. Click **Generate** to create the keypair.
7. Copy the **Public Key**. Leave the private key on this page.
8. Save the tunnel if the GUI requires a save before you leave. If you have not yet received the tunnel address, you can save with the keys only and add the address later.

If your pfSense release will not save a tunnel without an address, generate the keys, copy the public key, and finish the tunnel in document 3 after Connect issues the address.

## 2.4 Request the tunnel

1. In Connect, open **My Resources > Tunnels**.
2. Request a new tunnel.
3. Choose the region and PoP closest to the gateway.
4. Name the tunnel, for example `pfsense-44gw`.
5. Paste the pfSense public key into the tunnel public-key field.
6. Create a pre-shared key if you want the extra shared secret. Store it with the same care as the private key.
7. Leave additional routed networks empty for now if the subnet is not approved yet.
8. Create the tunnel and open its WireGuard configuration.

If the downloaded config shows `REPLACE_WITH_YOUR_PRIVATE_KEY`, that is expected. The private key is already on pfSense.

Record these values on the worksheet:

- Tunnel IPv4 address. Use a `/32` on pfSense even if a Connect screen shows a larger prefix.
- Tunnel IPv6 address, if you plan to configure IPv6 later
- MTU
- Peer public key
- Peer endpoint and port
- Persistent keepalive
- Pre-shared key, if present

## 2.5 Request the routed subnet

1. In Connect, open **My Resources > Networks**.
2. Request a network allocation.
3. Name the network, for example `lan44-lab`.
4. Choose the smallest prefix that fits the host plan. A `/29` is a practical first allocation.
5. Justify the request as a gateway subnet for amateur radio hosts, experiments, or services.
6. Submit the request and watch **My Requests** until it is approved.

Requests up to `/28` are commonly approved automatically. Larger prefixes need more justification.

When the allocation appears, record:

- Subnet CIDR
- Network address
- First usable address, which becomes the LAN44 gateway
- Remaining usable addresses
- Broadcast address

## 2.6 Attach the subnet to the tunnel

1. Open **My Resources > Tunnels** and edit the gateway tunnel.
2. Under the additional-networks / routing section, set routing to **Static**.
3. Select the approved subnet.
4. Save the tunnel.
5. Download or copy the updated WireGuard configuration and confirm that the tunnel is still associated with that subnet.

Connect must route the subnet to this tunnel. A subnet that exists in the dashboard but is not attached will not reach LAN hosts.

## 2.7 Read the configuration carefully

A Connect config looks like this:

```
[Interface]
PrivateKey = REPLACE_WITH_YOUR_PRIVATE_KEY
Address = 44.60.12.1/32
MTU = 1380

[Peer]
PublicKey = <connect-pop-public-key>
Endpoint = <pop-hostname>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Notes for this gateway:

- The interface address is the tunnel `/32`, not the LAN subnet.
- `AllowedIPs = 0.0.0.0/0` is the correct peer setting for a gateway that must answer Internet clients.
- Keep the MTU from the config. Do not assume `1420` if Connect specified a different value.
- If IPv6 is present, you may add it later. Finish IPv4 first.

## 2.8 What you should have now

- Verified Portal account
- Connect tunnel whose public key matches pfSense
- Approved routed subnet attached to that tunnel
- Worksheet filled with tunnel, peer, MTU, and subnet values
- No private key stored in this repository or in a public gist
