# Phase 1a, Step 1: Install and Verify the Virtualization Stack (KVM, QEMU, libvirt, virt-manager)

> Simulated, isolated lab. Nothing here touches any real network beyond your own laptop.

## 1. Objective
Turn the CachyOS laptop into a reliable VM host, and prove it works **before** we create any network or VM.

## 2. Theory: what each piece does

| Piece | What it is | Analogy |
|---|---|---|
| **KVM** (Kernel-based Virtual Machine) | A Linux kernel module that uses the CPU's VT-x feature to run VM code at near-native speed. Your `/dev/kvm` check already proved this works. | The engine |
| **QEMU** | The program that pretends to be a whole computer around the CPU: virtual disk, network card, USB, display. KVM accelerates it. | The car body and dashboard |
| **libvirt** | A management layer and background service (`libvirtd`). It stores each VM and network as an XML definition and starts/stops them consistently. | The fleet manager |
| **virsh** | libvirt's command-line tool. | Fleet manager's terminal |
| **virt-manager** | libvirt's desktop GUI. | Fleet manager's dashboard |
| **dnsmasq** | Small DHCP/DNS server libvirt uses to hand out addresses on its NAT network. | |
| **OVMF (edk2-ovmf)** | UEFI firmware for VMs (the modern replacement for BIOS). Windows 11 requires UEFI + Secure Boot. | |
| **swtpm** | A software TPM 2.0 chip for VMs. Windows 11 also requires TPM 2.0. | |

**Two libvirt "connections" you will see mentioned:**
- `qemu:///system`: VMs run by the system service. Can create virtual networks and bridges. **We use this one.**
- `qemu:///session`: VMs run as your user, with very limited networking. Not suitable for our segmented lab.

**Virtual networks (preview of Step 2):** libvirt creates virtual switches on the host (e.g. `virbr0`). A *NAT* network lets VMs reach the internet through the host. An *isolated* network lets VMs talk only to each other and the host. We will use NAT briefly for installing Windows, and isolated networks for the lab.

## 3. Real-world application
The same KVM/QEMU/libvirt stack powers Proxmox, Red Hat virtualization and OpenStack. Utilities and plants routinely run SCADA servers, historians and domain controllers as VMs (often on VMware or Hyper-V; the concepts carry over: virtual CPUs, virtual switches, snapshots, firmware). Being able to build and troubleshoot a VM host is a core Industrial IT / OT Support skill.

## 4. Required software (Arch/CachyOS package names)
`qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf swtpm`

## 5. Prerequisites
- VT-x enabled and `/dev/kvm` present ✔ (verified in Phase 0)
- `/var/lib/libvirt/images` set to No_COW ✔ (verified in Phase 0)
- Internet access on the laptop for downloading packages

## 6. Step-by-step

### 6.1 Confirm the packages exist in your repositories (read-only)
```bash
pacman -Si qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf swtpm | grep -E "^(Name|Version|Repository)"
```
`pacman -Si` shows package info from the repos without installing anything. **Expected:** a Name/Version/Repository block for each of the six. If any says `error: package '...' was not found`, stop and send me the output.

### 6.2 Install
```bash
sudo pacman -S --needed qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf swtpm
```
- `-S` installs, `--needed` skips anything already installed.
- pacman may ask you to choose a provider or say a package **conflicts** with another and ask to remove it. If you see any conflict or removal question, **answer N and paste it to me** before going further.

### 6.3 Start the libvirt service now and at every boot
```bash
sudo systemctl enable --now libvirtd.service
```
`enable` = start at boot, `--now` = also start immediately.

### 6.4 Let your user manage VMs without sudo
```bash
sudo usermod -aG libvirt "$USER"
```
Adds you to the `libvirt` group (`-aG` = append to group, without removing your other groups). **Log out and log back in** (or reboot) for group membership to take effect.

### 6.5 Activate libvirt's default NAT network (used later only to install Windows)
```bash
virsh -c qemu:///system net-list --all
```
- If a network named `default` is listed as `inactive`, run:
  ```bash
  virsh -c qemu:///system net-start default
  virsh -c qemu:///system net-autostart default
  ```
- If `default` is not listed at all, stop and tell me (we will define it).

## 7. Verification (paste me the output of all four)
```bash
groups | tr ' ' '\n' | grep -x libvirt
systemctl is-active libvirtd
virsh -c qemu:///system net-list --all
virt-host-validate qemu
```

## 8. Expected output
- `libvirt` printed by the first command.
- `active` from the second.
- A table showing `default   active   yes   yes`.
- `virt-host-validate`: mostly `PASS`. Some `WARN` lines are normal on a laptop, e.g. about **IOMMU** (only needed for passing physical PCI devices into a VM, which we are not doing). Any `FAIL` line: send it to me.
- Opening **virt-manager** from your app menu shows a connection called **QEMU/KVM** with no VMs yet.

## 9. Common mistakes and troubleshooting
| Symptom | Likely cause | Check / fix |
|---|---|---|
| `Permission denied` on `/var/run/libvirt/libvirt-sock` | Group change not active yet | Log out/in, then `groups` |
| virsh shows no networks and no VMs you created in virt-manager | Using `qemu:///session` instead of `qemu:///system` | Always pass `-c qemu:///system`, or set `export LIBVIRT_DEFAULT_URI=qemu:///system` in your shell profile |
| `net-start default` fails mentioning dnsmasq | dnsmasq not installed | Re-run 6.2 |
| `net-start default` fails mentioning firewall/iptables/nftables | Host firewall backend conflict | Send me the exact error and `journalctl -u libvirtd -b --no-pager | tail -30` |
| virt-host-validate `FAIL` on `/dev/kvm` | KVM module not loaded | `lsmod | grep kvm` should show `kvm_intel` and `kvm` |

## 10. Interview angle
"In my home lab (simulated, not production) I built a KVM/libvirt host on Linux, verified hardware virtualization, separated NAT and isolated virtual networks, and prepared UEFI/TPM support for Windows 11 VMs." Be ready to explain: hypervisor vs emulator, Type 1 vs Type 2 hypervisors (KVM is generally classed as Type 1 because it is part of the kernel), NAT vs isolated vs bridged networking, and why VM disks on btrfs need No_COW.
