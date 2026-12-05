# Learning Notes

## Phase 0
- **Lift station / wet well:** a pump station and its collection tank. Level rises with inflow; pumps lift sewage to a higher pipe.
- **PLC, RTU, SCADA, HMI, tag, historian:** see glossary in `phase0/01_Architecture_Overview.md`.
- **Purdue Model:** reference model that layers industrial systems from the physical process (Level 0) up to business IT (Level 4), with a DMZ between OT and IT.
- **Modbus TCP vs OPC UA:** Modbus is simple, numeric registers, no security, port 502. OPC UA is structured, browsable, secured with certificates, typically port 4840.
- **Data flows upward:** monitoring and reporting systems read from control systems; they do not write to them.

## Phase 0 update (2026-12-01): combined BAS + SCADA lab
- **BAS / BMS, HVAC, AHU, VAV, damper, actuator, setpoint, deadband:** see glossary in `phase0/01_Architecture_Overview.md`.
- **BACnet:** objects (AI, AO, AV, BI, BO, BV) with properties such as Present Value. Discovery via Who-Is broadcast and I-Am reply. BACnet/IP uses UDP 47808.
- **Broadcasts don't cross routers:** BACnet discovery works on one segment; crossing subnets needs a BBMD or directed addressing.
- **Protocol comparison:** BACnet/IP (buildings), Modbus TCP (industry), MQTT (IoT messaging), OPC UA (modern industrial integration). Table in the overview.
- **btrfs copy-on-write (CoW):** btrfs writes changed data to new blocks rather than overwriting. Great for snapshots, bad for VM disk images and databases (fragmentation). `chattr +C` on an empty folder makes new files inside No_COW; check with `lsattr -d <folder>`.

## Phase 1a
- **KVM / QEMU / libvirt / virt-manager / virsh:** engine / virtual hardware / manager service / GUI / CLI. See `phase1a/01_Install_KVM_libvirt.md`.
- **qemu:///system vs qemu:///session:** system-level VMs can use virtual networks and bridges; session VMs cannot. The lab uses `qemu:///system`.
- **OVMF and swtpm:** UEFI firmware and a software TPM 2.0, both required by Windows 11.
- **NAT vs isolated virtual networks:** NAT is **one-way**: VMs can start connections out to the internet (the host translates their private 192.168.122.x address to its own), but the internet cannot start connections in; only replies come back. Same as a home router. Isolated has no route out at all: VMs reach only each other and the host. Control devices (BAS/SCADA) belong on isolated networks because even outbound access lets malware "phone home".
- **Firmware, BIOS, UEFI:** firmware is the first code a computer runs at power-on; it checks hardware and hands over to the OS boot loader. BIOS is the 1980s-era version; UEFI is the modern replacement (large disks via GPT partitions, faster boot, graphical setup, Secure Boot).
- **Secure Boot:** a UEFI feature that only runs boot loaders and kernels signed with trusted keys (by default Microsoft's), blocking bootkits/rootkits that load before the OS. In the lab, OVMF provides UEFI and Secure Boot to the Windows 11 VM.
- **TPM 2.0:** a security chip that stores keys and boot measurements (used by BitLocker, Windows Hello). swtpm emulates one for VMs.
- **OT relevance:** firmware integrity and Secure Boot appear in OT hardening guidance; many newer PLCs and controllers also verify signed firmware before running it.
- **Line-by-line explanation of the KVM install commands:** `phase1a/01b_KVM_Install_Explained.md`.
- **virt-host-validate WARNs that are safe to ignore here:** cgroup `devices` (cgroup v2 has no such controller; libvirt uses another mechanism), IOMMU disabled (only needed for PCI passthrough), no SEV/TDX (confidential-computing CPU features absent on consumer laptops).
- **Isolated libvirt network:** no `<forward>` element = no routing. Bridge (`virbr-*`) = virtual switch; the host gets an IP on it.

### Hypervisors and emulators (2026-12-04)

**Hypervisor:** software that creates and runs virtual machines by sharing the real hardware between them. With hardware virtualization (Intel VT-x, shown as `vmx` in `lscpu`; AMD-V, shown as `svm`), the guest's instructions run **directly on the real CPU**. The hypervisor only steps in for sensitive operations (accessing hardware, changing memory mappings). Result: near-native speed. Limitation: the guest must be built for the same CPU architecture as the host (x86 on x86).

**Emulator:** software that recreates a whole computer in software and **translates every instruction**. Slower, but it can pretend to be a different architecture (e.g. running ARM or an old game console's software on an Intel laptop).

| | Hypervisor | Emulator |
|---|---|---|
| How guest code runs | Directly on the real CPU (VT-x / AMD-V) | Translated instruction by instruction |
| Speed | Near-native | Much slower |
| Other CPU architectures | No | Yes |
| Examples | KVM, ESXi, Hyper-V, Xen, VirtualBox | QEMU (alone), console emulators |

**QEMU + KVM in this lab:**
| Job | QEMU alone | QEMU + KVM |
|---|---|---|
| CPU and memory | QEMU translates in software (slow) | KVM runs it on the real CPU via VT-x |
| Disk, network card, USB, display | QEMU emulates | QEMU still emulates |
| What you have overall | An emulator | A hypervisor-based VM |

Analogy: KVM is the engine, QEMU is the car body and dashboard. `virt-host-validate` showing `PASS (VMX)` confirms KVM can do the fast part.
Interview line: "QEMU provides the virtual hardware; KVM provides hardware-accelerated CPU virtualization. Together they form the hypervisor stack."

**Type 1 vs Type 2 hypervisors:** the difference is **what sits between the hypervisor and the hardware**, not whether the CPU is used (both use VT-x).
| | Type 1 (bare metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | Directly on the hardware, no general-purpose OS underneath | As an application on a normal OS (Windows, macOS, Linux) |
| Examples | VMware ESXi, Microsoft Hyper-V, Xen, **KVM** | **VirtualBox**, VMware Workstation |
| Typical use | Production servers, data centres, SCADA/BMS servers | Desktops, labs, testing |
| Pros | Faster, more stable, smaller attack surface | Easy to install alongside everyday apps |

Why KVM counts as Type 1 even on a Linux desktop: KVM is part of the Linux kernel; loading it turns the kernel itself into the hypervisor rather than running as an app on top of it.

OT/BAS relevance: production SCADA servers, historians and BMS front ends are commonly virtualized on Type 1 hypervisors (often ESXi or Hyper-V). Knowing snapshots, virtual switches and VM resource sizing is expected of OT support and BAS technicians who work with server-based systems.

Interview answer: "A Type 1 hypervisor runs directly on the hardware with no general-purpose OS underneath, like ESXi, Hyper-V or KVM, which is built into the Linux kernel. A Type 2 hypervisor runs as an application on a host OS, like VirtualBox. Production SCADA and BMS servers typically run on Type 1."

### What the Phase 1a host stack is (summary, 2026-12-04)
| Component | Role | Installed how |
|---|---|---|
| **KVM** | The hypervisor: runs guest CPU and memory directly on the real CPU via VT-x | Already in the Linux kernel (not installed) |
| **QEMU** (`qemu-desktop`) | The virtual hardware around the CPU: disk, network card, USB, display | pacman |
| **libvirt** | The VM manager; runs as the `libvirtd` service; `virsh` is its CLI | pacman, service enabled at boot |
| **virt-manager** | GUI for libvirt | pacman |
| **dnsmasq** | DHCP **and** DNS for libvirt's NAT network: gives VMs IP addresses and name resolution | pacman |
| **OVMF** (`edk2-ovmf`) | UEFI firmware with Secure Boot for VMs (Windows 11 requirement) | pacman |
| **swtpm** | Software TPM 2.0 for VMs (Windows 11 requirement) | pacman |

Configuration done on top of the installs: `libvirtd` enabled at boot, my user added to the `libvirt` group (least privilege, no sudo for VM work), `default` NAT network started and set to autostart. Verified with `groups`, `systemctl is-active libvirtd`, `virsh net-list --all` and `virt-host-validate qemu`.
- **The `<forward>` element in a libvirt network XML decides where traffic can go:**
  | In the XML | Mode | Effect |
  |---|---|---|
  | `<forward mode="nat"/>` | NAT | VMs reach outside via the host's address; outside cannot start connections in (the `default` network) |
  | *(no `<forward>` at all)* | Isolated | VMs reach only each other and the host (our `lab-bas`) |
  | `<forward mode="route"/>` | Routed | Traffic routed to other networks without address translation (not used in this lab) |
  | `<forward mode="open"/>` / `bridge` | Open / bridged | Further modes, not used in this lab |
  To see it on the laptop: `virsh -c qemu:///system net-dumpxml default` shows the `<forward mode="nat">` line; `net-dumpxml lab-bas` shows none.
- **Why `lab-bas` uses static IPs and no DHCP:** so every controller is always at the **same, documented address**. Supervisory software (BMS front end, SCADA), YABE and trend/alarm configurations are set up to poll specific addresses; if DHCP handed out a new address after a reboot, the supervisor would lose the device. Static addressing also removes a dependency: if a DHCP server fails, controllers keep working. (The right word is **predictability/reliability**, not interoperability. Interoperability means different vendors' devices working together, which is what BACnet itself provides.)
- **Why the host is 10.10.30.5, not .1:** `.1` is reserved for the pfSense gateway that will route between zones in Phase 1b. Reserving it now means no readdressing later.
- **Why one segment for the first milestone:** BACnet Who-Is discovery is a broadcast, and broadcasts do not cross routers. YABE and VAV-101 share `lab-bas` until we deliberately split them and solve it with a BBMD (D-008).

### Phase 1a Step 2: the isolated `lab-bas` network (2026-12-04)

**What I built:** an isolated virtual network for the BAS zone, `10.10.30.0/24`, on my laptop (not inside a VM). libvirt created a virtual switch (Linux bridge) called `virbr-bas` on the host, and the host sits on it at `10.10.30.5`. VMs will plug into it later. No forwarding, no DHCP, DNS off. Isolation works **both ways**: nothing reaches in from the internet and nothing on the network gets out.

**Unicast vs broadcast**
| | Unicast | Broadcast |
|---|---|---|
| Sent to | One specific address (e.g. 10.10.30.5) | Everyone on the local segment (10.10.30.255 / 255.255.255.255) |
| Analogy | Posting a letter | Shouting in a room |
| Need to know the address first? | Yes | No |

**BACnet discovery (Who-Is / I-Am):** a tool such as YABE doesn't know what devices exist, so it **broadcasts Who-Is** ("any BACnet devices out there?"). Each device replies **I-Am** with its device instance and address ("I'm device 101 at 10.10.30.5"). BACnet/IP uses UDP port 47808.

**Routers stop broadcasts:** a network segment is a room; a router (pfSense later) is the door. Routers deliberately don't forward broadcasts, otherwise one shout would flood every network. So a Who-Is from the IT zone never reaches a controller in the BAS zone.

**BBMD (BACnet Broadcast Management Device):** a relay in each subnet. It hears a local BACnet broadcast and forwards it as a unicast to the BBMD in the other subnet, which re-broadcasts it there. Used in real multi-floor/multi-subnet buildings. Planned lab exercise: split YABE and VAV-101 onto different segments, watch discovery fail, then fix it with a BBMD.

Plain interview version: "I put the discovery tool and the controller on the same segment because BACnet finds devices by broadcast, and routers block broadcasts. To discover across subnets you need a BBMD."

**How the network is stored as XML**
libvirt describes every network (and every VM) as an **XML document**. XML = eXtensible Markup Language: data written as nested *elements* in tags, `<name>...</name>`, with optional *attributes* inside the tag, `name="virbr-bas"`. A tag that closes itself ends in `/>`.

My file `01-Shared-Infrastructure/libvirt/lab-bas.xml`:
```xml
<network>                                   <!-- root element: this document describes a network -->
  <name>lab-bas</name>                      <!-- name libvirt and virt-manager show -->
  <bridge name="virbr-bas" stp="on" delay="0"/>  <!-- virtual switch on the host; STP prevents loops -->
  <dns enable="no"/>                        <!-- no libvirt DNS server on this network -->
  <ip address="10.10.30.5" netmask="255.255.255.0"/>  <!-- host's address, /24 subnet -->
</network>                                  <!-- no <forward> = isolated; no <dhcp> = static only -->
```

Two copies exist, with different jobs:
| Copy | Where | Purpose |
|---|---|---|
| My source file | Repo: `01-Shared-Infrastructure/libvirt/lab-bas.xml` | Version-controlled in Git, so the network can be rebuilt and changes are tracked (*infrastructure as code*) |
| libvirt's stored copy | `/etc/libvirt/qemu/networks/lab-bas.xml` (created by `net-define`; managed by libvirt, don't hand-edit) | What libvirt actually loads at boot; `net-autostart` adds a link in `.../networks/autostart/` |

Useful commands:
- `virsh -c qemu:///system net-dumpxml lab-bas`: print the XML libvirt is using (libvirt adds extra lines such as a `<uuid>` and a `<mac>` address).
- `virsh -c qemu:///system net-edit lab-bas`: safely edit libvirt's copy (then `net-destroy` + `net-start` to apply). Keep the repo file in sync afterwards.
- `net-define` = store the definition; `net-start` = bring it up now; `net-autostart` = bring it up at every boot.

**Verification I did:** `virsh net-list --all` (lab-bas active, autostart yes), `ip -br addr show virbr-bas` (10.10.30.5/24; DOWN/NO-CARRIER is normal until a VM attaches), `ip route | grep 10.10.30` (connected route via virbr-bas), `ping -c 3 10.10.30.5` (3 replies).

**Fish shell note:** heredocs (`<<'EOF'`) are bash-only. In fish, create small files with `printf '%s\n' 'line 1' 'line 2' > file`.
