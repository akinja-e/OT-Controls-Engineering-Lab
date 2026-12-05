# Phase 1a, Step 1: What I Did and Why (line by line)

_Simulated home-lab work on my own laptop (CachyOS, KVM host). Written so I can explain each command in an interview._

## 1. Checked the packages exist before installing
```bash
pacman -Si qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf swtpm | grep -E "^(Name|Version|Repository)"
```
| Part | Meaning |
|---|---|
| `pacman` | Arch/CachyOS package manager |
| `-S` + `i` | `-S` = sync (work with the online repositories); `i` = info. Shows details without installing |
| the six names | The packages I planned to install |
| `\|` | Pipe: send the output of the left command into the right command |
| `grep -E "^(Name\|Version\|Repository)"` | Keep only lines that **start** (`^`) with Name, Version or Repository. `-E` enables the `( \| )` "either/or" pattern |

**Why:** verify before you change a system. It proved every package name was correct for my distro and showed which repo and version I would get.

## 2. Installed the virtualization stack
```bash
sudo pacman -S --needed qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf swtpm
```
| Part | Meaning |
|---|---|
| `sudo` | Run as administrator (root). Installing software changes system files |
| `-S` | Install (sync) packages from the repositories |
| `--needed` | Skip packages already installed and up to date, so nothing is reinstalled needlessly |
| `qemu-desktop` | QEMU, the emulator that provides the VM's virtual hardware (disk, network card, display). Uses KVM for speed |
| `libvirt` | The management service and API that defines, starts and stops VMs and virtual networks |
| `virt-manager` | Desktop GUI for libvirt |
| `dnsmasq` | Small DHCP/DNS server libvirt uses to give VMs IP addresses on its NAT network |
| `edk2-ovmf` | UEFI firmware for VMs, with Secure Boot support (needed by Windows 11) |
| `swtpm` | Software TPM 2.0 chip for VMs (needed by Windows 11) |

**Why:** these are the pieces a Linux KVM host needs. KVM itself is already in the kernel.

## 3. Started the libvirt service, now and at every boot
```bash
sudo systemctl enable --now libvirtd.service
```
| Part | Meaning |
|---|---|
| `systemctl` | Controls systemd, the service manager that starts background services |
| `enable` | Start this service automatically at every boot |
| `--now` | Also start it immediately, instead of waiting for a reboot |
| `libvirtd.service` | The libvirt background service (`d` = daemon, a background program) |

**Why:** virsh and virt-manager are only clients. They talk to libvirtd, which actually runs the VMs.

## 4. Gave my user permission to manage VMs
```bash
sudo usermod -aG libvirt "$USER"
```
| Part | Meaning |
|---|---|
| `usermod` | Modify a user account |
| `-a` | Append: add to a group **without** removing existing groups. Forgetting `-a` would remove me from all my other groups |
| `-G libvirt` | The group to add: `libvirt` |
| `"$USER"` | Shell variable holding my username; quoted to be safe |

**Then logged out and back in.** Group membership is read only at login, so the change applies to new sessions only.

**Why:** principle of least privilege. I can manage VMs through the libvirt group instead of running everything with `sudo`.

## 5. Activated the default NAT network
```bash
virsh -c qemu:///system net-list --all
virsh -c qemu:///system net-start default
virsh -c qemu:///system net-autostart default
```
| Part | Meaning |
|---|---|
| `virsh` | libvirt's command-line tool |
| `-c qemu:///system` | Connect to the **system** libvirt instance (VMs and networks managed by the system service), not a per-user session |
| `net-list --all` | List virtual networks, including inactive ones |
| `net-start default` | Start the network called `default` now |
| `net-autostart default` | Start it automatically whenever libvirtd starts |

**Why:** `default` is a NAT network (`virbr0`, usually 192.168.122.0/24). VMs on it reach the internet through the laptop, but the internet cannot reach them. I will use it only to install and update Windows, then move the VM to the isolated lab network.

## 6. Verification
```bash
groups | tr ' ' '\n' | grep -x libvirt
systemctl is-active libvirtd
virsh -c qemu:///system net-list --all
virt-host-validate qemu
```
| Command | What it proves |
|---|---|
| `groups \| tr ' ' '\n' \| grep -x libvirt` | `groups` lists my groups on one line; `tr` turns spaces into new lines; `grep -x` prints `libvirt` only if a whole line matches exactly. Output `libvirt` = permission is active |
| `systemctl is-active libvirtd` | Prints `active` if the service is running |
| `virsh ... net-list --all` | `default` shows `active` and autostart `yes` |
| `virt-host-validate qemu` | libvirt's own health check of the host: KVM device, CPU virtualization, cgroups, IOMMU. PASS/WARN/FAIL per item |

## Interview summary (30 seconds)
"On my CachyOS laptop I built a KVM virtualization host for a simulated OT lab. I verified the packages first, installed QEMU, libvirt and virt-manager, plus UEFI firmware and a software TPM so it can run Windows 11. I enabled the libvirt service, gave my account VM access through the libvirt group rather than using root, activated a NAT network for installs, and validated the host with virt-host-validate."
