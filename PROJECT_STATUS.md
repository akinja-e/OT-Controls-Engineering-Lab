# Project Status: OT & Controls Engineering Lab

_Last updated: 2026-12-01 (evening)_

> All work in this project is simulated laboratory work.

| Item | Status |
|---|---|
| **Current phase** | Phase 0: Architecture and environment planning |
| **Current task** | Review VM layout and IP plan with Jae |
| **Next task** | Size the VM layout and pick software versions verified against CachyOS |
| **First major target** | VAV-101 simulated BACnet/IP device discoverable in YABE and visible in Wireshark |

## Completed
- Adopted updated master instructions (combined BAS + SCADA, phases 0 to 10). Previous version kept as `PROJECT_INSTRUCTIONS.backup-2026-11-30.md`.
- Architecture overview rewritten for the combined lab: `docs/phase0/01_Architecture_Overview.md`.
- Tracking documents updated to the new phase structure.
- Jae installed Python dependencies and created the GitHub repo https://github.com/akinja-e/OT-Controls-Engineering-Lab (latest commit fd71510). Reviewed 2026-12-01:
  - Root: README.md, PROJECT_INSTRUCTIONS.md, requirements.txt, .gitignore; PROJECT_STATUS.md and TASK_TRACKER.md exist but are empty.
  - `02-Building-Automation/VAV-101/` skeleton: `src/` (bacnet_device.py, hvac_logic.py, sensor_manager.py, vav_sim.py), `config/config.yaml`, `tests/test_hvac_logic.py`, `docs/README.md`, `logs/`. All files are empty placeholders so far.
  - requirements.txt pins bacpypes3 0.1.0 (confirmed as the latest release on PyPI), paho-mqtt 2.2.0, pytest 9.2.0, python-dotenv 1.2.4.

## In progress
- Laptop specs received; VM layout and IP plan drafted (`docs/phase0/02_Hardware_VM_Layout_and_IP_Plan.md`).
- D-007 accepted: Phase 1a (networks, win-client) now, Phase 1b (domain, pfSense, GLPI) after the VAV-101 demo.

## Blocked
- VM layout, IP plan and Phase 1 scope depend on the specs and on decision D-007 (sequencing).

## Known issues / open questions
- D-007: how much of Phase 1 (full AD/pfSense build) to do before the VAV-101 demo.
- D-008: BACnet discovery needs YABE and VAV-101 on the same broadcast segment for the first milestone.
- D-005: Windows Server evaluation is 180 days; install timing matters.
- Tracking docs and Phase 0 docs copied into the repo on 2026-12-01 (`docs/phase0/`). Keep the repo copies in sync as they change.
- VAV-101 uses `config.yaml`, but PyYAML is not in requirements.txt; add it when the config loader is written (or use another format).
