# Technical Decisions

Status values: **Proposed** (awaiting Jae), **Accepted**, **Superseded**.

## D-001: Segmented lab networks routed through pfSense
- **Status:** Accepted 2026-12-04 (approved with the roadmap)
- **Decision:** Separate logical networks for IT, BAS, SCADA, Field and Management, routed and filtered by a pfSense VM. Data flows upward only.
- **Reason:** Matches the updated instructions and real OT segmentation practice.
- **Limitation:** Costs RAM; BACnet broadcasts do not cross segments (see D-008).

## D-002: Host and hypervisor
- **Status:** Accepted 2026-12-01 (specs confirmed: i5-10300H 4C/8T, 31 GiB RAM, 954 GB NVMe + 931 GB HDD, VT-x on, /dev/kvm present). Sizing in `phase0/02_Hardware_VM_Layout_and_IP_Plan.md`.
- **Decision:** CachyOS laptop as the host, KVM/libvirt with virt-manager as the hypervisor. Linux-native tools (Python, BACpypes3, Mosquitto, Wireshark, PostgreSQL, Grafana, OpenPLC) run on the host or in light Linux VMs; Windows-only tools (YABE, Windows Server) run in Windows VMs.
- **Reason:** KVM is built into Linux, free, and fast. CachyOS is Arch-based, so packages come from its repos/the Arch repos.
- **To verify:** CPU virtualization enabled; exact CachyOS packages before giving install commands. VM count depends on RAM.

## D-003: Protocol per site
- **Status:** Accepted 2026-12-04
- **Decision:** Site 1 uses BACnet/IP (VAV-101 via BACpypes3) with MQTT from the ESP32. Site 2 uses Modbus TCP between OpenPLC and Ignition. OPC UA is introduced later in Phase 8 integration work.
- **Previous version:** Station 1 Modbus, Station 2 OPC UA, under the old lift-station-only instructions.

## D-004: Fault scenario list
- **Status:** Superseded 2026-12-01
- **Note:** The old "15 reports" requirement is gone. The new instructions ask for a report per troubleshooting exercise (BACnet exercises listed in section 4.6, plus SCADA and IT exercises in Phase 9). The five extra faults proposed earlier remain good candidates for Phase 9.

## D-005: Time-limited software
- **Status:** Accepted 2026-12-04
- **Decision:** Install the Windows Server evaluation (180 days) only when its phase starts, and snapshot it once configured. Geo SCADA Expert stays optional; request the vendor trial only after Ignition work in Phase 7.
- **Verified 2026-12-01:** Windows Server 2025 eval is 180 days and must be activated online within 10 days; Windows 11 Enterprise eval (26H2) is 90 days and requires Microsoft account sign-in; Ignition Maker is free for non-commercial personal educational use (10,000 tags). Windows 11 eval install is deferred until VAV-101 is ready for discovery.

## D-007: Sequencing of Phase 1 versus the VAV-101 demo
- **Status:** Accepted 2026-12-01 by Jae (split Phase 1, BAS demo first)
- **Recommendation:** Split Phase 1. **1a (now):** libvirt networks, a Windows client VM for YABE and Wireshark, Git/GitHub. **1b (after the VAV-101 YABE demo):** Windows Server AD/DNS/DHCP/GPO, pfSense segmentation, GLPI.
- **Reason:** The instructions prioritise an early VAV-101 demo for current BAS job applications. YABE needs a Windows VM but not a domain. Building AD and pfSense first would delay the BAS demo by weeks.
- **Alternative:** Complete all of Phase 1 first, exactly in listed order.

## D-008: BACnet network placement for the first milestone
- **Status:** Accepted 2026-12-04 (approved with the roadmap)
- **Decision:** VAV-101 and the Windows/YABE VM share one network segment (a libvirt network) so Who-Is/I-Am broadcasts work. Cross-segment discovery (BBMD or directed access through pfSense) is a later, deliberate exercise.
- **Note:** If VAV-101 runs on the host itself, it binds UDP 47808 on the host's address on that libvirt network; YABE must not run on the same IP, which is another reason it lives in the VM.

## D-009: VM layout and IP addressing
- **Status:** Accepted 2026-12-04 (approved with the roadmap)
- **Decision:** Six VMs (win-client, pfsense, win-server, glpi, scada, data) totalling ~23 GB RAM when all run; only win-client is needed for the first milestone. Zones use 10.10.{10,20,30,40,50}.0/24 for Management, IT, BAS, SCADA, Field with .1 reserved for pfSense. VM disks on NVMe, ISOs/backups on the HDD.
- **Reason:** Fits the laptop with headroom; simple, memorable addressing where the third octet names the zone.
- **To verify:** host filesystem (btrfs copy-on-write), Windows 11 TPM/Secure Boot setup in KVM, current Windows evaluation terms.

## D-010: No copy-on-write for VM disk images on btrfs
- **Status:** Accepted and implemented 2026-12-01 (lsattr shows `C`)
- **Decision:** Set `chattr +C` on the empty `/var/lib/libvirt/images` folder before creating any VM disk.
- **Reason:** Host root is btrfs; CoW fragments large VM images and slows VMs.
- **Trade-off:** No btrfs checksums/compression on those files; mitigated by backups to the HDD.
