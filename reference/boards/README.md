# reference/boards

Connectivity extracted from the Altium projects in `reference/altium/` by `tools/altium_extract.py`
(run `.venv/bin/python -I tools/altium_extract.py`). Each board directory holds `netlist.json`, `connectors.md`, `BOM.csv`.

Netlist method: wires/pins/labels/ports resolved by coordinates; power ports, ports, sheet entries and net labels are
global by name within a project (the designs join sheets through harnesses matched by label name, so this is an approximation).
Net names come from power ports > net labels > ports; unnamed nets are `Net_<designator>_<pin>`. `aliases` in netlist.json lists
other names found on the same net. Hidden pins connect to the net named like the pin.

## Boards

| Board | Project (revision) | What it is | MCU | BOM file | BOM confidence | Parsed (comps / nets / unconnected pins) |
|---|---|---|---|---|---|---|
| STR | E_PAS_STR_Rev4.0 | Steering wheel board (buttons/switches, LCD, LEDs, horn, CAN) | yes STM32F103RCT6 (U401) | download (3): BOM (3): designators 198/199 match | High | 199 / 113 / 27 |
| DRD | E_PAS_DRD_Rev2.1 | Driver display/lights/audio board (LCD, lights, audio, CAN) | yes STM32F103RCT6 (U4.1) | download (7): BOM (7): total qty 174 = 174 components; part tokens match | High | 174 / 117 / 34 |
| TEL | E_PAS_TEL_Rev3.1 | Telemetry board (XBee radio, GPS/IMU interfaces, CAN) | yes STM32F103RCT6 (U2.1) | download (5): BOM (5): total qty 127 = 127 components | High | 127 / 87 / 52 |
| MDI | E_PAS_MDI_Rev2.1 | Motor driver interface (DAC speed, motor controller I/O, LEDs, CAN) | yes STM32F103RCT6 (U1.1) | download (6): BOM (6): designators 134/136 match | High | 139 / 89 / 33 |
| SUPP | E_PAS_SUPP_Rev2.0 | Supplemental battery board (power/filtering/fuses, no MCU) | no | download (8): BOM (8): designators 112/114 match | High | 114 / 28 / 9 |
| HORN | E_PAS_HORN2.0 | Horn driver board | no | download (4): BOM (4): designators 22/22 match | High | 30 / 14 / 4 |
| IMU | E_PAS_IMU_REV_1.0 | IMU breakout (BNO086) | no | download (9): BOM (9): total qty 13 = 13 components | High | 13 / 12 / 10 |
| GPS | E_PAS_GPS_Rev1 | GPS breakout (u-blox NEO-M9V) | no | download (10): BOM (10): total qty 20 = 20 components | High | 20 / 21 / 4 |
| RTD | E_PAS_RTD_Rev1.0 | RTD temperature front end (MAX31865) | no | download (11): BOM (11): total qty 11 = 11 components | High | 11 / 13 / 5 |
| DFB | E_PAS_DFB_REV2.0 | Small switch/test-point board (one MN12SS2W13 toggle + TPs; purpose unclear) | no | download (12): BOM (12): designators 12/12 match | High | 12 / 3 / 5 |
| BYPASSDIODE | E_PAS_BYPASSDIODE_Rev4.0 | Solar array bypass diode board | no | download (13): BOM (13): total qty 3 = 3 components | High | 3 / 2 / 0 |
| CEL | E_PAS_CEL_Rev1.0 | Cellular (XBee) adapter board | no (XBee module only) | download (2): BOM (2): total qty 4 = 4 components | High | 4 / 11 / 33 |
| VCU | E_PAS_VCU_Rev1.0 | Vehicle control unit (two STM32s; MDI-like motor control, lights, LEDs, audio, DAC, RTD) | yes, 2x STM32F103RCT6 (unannotated U?3, U?4) | download (none), (1): BOM (none) and (1) are byte-identical: total qty 195 = 195 components | High | 195 / 140 / 25 |
| IMD | E_BMS_IMD_REV1_1 | Isolation monitor (IMD) board | STM32F103RCT6 placed in MCU.SchDoc but sheet has no wires (all pins unconnected) | download (14): BOM (14): qty 32 vs 31 parsed components; part tokens match | High | 31 / 24 / 70 |
| MST | E_BMS_Master_V4_Rev1.1 | BMS master (ADBMS6822 isoSPI, CAN, contactor/fault outputs) | yes STM32F103RCT6 (U200) | download (15): BOM (15): designators 86/86 match | High | 86 / 77 / 47 |
| SHUNT | E_BMS_SHUNT_BREAKOUT | BMS shunt breakout | no | download (16): BOM (16): designators 15/15 match | High | 15 / 11 / 4 |

## BOMs without a project (UNIDENTIFIED_n)

Identified from BOM contents only (grouped BOMs, no board names). Treat names as guesses.

| Dir | Best guess | Evidence | Confidence |
|---|---|---|---|
| UNIDENTIFIED_17 | BMS slave / module (cell monitor) board | ADBMS1818 18-cell monitor, SN74LV4052 muxes, LCC110/CPC1008 SSRs (balancing/measure), SM91501ALE BMS transformer, MAX5033 buck; no MCU; designators U8.1-style (sheet-numbered) | Medium (function), Low (name) |
| UNIDENTIFIED_18 | HVC (high-voltage controller), single-MCU variant | STM32F103RCT6 (U201), INA228 + TMCS1108 current sense, LTC4421 ORing, HCNR201 isolated analog, TCAN332, many Mini-Fit connectors, isolated 3.3V DC-DCs. Firmware hvc pins (POS/NEG/MPPT/MOTOR precharge ctrl, IMD, HV_CURRENT_ALERT) fit | Medium |
| UNIDENTIFIED_19 | DIST (LV distribution board) | STM32F103RCT6 (U4.1), many TPS259631 eFuses (U5.x), IS31FL3236A LED driver (U7.1), TPS2121 power mux, ACS70331 current sensor, "DRD/MDI/Spare/Supp PCB" connector names; matches firmware dist pins (MDI/DRD/SPARE fuse+ctrl) | High |
| UNIDENTIFIED_20 | HVC variant with isoSPI (two STM32 U201/U2001, 2x LTC6820, NEG_BOARD_CONNECTOR) | Same part family and J18xx connectors as 18, plus second MCU, LTC6820 isoSPI pair, SM91502AL transformers | Low-Medium (could be HVC+slave combined or another rev) |
| UNIDENTIFIED_21 | Backplane / LV interconnect (BSB-like) board | No MCU; fuse holders and connectors whose names list MST, HVC, DIST, SUPP, MPPT, IMD, FAN, CHARGER, ESTOP, CHASSIS, ST-Link/J-Link/CAN debug | Medium (function), Low (name) |
| UNIDENTIFIED_22 | Switch panel / small switch board | 2x Molex 39-30-1080 8-pos, SP3T toggle + SPDT toggle (MN12SS2W13, same as DFB S2), 2-pos header | Low |
| UNIDENTIFIED_23 | HV contactor / junction board (JCT) | 3x P126BDA contactors, 3x relays (ADW1212, G9EJ), fuse clips, M6 10-pin power-tap screw terminal, Mini-Fit Versa headers, SK54A diodes | Medium (function), Low (name) |
| UNIDENTIFIED_24 | Single-contactor board (POS or NEG board) | 1x P126BDA contactor, SK54A flyback, 3mm 2-pos headers (same as HVC J1807), M6 screw terminal | Medium (function), Low (POS vs NEG) |

## Parse problems / notes

- VCU schematics are unannotated: designators are `R?`, `U?`..., made unique here as `R?1`, `R?2`... (also CEL `U?1`, `U?2`, MDI/IMD `*n`).
- TEL/DRD/MDI/GPS/RTD/IMU use sheet-numbered designators (`J1.2`, `U2.1`); parenthesised designators like `(J3.1)` are as in the schematic.
- IMD: MCU.SchDoc contains the STM32 and several symbols with no wires, so all IMD MCU pins are unconnected in the netlist; IMD top-level connectivity (hierarchy via sheet entries) is partial.
- MDI: harness signal `PIN 6` is `PIN_6` elsewhere; MCU PB13 shows as an auto-named net (`Net_R1.11_1`).
- STR firmware (`firmware_v4/.../str/.../main.h`) disagrees with the Rev4.0 schematic for several pins (see report): RTS_IN/LTS_IN/NEXT_PAGE/HEARTBEAT/DEBUG_LED/CRUISE_DEC/INC/REGEN land on different MCU pins; DRD, TEL, MDI and MST pin names agree with the schematic.
- Net-label names are treated as global; two physically separate nets that reuse a label name would be merged.
