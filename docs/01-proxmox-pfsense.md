# 1. Proxmox and pfSense

This step creates the virtual networks, the pfSense VM, and a first administrative login. WireGuard and the 44Net subnet come later.

Official reference: [Virtualizing with Proxmox VE](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html).

## 1.1 Plan the Proxmox bridges

Use names that match your node. This guide uses:

| Bridge | Purpose | Bridge ports | MTU |
| --- | --- | --- | --- |
| `vmbrWAN` | pfSense WAN on the home LAN | Physical NIC toward the home router at `192.168.0.1` | `1500` |
| `vmbrMGMT` | pfSense administration on `192.168.1.0/24` | Isolated bridge, or a spare NIC | `1500` |
| `vmbr44` | 44Net LAN | Empty if only VMs will join; otherwise a spare physical NIC | Same as the Connect tunnel MTU |

The home router is `192.168.0.1`. Proxmox itself is usually already on `192.168.0.0/24`. Attach WAN to that same home-LAN bridge, often `vmbr0`. Keep MGMT on `192.168.1.0/24` and LAN44 on `vmbr44`. WAN and MGMT must not share `192.168.0.0/24`.

Create `vmbr44`:

1. In Proxmox, select the node and open **System > Network**.
2. Click **Create > Linux Bridge**.
3. Set **Name** to `vmbr44`.
4. Leave **Bridge ports** empty for a VM-only 44Net LAN. Add a spare NIC only if physical hosts must join.
5. Open **Advanced** and set **MTU** to the Connect tunnel MTU. If you do not have the Connect config yet, use `1380` and correct it later.
6. Add a comment such as `44Net LAN`.
7. Click **Create**, then **Apply Configuration**.

Create `vmbrWAN` the same way if WAN needs a dedicated bridge. Put the WAN-facing NIC in **Bridge ports**.

## 1.2 Upload the installer ISO

1. Download the Netgate Installer AMD64 ISO and its SHA-256 checksum.
2. Verify the checksum of the compressed download before you decompress it.
3. In Proxmox, open the ISO storage and upload the ISO.

## 1.3 Create the pfSense VM

1. Click **Create VM**.
2. **General:** set **Name** to `pfsense-44gw`.
3. **OS:** choose the installer ISO. Set **Guest OS Type** to **Other**.
4. **System:** leave machine `i440fx` and BIOS SeaBIOS for the simplest install. Enable **QEMU Guest Agent**.
5. **Disks:** bus **VirtIO Block**, size `32` GB. Enable **IO thread** if your storage supports it.
6. **CPU:** sockets `1`, cores `2`, type **host**.
7. **Memory:** `2048` MB. Leave ballooning off for a firewall VM.
8. **Network:** bridge `vmbrWAN`, model **VirtIO (paravirtualized)**.
9. Finish the wizard. Do not start the VM yet.

Add the remaining NICs:

1. Select the VM and open **Hardware**.
2. **Add > Network Device**, bridge `vmbrMGMT`, model **VirtIO**.
3. **Add > Network Device**, bridge `vmbr44`, model **VirtIO**.

Confirm the hardware list shows three VirtIO NICs and one VirtIO disk.

Two-NIC fallback: create WAN and LAN only. You will administer pfSense from the Proxmox console and, after cutover, from LAN44. Keep the console available.

## 1.4 Install pfSense

Installer screens can vary slightly by release. Follow the console prompts in this order:

1. Start the VM and open **Console**.
2. Accept the license and choose **Install**.
3. Assign WAN to the first VirtIO NIC, `vtnet0`, which is attached to the WAN bridge.
4. Configure WAN as a DHCP client. The home router at `192.168.0.1` will lease an address on `192.168.0.0/24` and become the WAN gateway.
5. Assign LAN to the second VirtIO NIC, `vtnet1`. In the three-NIC design this NIC becomes MGMT after install. Keep the factory LAN address `192.168.1.1/24`. That subnet does not overlap the home LAN.
6. Confirm the network configuration and wait for the installer to reach the Internet.
7. If the installer reports that the VM is not eligible for Plus, choose **Install CE**, or attach a Plus subscription if you have one.
8. Choose ZFS and GPT unless you have a reason to use UFS.
9. Select the current stable version and wait for the download to finish.
10. Reboot and disconnect the ISO.

The Netgate Installer needs Internet access on WAN during installation. Official walkthrough: [Installation Walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html).

## 1.5 Assign interfaces

After the reboot, the console may offer VLAN setup and interface assignment.

1. Type `n` to skip VLANs unless you already use tagged underlay networks.
2. Assign WAN = `vtnet0`.
3. Assign LAN = `vtnet1`.
4. If `vtnet2` is present, assign it as OPT1. You will rename it `LAN44` later.
5. Confirm the assignment.

If the installer already assigned WAN and LAN, use the console menu option to assign interfaces and add `vtnet2` as OPT1.

## 1.6 First login

Three-NIC design:

1. Attach a workstation to `vmbrMGMT`. A PC that only has an address on `192.168.0.0/24` cannot reach `192.168.1.1` unless you add a second NIC or use the Proxmox console.
2. Browse to `https://192.168.1.1`.
3. Log in with the factory credentials and change the password immediately.
4. Complete the setup wizard: hostname `gw44.localdomain` or your own name, timezone, and WAN as DHCP from the home router.
5. Leave LAN at `192.168.1.1/24`.

Then make MGMT the administrative network:

1. Open **Interfaces > LAN** if LAN is the management NIC.
2. Rename it to `MGMT`.
3. Keep the static address `192.168.1.1/24`.
4. Save and apply.
5. Confirm **Status > Interfaces** shows WAN with a `192.168.0.0/24` address and gateway `192.168.0.1`.
6. Open **Services > DHCP Server**, select the MGMT tab, and enable a small pool such as `192.168.1.100`–`192.168.1.150` if the management workstation needs DHCP.

Two-NIC design: stay on `https://192.168.1.1` until the LAN44 cutover in document 4. Perform later GUI work from a host on that temporary LAN, or from the Proxmox console plus a temporary port-forward if you must.

## 1.7 Baseline pfSense settings

Complete these before WireGuard:

1. **System > Advanced > Admin Access:** use HTTPS. Consider limiting the GUI to MGMT after that interface exists.
2. **System > Advanced > Networking:** confirm **Disable hardware checksum offload** is checked. Reboot if you change it. VirtIO guests need this.
3. **System > Advanced > Networking:** leave hardware TCP segmentation and large receive offload disabled.
4. **System > Package Manager:** update pfSense, then install:
   - `WireGuard`
   - `qemu-guest-agent`
5. **System > General Setup:** set DNS servers the firewall itself can reach on WAN, for example `1.1.1.1` and `9.9.9.9`. The Connect endpoint hostname must resolve before the tunnel can start.
6. **Services > NTP:** confirm the firewall clock is synchronized. WireGuard handshakes are sensitive to a badly wrong clock only in broader PKI cases, but logs and certificates still need correct time.
7. **Diagnostics > Backup & Restore:** download a configuration backup after the baseline is stable.

## 1.8 Confirm the underlay

From the pfSense GUI:

1. **Status > Interfaces:** WAN is up with an address on `192.168.0.0/24`.
2. **Diagnostics > Ping:** ping `192.168.0.1` with source WAN, then ping `1.1.1.1` with source WAN.
3. **Diagnostics > DNS Lookup:** resolve the Connect endpoint hostname after you have it. Until then, resolve `connect.44net.cloud`.

Do not continue until WAN can reach the Internet and resolve public names. The tunnel depends on that underlay.

## 1.9 What you should have now

- A running pfSense VM with WAN on `192.168.0.0/24` and gateway `192.168.0.1`
- MGMT at `192.168.1.1/24`, reachable from a workstation on `vmbrMGMT`
- A management path that will survive the LAN44 cutover
- `vmbr44` created, with MTU ready for the tunnel
- WireGuard and QEMU Guest Agent installed
- Hardware checksum offload disabled
- A baseline configuration backup
