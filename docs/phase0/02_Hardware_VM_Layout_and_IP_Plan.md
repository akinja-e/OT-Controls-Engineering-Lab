# Hardware Inventory, VM Layout and IP Addressing Plan

_Draft, 2026-12-01. Simulated, isolated lab only._

## 1. Hardware inventory

| Item | Detail | What it means for the lab |
|---|---|---|
| Laptop | HP Pavilion Gaming 15-dk1xxx | KVM host |
| CPU | Intel Core i5-10300H, 4 cores / 8 threads, VT-x enabled | CPU is the tightest resource. Plenty for this lab, but avoid running every VM *and* heavy builds at once |
| RAM | 31 GiB (+ zram swap) | Comfortable for all planned VMs at once |
| Disk 1 | `nvme0n1` 954 GB NVMe SSD, ~941 GB free | VM disks live here (fast) |
| Disk 2 | `sda` 931 GB HDD (ROTA=1) | ISOs, VM backups and exported snapshots |
| KVM | `/dev/kvm` present | Hardware virtualization works |
| OS | CachyOS Linux (Arch-based) | Host for Python, BACpypes3, Mosquitto, Wireshark |
| ESP32 dev board | Owned | Phase 5 sensor node |
| DS18B20 probes ×3, 4.7 kΩ resistor, breadboard, jumpers, USB data cable | _Confirm which are owned_ | Phase 5 |

**Verdict:** this laptop can run the entire lab. No extra hardware purchase is needed.

## 2. Where each component runs

Rule of thumb: Linux-native tools run on the CachyOS host (or a small Linux VM when we want them on their own network segment). Windows-only tools run in Windows VMs.

| Component | Runs on | When |
|---|---|---|
| VAV-101 (Python + BACpypes3) | Host, in a Python venv | Phase 3 |
| Mosquitto MQTT broker | Host | Phase 5 |
| Wireshark | Host **and** Windows client (capture from either side) | Phase 4 |
| YABE | Windows client VM | Phase 4 |
| pfSense CE | VM | Phase 1b |
| Windows Server (AD, DNS, DHCP, GPO) | VM | Phase 1b |
| GLPI | Small Linux VM | Phase 1b |
| OpenPLC, Ignition Maker | Linux "SCADA" VM | Phase 7 |
| PostgreSQL, Grafana, Python services | Linux "data" VM (or host at first) | Phase 8 |

## 3. VM sizing (proposed)

| VM | vCPU | RAM | Disk (qcow2, thin) | Needed for first milestone? |
|---|---|---|---|---|
| `win-client` (Windows 11, YABE, Wireshark) | 2 | 6 GB | 80 GB | **Yes** |
| `pfsense` | 1 | 1 GB | 16 GB | No |
| `win-server` (DC: AD/DNS/DHCP) | 2 | 4 GB | 80 GB | No |
| `glpi` (Debian/Ubuntu server) | 1 | 2 GB | 20 GB | No |
| `scada` (OpenPLC + Ignition) | 2 | 6 GB | 40 GB | No |
| `data` (PostgreSQL + Grafana + services) | 2 | 4 GB | 40 GB | No |
| **All running at once** | 10 (overcommitted, fine for light loads) | **23 GB** | ~276 GB allocated | |

That leaves ~8 GB for CachyOS itself, VAV-101, Mosquitto and Wireshark. In practice you will rarely run all six at once; you will start the VMs for the phase you are working on.

**vCPU note:** a vCPU is a virtual CPU thread. Assigning 10 vCPUs on an 8-thread CPU is "overcommitting". It works because most VMs are idle most of the time, but if everything is busy, everything slows down.

**Requirements to verify before each install** (I will check current vendor docs at that step, not from memory):
- Windows 11 needs TPM 2.0 and Secure Boot. In KVM that means the OVMF (UEFI) firmware and an emulated TPM (`swtpm`). virt-manager supports both.
- Windows licensing: Windows Server evaluation is 180 days; Windows 11 Enterprise evaluation has its own (shorter) period. Exact terms to be confirmed before download.
- Minimum specs for pfSense CE and Ignition Maker Edition.

## 4. Storage plan
- VM disks: NVMe, default libvirt location (`/var/lib/libvirt/images`).
- ISOs and backups: the HDD (`sda`). It is not mounted yet; we will mount it during Phase 1 setup.
- **To check:** CachyOS often installs with the **btrfs** filesystem. VM disk images on btrfs can perform poorly because of copy-on-write. Run `findmnt -no FSTYPE /` (read-only) and tell me the result; if it says `btrfs` we will disable copy-on-write on the images folder before creating any VM disk.

## 5. Network zones and IP addressing plan

Each zone is its own /24 subnet (256 addresses; 254 usable). In Phase 1b each zone becomes a separate libvirt network with pfSense routing between them. Address `.1` in every zone is reserved for the pfSense gateway.

| Zone | Subnet | Gateway (pfSense) | Purpose |
|---|---|---|---|
| Management | 10.10.10.0/24 | 10.10.10.1 | Admin access to pfSense and VMs |
| IT | 10.10.20.0/24 | 10.10.20.1 | Windows Server, Windows client (domain), GLPI |
| BAS | 10.10.30.0/24 | 10.10.30.1 | VAV-101 and future BACnet devices, YABE access |
| SCADA | 10.10.40.0/24 | 10.10.40.1 | Ignition, data services |
| Field | 10.10.50.0/24 | 10.10.50.1 | OpenPLC, wet-well simulator |
| ESP32 Wi-Fi | _TBD in Phase 5_ | | Isolated hotspot or lab SSID, never a home/production network shared with untrusted devices |

### Static address reservations (initial)

| Host | Zone | Address |
|---|---|---|
| CachyOS host on BAS network (runs VAV-101) | BAS | 10.10.30.5 |
| `win-client` BAS interface | BAS | 10.10.30.20 |
| `win-server` (DC, DNS, DHCP) | IT | 10.10.20.10 |
| `win-client` IT interface | IT | 10.10.20.20 (later via DHCP reservation) |
| `glpi` | IT | 10.10.20.30 |
| `scada` | SCADA | 10.10.40.10 |
| `data` | SCADA | 10.10.40.20 |
| `scada` field interface / OpenPLC | Field | 10.10.50.10 |

### First milestone network (Phase 1a)
```
   CachyOS host ── virbr "lab-bas" (isolated libvirt network, 10.10.30.0/24, no DHCP, no internet)
     10.10.30.5                │
     VAV-101 UDP 47808         │
                               └── win-client 10.10.30.20  (YABE, Wireshark)
```
- One flat segment so BACnet Who-Is broadcasts reach VAV-101 (see D-008).
- The host takes `.5`, not `.1`, so `.1` stays free for pfSense later.
- Windows is installed first on libvirt's default NAT network (to download updates and YABE), then its network interface is moved to `lab-bas`.
- "Isolated" means libvirt does not route this network anywhere: the VM can talk to the host and nothing else.
