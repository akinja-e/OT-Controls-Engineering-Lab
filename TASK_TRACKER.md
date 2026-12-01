# Task Tracker

Tasks are marked complete only once implemented **and tested**.

## Phase 0: Architecture and environment planning
- [x] Read master instructions (updated 2026-12-01)
- [x] Architecture overview and communication paths
- [x] Collect laptop specs (2026-12-01)
- [x] Confirm KVM available (VT-x, /dev/kvm present)
- [ ] Check host filesystem type (btrfs CoW)
- [ ] Hardware inventory (laptop done; confirm sensor parts owned)
- [ ] Software inventory with versions and licences verified
- [x] D-002 hypervisor and D-007 sequencing settled (2026-12-01)
- [ ] Settle D-005, D-008, D-009
- [ ] VM layout and resource plan (drafted, awaiting Jae)
- [ ] Network zones and IP addressing plan (drafted, awaiting Jae)
- [ ] MQTT topic structure (draft)
- [x] GitHub repository created (akinja-e/OT-Controls-Engineering-Lab), verified by clone 2026-12-01
- [x] Initial folder structure with VAV-101 skeleton (verified by clone 2026-12-01)
- [x] Python dependencies installed (bacpypes3 0.1.0, paho-mqtt, pytest, python-dotenv), reported by Jae
- [ ] Folder layout for remaining sites (01 IT infra, 03 SCADA, etc.) agreed
- [ ] Development roadmap
- [x] Initial README (in repo; to be expanded with architecture and safety statement)
- [ ] First milestone agreed

## Phase 1: Shared IT infrastructure and networking fundamentals
_Split per D-007: 1a now (libvirt networks, win-client, Git), 1b after the VAV-101 YABE demo (pfSense, AD/DNS/DHCP/GPO, GLPI, backups)._
- [ ] KVM/libvirt networks
- [ ] Windows client VM (YABE, Wireshark)
- [ ] pfSense and segmented networks
- [ ] Windows Server: AD, DNS, DHCP, Group Policy, users and groups
- [ ] Domain-joined client
- [ ] GLPI
- [ ] PowerShell admin scripts
- [ ] Backups and restore test

## Phase 2: BAS fundamentals and BACnet learning
- [ ] HVAC, AHU, VAV, sensors, actuators, controllers
- [ ] BACnet objects, properties, services, priorities, BBMD

## Phase 3: Python VAV-101 BACnet simulator
- [ ] BACpypes3 installed and version verified
- [ ] VAV-101 device with temperature, control, status and alarm points
- [ ] Simulated sensor values
- [ ] Unit tests

## Phase 4: YABE and Wireshark integration
- [ ] Discover VAV-101 in YABE
- [ ] Browse objects, read properties, controlled WriteProperty test
- [ ] Wireshark capture of Who-Is, I-Am, ReadProperty, WriteProperty
- [ ] BACnet troubleshooting exercises and reports

## Phase 5: ESP32 and physical temperature sensors
- [ ] DS18B20 wiring on one OneWire bus with 4.7 kΩ pull-up
- [ ] Sensor addresses identified and mapped
- [ ] Mosquitto broker, topic structure, JSON payloads, LWT
- [ ] VAV-101 subscribes, validates, detects stale data

## Phase 6: HVAC control sequences and building expansion
- [ ] Heating/cooling/deadband, occupied/unoccupied, damper, reheat, alarms
- [ ] AHU and additional VAVs

## Phase 7: Lift station PLC and SCADA
- [ ] OpenPLC ladder logic (lead/lag, alarms, faults)
- [ ] Python wet-well simulator
- [ ] Ignition screens, alarms, history
- [ ] I/O list, tag list, test cases

## Phase 8: Database, Python services and Grafana
- [ ] PostgreSQL schema
- [ ] BAS and SCADA collectors
- [ ] Monitoring, alarm notification, reporting services
- [ ] Grafana dashboards

## Phase 9: Shared integration, monitoring and troubleshooting
- [ ] End-to-end integration
- [ ] Troubleshooting exercises and reports

## Phase 10: Portfolio, GitHub and interview preparation
- [ ] Documentation set
- [ ] GitHub repository
- [ ] Demo and interview preparation
