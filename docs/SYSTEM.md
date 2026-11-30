# Cascadia's electrical system, as the simulator models it

This is the condensed picture the simulator is built on: what each part does, how they connect, and
how the car starts, drives and faults. It was put together from `firmware_v4`, the Altium schematics and
PCB layouts, the wire-harness drawing, the wiki, and the team's design reviews and integration-test
notes. Firmware values come from the code and are exact; hardware behaviour not pinned down by a
schematic is marked *likely* or *uncertain* (details per item in [ASSUMPTIONS.md](ASSUMPTIONS.md)).

## 1. Overview

```
 solar array ── 4 MPPTs ─┐                                  ┌── Mitsuba controller ── hub motor
                         │ ARRAY Anderson    MOTOR Anderson │
   ┌──── battery box ────┴──────────────────────────────────┴───────────────────┐
   │ 32 modules ── 2 slaveboards ──isoSPI── MST ═ HVC ── POS / NEG boards, shunt  │
   │                                         supp battery, DC/DC, fans            │
   └─────────────────────────────── JCT (on the case) ───────────────────────────┘
                                         │ trunk: 12 V, CAN, startup, E-stop, faults
                                        DIST ── DRD ── STR
                                         ├── MDI ── motor controller
                                         └── TEL ── memorator, GPS, IMU, radio / cellular
```

- **HV**: 32S13P pack, ~86–134 V. Contactors on the POS and NEG boards connect it to two HV buses, one
  for the motor (through LLIM) and one for the solar array (through HLIM), each precharged first.
- **LV**: 12 V, from the in-pack supplemental (supp) battery during startup, then from a DC/DC fed by the
  pack. HVC owns the LV rail and hands it out through JCT to DIST, which feeds the driver-side boards.
- **Firmware boards** (STM32F103RC, all on one CAN bus): HVC, MST, DIST, DRD, STR, TEL, MDI.
  **Hardware-only boards**: slaveboards, POS/NEG, shunt breakout, JCT, horn PCB, module boards.
  **Off the shelf**: Mitsuba M2096 controller and motor, 4 Elmar MPPTs, DC/DC, Kvaser Memorator.

## 2. Battery and BMS

**Pack.** 32 modules in series, each 13 Molicel INR-18650-M35A cells in parallel (~45 Ah). Each module
is its own unit with a small module board carrying a 4-pin connector: the module's positive tap,
its thermistor, and ground (ground only matters for modules 1 and 17, the bottom of each half-stack).

**Slaveboards** (×2, ADBMS1818). Slaveboard A monitors modules 1–16, B monitors 17–32.
- Eight 6-pin slots per board; slot J2.k takes modules 2k−1 and 2k through a Y-harness. Slots J2.1–J2.4
  sit along one long edge of the board, J2.5–J2.8 along the opposite edge.
- Each module brings one fused voltage tap; the chip measures each module as the difference between
  adjacent taps. An unplugged module therefore reads ~0 V and the module above reads both (the
  open-wire symptom), and its thermistor reads open.
- Thermistors: 10 kΩ NTC with a 10 kΩ pull-up to 3.0 V, four 4:1 muxes onto the chip's GPIOs.
- A slaveboard is powered by its own 16 modules (buck from the half-stack); it needs its first and
  last module connectors. An auto-connection circuit precharges the inputs so the rest can go in any
  order.
- Passive balancing: a PFET and ~10 Ω resistor per module, with a balancing LED.
- isoSPI ports J6.1/J6.2 on a short edge. Daisy chain: MST → A → B. A dead or unplugged A also cuts off B.

**MST (masterboard)** plugs directly onto HVC as a daughterboard (MST J400 ↔ HVC J1804). That one
connector carries MST's 3.3 V, CAN, its FAULT line and three hardware enable lines (CONTACTOR_EN,
HLIM_EN, LLIM_EN), all pulled down on HVC: if MST is unpowered or unplugged, every contactor is held open.
- Reads both slaveboards over isoSPI (SPI2 / port J601) every loop; three consecutive comm failures stop it.
- Limits (firmware): fault above 4.20 V or below 2.75 V per module, above 60 °C or below 0 °C;
  warnings at 4.10 V / 2.85 V / 55 °C. A high-voltage warning opens HLIM (stop charging), a
  low-voltage warning opens LLIM (stop driving); a fault raises FAULT_OUT and drops all enables.
- Holds FAULT high for ~2 s at power-up: this is the handshake HVC waits for.
- CAN: 0x200 status and fault bits, 0x201 voltage summary (pack voltage), 0x202 temperature summary,
  0x210+ per-module voltages, 0x220+ per-module temperatures.
- Jumpers: balance enable, scrutineering mode.

## 3. Control board (in the battery box)

**HVC** controls everything HV and the LV rail.
- Connectors: J1801 (20-pin) to JCT; J1802 (12-pin) to the POS board; J1803 (2-pin) to NEG; J1804 MST;
  J1806 fans; J1807 DC/DC (12 V + its thermistor); J1811 shunt breakout (isolated I2C + ALERT);
  J1805 a benchtop-only supp input.
- Drives the contactor and relay coils through low-side switches that share one coil ground,
  CONTACTOR_DIS. That ground is cut in hardware, without firmware, by the E-stop loop, the shunt's
  overcurrent ALERT, or MST.
- Power-path prioritiser (LTC4421) picks the DC/DC over supp; status lines SUPP_ACTIVE and DCDC_ACTIVE
  (active low) tell the firmware which is supplying.
- Reads both bus voltages through isolated dividers for precharge, LV current, supp voltage, the DC/DC
  thermistor, and four interrupt fault inputs: E-stop, IMD, MASTERBOARD_FAULT, HV current alert (plus
  DCDC_ACTIVE after startup).
- Switches DIST's and the MPPTs' 12 V with low-side switches (DIST_GND, MPPT_GND).
- Drives a sourcing FAULT_LED wire to the driver's BPS fault light (through JCT, DIST, DRD), so it works
  even with DRD off. Fans: enable + PWM, two battery fans.

**POS board**: POS, LLIM (motor) and HLIM (array) contactors, the motor and MPPT precharge relays and
resistors, and the motor discharge relay (latching). **NEG board**: the NEG contactor.

**Shunt + breakout**: a 100 µΩ shunt after the NEG contactor (it carries the motor, MPPT and DC/DC
returns) with an INA237 read by HVC over isolated I2C. Overcurrent ALERT at +60 A (discharge) or −20 A
(charge) opens the contactors in hardware. If the breakout is unplugged, HVC's firmware doesn't fault
(see FIRMWARE_FINDINGS #14).

**DC/DC**: pack voltage to 12 V (48 W continuous), fused from the POS side.
**Supp battery**: 12 V, sitting where a 33rd module would be; plugs into JCT, reaches HVC through JCT.

## 4. Startup, running and faults

**Startup switch** (3 positions). ON grounds STARTUP_GND, which tells HVC to connect supp to the LV rail;
the wire runs switch → DIST → trunk → JCT → HVC. The middle position holds the motor discharge relay
from supp (it drains supp if left there). Whether HVC stays on after the switch goes OFF is *uncertain*;
the simulator turns everything off.

**HVC state machine** (firmware):
1. TEL_STARTUP: turn on DIST (which powers TEL), wait ≤ 3 s for TEL's heartbeat (0x750).
2. MST_HANDSHAKE: wait ≤ 5 s for MST's FAULT line to go high then low.
3. MST_STATUS_CHECK: wait ≤ 3 s for a healthy MST status (0x200).
4. FANS_POWERUP: fans to 100 % for 1 s, then 50 %.
5. HV_CONNECT: close NEG then POS; the DC/DC starts and takes over LV from supp.
6. OPEN_DISCHARGE_RELAY: wait for the motor bus < 100 V, pulse the discharge relay open.
7. MOTOR_PRECHARGE, then MPPT_PRECHARGE: each ≥ 15 s and until the bus reaches 85 % of MST's pack
   voltage (timeout 18 s).
8. CLOSE_LLIM, then CLOSE_HLIM (and enable the MPPTs).
9. LV_POWERUP: tell DIST to power the driver boards (0x323), wait for DIST's acknowledge (0x3A2).
10. MONITORING: watch TEL, DIST and MST heartbeats (3 s timeout), MST health, the DC/DC.

**Faults**: any fault opens all contactors and latches (FAULT LED blinking) until power-cycled; CAN 0x321
says which. LV stays up on supp, so the boards keep talking. Hardware cuts (E-stop, shunt ALERT, MST)
open the contactors immediately, independent of the firmware.

**E-stop loop**: a normally-closed 12 V series loop. It leaves JCT on the trunk, runs through DIST, the
driver and canopy E-stops, and returns to JCT and HVC. Pressing a stop or unplugging any part of the loop
looks the same. HVC and DIST both sense it.

## 5. LV distribution and the driver side

**JCT** (on top of the battery case): the pack's LV interface. Topside connectors to DIST (12-pin trunk),
the MPPTs (4-pin), the battery-side E-stop, fans, chassis, CAN debug and SWD headers for HVC/MST;
underside connectors to HVC, supp and the IMD. Blade fuses with blown-fuse LEDs.

**DIST** (behind the driver): powered on when HVC grounds DIST_GND. eFuses (auto-retrying) to DRD (~1 A)
and MDI (~0.13 A) plus spares, each enabled by DIST's firmware; a power mux feeds TEL. Connectors:
J2.1 trunk, J6.1 DRD (12 V, CAN, BMS fault, supp fault), J6.3 MDI, J6.5 TEL, J6.8 startup switch and
E-stop loop, J6.9 E-stop. Current sense on each output; status LEDs through an I2C LED driver.

**DRD** (dashboard): reads the accelerator (two ADC channels) and brake, the drive-state, hazard and
eco/power switches, and drives the LCD, the lights (front/side ambers, rear red brake+turn, canopy), and
the radio push-to-talk. Drive states PARK / FORWARD / REVERSE change only with the brake held and the car
stopped; in PARK or with the brake on it commands zero throttle. Sends the motor command (0x401), polls
the motor controller, and shows speed and status. Its fault light is a hardware OR of the BMS fault
wire from HVC and its own motor-fault output.

**STR** (steering wheel): plugs into DRD's quick-connect (12 V, CAN, horn, PTT). Turn signals, cruise,
regen, next page, PTT, and the horn; shows speed on a 2-digit display. The **horn** is a fully separate
subassembly: STR's button drives HORN_EN into the horn PCB, which switches the horn's own battery; no
firmware involved.

## 6. Drivetrain

**MDI** turns DRD's CAN motor command into the Mitsuba controller's analog inputs: two 12-bit DACs for
accelerator and regen (0–5 V; ~4.7 V is full), an open-drain direction line (open = forward) and an
eco/power line. Stops the motor if no command arrives for 100 ms. Reads the motor's RTD (MAX31865 on a
breakout) and the controller's fault LED.

**Mitsuba M2096 controller**: HV from the MOTOR Anderson after LLIM; enabled by a remote shorting plug;
its CAN rides in the MDI 37-pin harness and answers data requests with frames 0/1/2 (speed, current,
temperature, faults). Separate phase and hall-sensor cables to the hub motor.

## 7. Solar array

Four Elmar MPPTs, one per array string, boosting into the array bus after HLIM through the ARRAY
Anderson. Their 12 V and CAN daisy-chain from JCT: A → B → C → D; HVC switches that 12 V. Each
broadcasts its status (0x6A0 + 0x10 per unit).

## 8. Telemetry

**TEL** listens to every CAN frame and forwards each as a fixed 24-byte packet (timestamp, ID, data,
DLC) over the radio or, on the rolling chassis, UART to a Raspberry Pi + hotspot. It hosts the GPS
(u-blox, I2C) and IMU (BNO086, I2C + interrupt) on breakout boards, the Kvaser Memorator (CAN logger),
and sends a heartbeat (0x750) that HVC requires.

## 9. CAN bus

One 500 kbit/s bus; power and CAN travel together in each harness. 120 Ω termination at STR (split
termination) and at MPPT D. Unplug a harness and the bus splits; frames only reach boards still on the
sender's side. Key IDs: 0x200–0x22x MST, 0x321 HVC faults, 0x323/0x3A2 LV power-up handshake, 0x324 HVC
state, 0x401/0x403 DRD, 0x750 TEL heartbeat, 0x6A0+ MPPTs, 0x08F89540 / 0x0885xxxx Mitsuba. The team's
DBC (`sunlink/dbc/cascadia.dbc`) decodes them.

## 10. Integration test

The team brings up the system on a bench in this order, which the simulator's **Restart unplugged**
mirrors:
1. Pack (or mock pack): module connectors into the slaveboards, check modules 1, 8, 9, 16, then the
   auto-connect jumper.
2. Control board: HVC to POS, NEG, shunt, JCT, DC/DC and MST.
3. Motor: phases and DC cables to the controller, Anderson to the pack.
4. MPPTs: CAN daisy-chained from JCT, terminated at D; array inputs from a bench supply.
5. LV boards: DIST to JCT, DRD, MDI and TEL; startup switch and E-stops to DIST and JCT.

Then they step through startup watching the HVC state, contactor sequence and precharge curves, test
E-stops and faults, spin the motor, and log CAN.

## 11. What's uncertain

Listed in [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md): whether HVC stays on after the switch goes off, the
E-stop order, what drives the canopy light, the accelerator's voltage range, the exact open-wire
reading, the fan wiring through JCT, and where the slaveboards sit in the box.
