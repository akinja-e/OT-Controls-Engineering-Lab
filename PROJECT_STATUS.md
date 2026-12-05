# Project Status: OT & Controls Engineering Lab

_Last updated: 2026-12-04_

> All work in this project is simulated laboratory work.

| Item | Status |
|---|---|
| **Current phase** | Phase 2: BAS fundamentals and BACnet learning (Phase 1a networking done) |
| **Current task** | BAS and BACnet fundamentals lesson |
| **Next task** | Phase 3: VAV-101 v0.1 answering Who-Is on 10.10.30.5 |
| **First major target** | VAV-101 simulated BACnet/IP device discoverable in YABE and visible in Wireshark |

## Completed
- Adopted updated master instructions (combined BAS + SCADA, phases 0 to 10). Previous version kept as `PROJECT_INSTRUCTIONS.backup-2026-11-30.md`.
- Architecture overview rewritten for the combined lab: `phase0/01_Architecture_Overview.md`.
- Tracking documents updated to the new phase structure.
- Jae installed Python dependencies and created the GitHub repo https://github.com/akinja-e/OT-Controls-Engineering-Lab (latest commit fd71510). Reviewed 2026-12-01:
  - Root: README.md, PROJECT_INSTRUCTIONS.md, requirements.txt, .gitignore; PROJECT_STATUS.md and TASK_TRACKER.md exist but are empty.
  - `02-Building-Automation/VAV-101/` skeleton: `src/` (bacnet_device.py, hvac_logic.py, sensor_manager.py, vav_sim.py), `config/config.yaml`, `tests/test_hvac_logic.py`, `docs/README.md`, `logs/`. All files are empty placeholders so far.
  - requirements.txt pins bacpypes3 0.1.0 (confirmed as the latest release on PyPI), paho-mqtt 2.2.0, pytest 9.2.0, python-dotenv 1.2.4.

- Phase 0 closed 2026-12-04: roadmap and all proposed decisions approved by Jae. Tracking docs and Phase 0 docs were already copied into the repo (docs/phase0/) on 2026-12-01; /mnt/project-files stays the working copy.

- Phase 1a Step 1 verified 2026-12-04: KVM host working. virt-host-validate WARNs (cgroup devices, IOMMU off, no SEV/TDX) are expected and do not affect the lab.

- Phase 1a Step 2 verified 2026-12-04: isolated `lab-bas` network (virbr-bas, 10.10.30.5/24, no forwarding, no DHCP, DNS off). Definition file in repo at `01-Shared-Infrastructure/libvirt/lab-bas.xml`. win-client VM is deferred until VAV-101 answers Who-Is (roadmap step 5).

## In progress
- Laptop specs received; VM layout and IP plan drafted (`phase0/02_Hardware_VM_Layout_and_IP_Plan.md`).
- D-007 accepted: Phase 1a (networks, win-client) now, Phase 1b (domain, pfSense, GLPI) after the VAV-101 demo.

## Blocked
- VM layout, IP plan and Phase 1 scope depend on the specs and on decision D-007 (sequencing).

## Known issues / open questions
- D-007: how much of Phase 1 (full AD/pfSense build) to do before the VAV-101 demo.
- D-008: BACnet discovery needs YABE and VAV-101 on the same broadcast segment for the first milestone.
- D-005: Windows Server evaluation is 180 days; install timing matters.
- Tracking docs and Phase 0 docs copied into the repo on 2026-12-01 (branch claude/project-thread-gm1off, `docs/phase0/`). Keep the repo copies in sync as they change.
- VAV-101 uses `config.yaml`, but PyYAML is not in requirements.txt; add it when the config loader is written (or use another format).
