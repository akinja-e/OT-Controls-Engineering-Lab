# Phase 1a, Step 2: Create the Isolated `lab-bas` Network

> Simulated, isolated lab. This network exists only inside your laptop.

## 1. Objective
Create a virtual switch for the BAS zone (10.10.30.0/24) where the laptop has address **10.10.30.5**. Later, VAV-101 will listen on this address and the Windows/YABE VM will join this switch at 10.10.30.20.

## 2. Theory
- **Virtual bridge:** libvirt creates a software switch on the host, a Linux *bridge* (here named `virbr-bas`). VMs plug their virtual network cards into it like cables into a switch. The host also gets an interface on it, with an IP address, so host programs (VAV-101) can talk to VMs.
- **Isolated vs NAT:** the `default` network has a `<forward mode="nat"/>` line, so traffic is routed out to the internet. `lab-bas` has **no `<forward>` element**, which in libvirt means *isolated*: VMs can reach the host and each other, nothing else, and the internet cannot reach them.
- **Why static addresses, no DHCP:** in BAS and OT networks, controllers normally have fixed (static) IPs so that supervisors and tools always find them at the same address. We set addresses by hand and document them in the IP plan.
- **Why the host is .5:** `.1` is reserved for pfSense, which becomes the gateway in Phase 1b.
- **Why one segment:** BACnet discovery (Who-Is) is a broadcast and broadcasts do not cross routers. YABE and VAV-101 must share this segment for the first milestone (decision D-008).

## 3. Real-world application
In buildings, BAS controllers usually sit on their own VLAN or physically separate network, separated from the corporate IT network. That is exactly what we are modelling: the BAS zone is a separate segment with fixed addresses.

## 4. Prerequisites
- Step 1 verified ✔ (libvirt active, `default` network active, virt-host-validate passed)

## 5. Step-by-step

### 5.1 Write the network definition file

> **Fish shell users:** heredocs don't work in fish. Simplest fish-safe way to create the file:
> ```
> mkdir -p libvirt
> printf '%s\n' '<network>' '  <name>lab-bas</name>' '  <bridge name="virbr-bas" stp="on" delay="0"/>' '  <dns enable="no"/>' '  <ip address="10.10.30.5" netmask="255.255.255.0"/>' '</network>' > libvirt/lab-bas.xml
> ```

Create the file inside your repo's `01-...` IT infrastructure folder (keeping infrastructure as files in Git is called *infrastructure as code*), e.g. in a `libvirt/` subfolder:
```bash
mkdir -p libvirt
nano libvirt/lab-bas.xml
```
Paste this, then save (Ctrl+O, Enter) and exit (Ctrl+X):
```xml
<network>
  <name>lab-bas</name>
  <bridge name="virbr-bas" stp="on" delay="0"/>
  <dns enable="no"/>
  <ip address="10.10.30.5" netmask="255.255.255.0"/>
</network>
```
| Line | Meaning |
|---|---|
| `<name>lab-bas</name>` | The name libvirt and virt-manager show |
| `<bridge name="virbr-bas" .../>` | Name of the virtual switch on the host (max 15 characters). `stp` = Spanning Tree Protocol, prevents switching loops; `delay="0"` = forward traffic immediately |
| `<dns enable="no"/>` | Don't run libvirt's DNS server on this network. Keeps it minimal and keeps Wireshark captures clean for BACnet work |
| `<ip address="10.10.30.5" netmask="255.255.255.0"/>` | The host's address on this switch, in a /24 subnet (10.10.30.0 to 10.10.30.255) |
| *(no `<forward>`)* | Isolated: no routing to any other network or the internet |
| *(no `<dhcp>`)* | No automatic addresses; everything is static |

### 5.2 Register, start and autostart the network
```bash
virsh -c qemu:///system net-define libvirt/lab-bas.xml
virsh -c qemu:///system net-start lab-bas
virsh -c qemu:///system net-autostart lab-bas
```
- `net-define` stores the definition permanently in libvirt (it is now "persistent").
- `net-start` creates the bridge and assigns 10.10.30.5 now.
- `net-autostart` brings it up whenever libvirtd starts (every boot).

## 6. Verification (paste me the output)
```bash
virsh -c qemu:///system net-list --all
ip -br addr show virbr-bas
ip route | grep 10.10.30
ping -c 3 10.10.30.5
```

## 7. Expected output
- `net-list`: `lab-bas   active   yes   yes` alongside `default`.
- `ip -br addr show virbr-bas`: `virbr-bas` with `10.10.30.5/24`. The state may show **DOWN** or **NO-CARRIER** because no VM is plugged in yet. That is normal; it changes to UP when the first VM attaches.
- `ip route`: a line like `10.10.30.0/24 dev virbr-bas proto kernel scope link src 10.10.30.5`. This is a *connected route*: the kernel knows 10.10.30.x is reachable directly on that bridge.
- `ping`: 3 replies (you are pinging your own address on the bridge, proving it is configured).

## 8. Troubleshooting
| Symptom | Likely cause | Fix |
|---|---|---|
| `net-define` error parsing XML | Typo, missing `/` or quote | Compare with the file above; `cat libvirt/lab-bas.xml` and send it to me |
| `net-start` says the address/network overlaps or is in use | 10.10.30.0/24 already used on your laptop (e.g. home Wi-Fi or a VPN) | Run `ip -br addr` and send me the output; we would pick another range and update the IP plan |
| `net-start` fails mentioning firewall/nftables | Host firewall backend issue | Send `journalctl -u libvirtd -b --no-pager \| tail -30` |
| `ip -br addr show virbr-bas`: "Device does not exist" | Network not started | `net-start lab-bas` and check its output |

## 9. Interview angle
"I created an isolated virtual network for the BAS zone with static addressing, defined as an XML file in Git. It has no forwarding, so the simulated controllers cannot reach or be reached from the internet. I kept discovery tools and the controller on one segment because BACnet Who-Is uses broadcasts, which don't cross routers without a BBMD."
