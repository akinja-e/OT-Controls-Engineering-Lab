# Learning Notes

## Phase 0
- **Lift station / wet well:** a pump station and its collection tank. Level rises with inflow; pumps lift sewage to a higher pipe.
- **PLC, RTU, SCADA, HMI, tag, historian:** see glossary in `docs/phase0/01_Architecture_Overview.md`.
- **Purdue Model:** reference model that layers industrial systems from the physical process (Level 0) up to business IT (Level 4), with a DMZ between OT and IT.
- **Modbus TCP vs OPC UA:** Modbus is simple, numeric registers, no security, port 502. OPC UA is structured, browsable, secured with certificates, typically port 4840.
- **Data flows upward:** monitoring and reporting systems read from control systems; they do not write to them.

## Phase 0 update (2026-12-01): combined BAS + SCADA lab
- **BAS / BMS, HVAC, AHU, VAV, damper, actuator, setpoint, deadband:** see glossary in `docs/phase0/01_Architecture_Overview.md`.
- **BACnet:** objects (AI, AO, AV, BI, BO, BV) with properties such as Present Value. Discovery via Who-Is broadcast and I-Am reply. BACnet/IP uses UDP 47808.
- **Broadcasts don't cross routers:** BACnet discovery works on one segment; crossing subnets needs a BBMD or directed addressing.
- **Protocol comparison:** BACnet/IP (buildings), Modbus TCP (industry), MQTT (IoT messaging), OPC UA (modern industrial integration). Table in the overview.
