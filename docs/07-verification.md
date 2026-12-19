# 7. Verification

Run these checks in order. A later test can fail because an earlier layer is incomplete.

Use a LAN44 test host and a second Internet vantage point that is not on your underlay network. A phone on cellular data is a practical outside client.

## 7.1 Underlay and tunnel

| Check | Where | Expected result |
| --- | --- | --- |
| WAN is up | Status > Interfaces | Address on `192.168.0.0/24`, gateway `192.168.0.1` |
| DNS works on the firewall | Diagnostics > DNS Lookup | Connect endpoint resolves |
| WireGuard handshake | Status > WireGuard | Recent handshake time |
| Connect dashboard | Tunnel page | Tunnel connected |
| Default route | Diagnostics > Routes | Default IPv4 route uses WAN |

From **Diagnostics > Ping**, ping `1.1.1.1` with source set to the WG44NET address. Success means the firewall itself can use the tunnel.

## 7.2 Addressing and DHCP

| Check | Expected result |
| --- | --- |
| LAN44 interface | First usable 44Net address, correct prefix, MTU equal to the tunnel |
| DHCP lease | Test host received a pool or static-mapping address |
| Host gateway | Default gateway is the LAN44 address |
| Host DNS | Resolver or public servers from the DHCP scope |
| Host MTU | Equal to the tunnel MTU, or path-MTU discovery succeeds |

On the test host:

```
ip addr
ip route
ping -c 3 <LAN44-gateway>
```

On Windows, use `ipconfig /all` and `route print`.

## 7.3 Outbound traffic from a LAN host

From the LAN44 test host:

```
ping -c 3 1.1.1.1
curl -4 https://ifconfig.me
```

Expected results:

- Ping succeeds.
- The reported public address is the host's 44Net address, not the tunnel `/32` and not the WAN underlay address.

If the reported address is the tunnel `/32`, outbound NAT is still translating LAN44. Recheck the **Do not NAT** rules.

If ping works by address and fails by name, fix DNS before continuing.

## 7.4 Return path and policy routing

From a LAN44 host, start a long ping to `1.1.1.1`. In pfSense, open **Diagnostics > States** and find that flow.

Expected result: the state leaves through WG44NET, not WAN.

Also confirm the LAN44 Internet pass rule still has gateway `WG44NET_GW`.

## 7.5 Inbound traffic from the Internet

On the LAN44 test host, allow ICMP if the host firewall blocks it. Keep the temporary WG44NET ICMP rule from document 6.

From the outside client:

```
ping <test-host-44-address>
```

Expected result: replies return, and the host sees the outside client's public address as the source.

Then publish a temporary listener if you want a TCP check:

On the LAN host:

```
nc -l -p 8080
```

On the outside client, after adding a temporary WG44NET pass rule for TCP `8080` to that host:

```
nc -vz <test-host-44-address> 8080
```

Remove the temporary listener and the temporary firewall rule after the test unless `8080` is a real service.

## 7.6 Published service

For each real service:

1. Confirm the host is listening on the 44Net address or on all addresses.
2. Confirm the host firewall allows the port.
3. Confirm WG44NET has a pass rule for that host and port.
4. From the outside client, connect to `host-44-address:port`.
5. Confirm an unpublished port on the same host fails.

## 7.7 Management isolation

From the outside client, try the pfSense GUI on:

- the tunnel `/32`
- the LAN44 gateway address
- a LAN host address, if you forwarded nothing and expect failure

All three should fail. The GUI should succeed from a MGMT workstation.

## 7.8 MTU

From a LAN44 host:

```
ping -c 3 -M do -s 1300 1.1.1.1
ping -c 3 -M do -s 1472 1.1.1.1
```

The first should succeed if the tunnel MTU is `1380` or higher. The second should fail once the path MTU is below 1500. If small HTTPS requests work and large transfers stall, lower MTU or MSS and retest.

On Windows, use `ping -f -l 1300 1.1.1.1`.

## 7.9 Backup

When the checks pass:

1. Open **Diagnostics > Backup & Restore**.
2. Download the configuration.
3. Store it offline. The file contains the WireGuard private key.

## 7.10 Acceptance checklist

- [ ] Handshake is stable
- [ ] LAN hosts receive 44Net DHCP leases
- [ ] Outbound Internet from a LAN host shows that host's 44Net address
- [ ] An outside client can reach a permitted host and port
- [ ] An outside client cannot reach an unpublished port
- [ ] An outside client cannot reach the pfSense GUI
- [ ] LAN44 traffic does not egress on WAN
- [ ] Configuration backup stored privately
