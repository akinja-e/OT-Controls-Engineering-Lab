# OT & Controls Engineering Lab: Architecture Overview

> Simulated, isolated laboratory work only. Nothing here connects to a live building management system, real wastewater equipment, a production network or the public internet.

## 1. What we are building

One lab, two simulated facilities, sharing one IT/OT infrastructure:

| | Site 1: Building Automation (BAS) | Site 2: Industrial SCADA |
|---|---|---|
| What it simulates | A commercial building zone served by a VAV box (VAV-101), later an AHU and more VAVs | A wastewater lift station: wet wells, two pumps per station, level sensors |
| "Controller" | Python program using **BACpypes3**, acting as a BACnet/IP device | **OpenPLC** running ladder logic, plus a Python process simulator |
| Field protocol | **BACnet/IP** (UDP 47808) | **Modbus TCP** (TCP 502) |
| Real hardware | ESP32 + 3 × DS18B20 probes (zone, discharge, outdoor temperature) via MQTT | None, fully simulated |
| Operator tools | YABE (BACnet explorer), Wireshark, Grafana | Ignition Maker Edition, Grafana |
| Priority | **First.** Supports your Building Automation Technician applications | After the BAS demo works |

## 2. Key terms

| Term | Meaning |
|---|---|
| **BAS / BMS** | Building Automation System / Building Management System. Controllers, sensors and software that run a building's HVAC, lighting and other services. In practice the terms are often used interchangeably; "BMS" usually stresses the supervisory software and front end. |
| **HVAC** | Heating, Ventilation and Air Conditioning. |
| **AHU** | Air Handling Unit. A big box with fans, filters and heating/cooling coils that supplies conditioned air to the building. |
| **VAV** | Variable Air Volume terminal. A box in the ductwork serving one zone. It changes the **amount** of air (via a damper) to hold the room temperature, and may have a **reheat** coil to warm air when the zone is too cold. |
| **Damper / actuator** | A damper is a movable plate controlling airflow. The actuator is the motor that moves it, driven by a controller output (e.g. 0 to 100%). |
| **Setpoint / deadband** | Setpoint is the target temperature. Deadband is a band around it where neither heating nor cooling acts, to stop the system flip-flopping. |
| **BACnet** | Building Automation and Control networks. Open standard (ASHRAE 135, also ISO 16484-5) for building controllers. Devices contain **objects** (Analog Input, Binary Value, etc.) which have **properties** (Present Value, Units, Status Flags...). |
| **BACnet/IP vs MS/TP** | BACnet/IP runs over Ethernet/IP networks on UDP 47808. MS/TP runs over RS-485 serial wiring, common for field-level VAV controllers in real buildings. Our lab uses BACnet/IP only. |
| **Who-Is / I-Am** | BACnet discovery. A tool broadcasts Who-Is; devices reply with I-Am containing their **device instance** number. |
| **BBMD** | BACnet Broadcast Management Device. Forwards BACnet broadcasts between IP subnets, because routers normally drop broadcasts. |
| **MQTT** | Lightweight publish/subscribe messaging. Devices publish to **topics** on a **broker** (Mosquitto); subscribers receive them. TCP 1883. |
| **PLC / SCADA / HMI** | Programmable Logic Controller / Supervisory Control and Data Acquisition / Human Machine Interface. |
| **Modbus TCP** | Simple industrial protocol of numbered registers and coils, no security. TCP 502. |
| **OPC UA** | Modern industrial protocol with structured, browsable data and certificate security. Typically TCP 4840. |
| **KVM / libvirt / virt-manager** | Linux's built-in hypervisor (KVM), its management layer (libvirt) and the desktop app to manage VMs (virt-manager). |

## 3. Layered architecture

```
                         CachyOS laptop (KVM host)
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  MANAGEMENT zone   your admin access to every VM (SSH, RDP, web UIs)         │
 │                                                                              │
 │  IT zone           Windows Server (AD, DNS, DHCP, GPO) · Windows client      │
 │                    (YABE, Wireshark, domain-joined) · GLPI                   │
 │                                                                              │
 │  DATA / services   PostgreSQL · Grafana · Python services (collectors,       │
 │                    monitor, alarm notifier, reports)                         │
 │                                                                              │
 │  BAS zone          VAV-101 (Python + BACpypes3, BACnet/IP UDP 47808)         │
 │                    Mosquitto MQTT broker (TCP 1883)                          │
 │                                                                              │
 │  SCADA zone        Ignition Maker Edition gateway                            │
 │  FIELD zone        OpenPLC (Modbus TCP 502) · Python wet-well simulator      │
 │                                                                              │
 │  pfSense VM routes between zones and enforces documented firewall rules.     │
 └──────────────────────────────────────────────────────────────────────────────┘
        ▲ Wi-Fi (isolated lab SSID or hotspot, never a production network)
   ESP32 + 3 × DS18B20 ── publishes JSON temperatures over MQTT
```

## 4. How the pieces communicate

### Site 1 data path (the first thing we build)
```
 DS18B20 probes ─OneWire─► ESP32 ─Wi-Fi/MQTT 1883─► Mosquitto ─► VAV-101 (Python)
                                                                   │  validates readings,
                                                                   │  detects stale data,
                                                                   │  runs heating/cooling
                                                                   │  sequence
                                                                   ▼
                                     BACnet/IP UDP 47808 objects (AI, AV, BI, BV...)
                                                                   │
                         YABE ◄── Who-Is/I-Am, ReadProperty, WriteProperty ──┤
                    Wireshark ◄── captures the same packets ─────────────────┤
                  BAS collector ── reads points ──► PostgreSQL ──► Grafana ──┘
```
We start with **simulated** temperatures inside VAV-101, then swap in the ESP32 in Phase 5.

### Site 2 data path
```
 Python wet-well simulator ◄─► OpenPLC (ladder logic) ─Modbus TCP 502─► Ignition (HMI, alarms)
                                        └──────────── SCADA collector ──► PostgreSQL ──► Grafana / reports
```

### Protocol comparison
| | BACnet/IP | Modbus TCP | MQTT | OPC UA |
|---|---|---|---|---|
| Where you meet it | Buildings (HVAC, BAS) | Industry, utilities, meters | IoT, edge devices | Modern industry, integration |
| Transport | UDP 47808 | TCP 502 | TCP 1883 / 8883 TLS | TCP 4840 |
| Data model | Typed objects with properties | Numbered registers/coils | Free-form topics + payload | Typed, browsable node tree |
| Discovery | Yes, by broadcast (Who-Is) | No | No (you subscribe to topics) | Yes, by browsing a server |
| Security | Little in classic BACnet (BACnet/SC adds TLS) | None | Username/password, TLS | Built-in certificates and encryption |

### The broadcast rule (important for the BAS network design)
BACnet discovery uses **UDP broadcast**. Broadcasts do not cross routers, VLANs or the pfSense firewall by default. So for the first milestone, **YABE and VAV-101 sit on the same network segment**. Only later, once discovery works, do we put them on different segments and learn the fix (a BBMD or a directed connection) as a deliberate troubleshooting exercise.

## 5. Design rules
1. **Data flows upward.** Reporting and dashboards read; they never write to controllers. The only writes are deliberate, documented WriteProperty tests to the simulated VAV-101.
2. **Build and verify one link at a time.** E.g. prove VAV-101 answers Who-Is in Wireshark before adding MQTT.
3. **Simulated values first, hardware second.**
4. **Everything labelled as simulated lab work** in documentation and interviews.

## 6. Where this shows up professionally
| Skill in this lab | Roles |
|---|---|
| BACnet discovery, point checkout, VAV sequences, YABE, Wireshark | BAS Technician, Building Automation Technician, HVAC Controls Technician |
| PLC ladder logic, Modbus, SCADA HMI | SCADA, Automation and Controls Technician |
| AD, DNS, DHCP, pfSense, VLANs | Industrial IT Support, OT Support Specialist |
| MQTT, Python services, PostgreSQL, Grafana | Junior Integration Developer, OT Integration Developer |
