### LS: Anyone reading, edit TODO.md with ideas for changes / what would make this project better (or let me know on Slack, or make a PR). Thanks!

# Cascadia electrical system: interactive simulator

An emulated **integration test** of UBC Solar's V4 car (*Cascadia*). Every custom board (HVC, MST, DIST,
DRD, STR, TEL, MDI) runs its **real `firmware_v4` ELF** in [Renode](https://renode.io), wired together on a
virtual bench the way the harness connects them. The battery (32 modules, two slaveboards), POS/NEG
contactor boards, shunt, DC/DC, motor controller, motor, MPPTs, pedals, switches and lights are modelled
around them.

Plug and unplug any cable, flip the startup switch, press an E-stop, drive, inject pack or motor
faults, and edit the firmware and press **Flash** to reload one board while the rest keep running.
Graphics are deliberately plain: what matters is that the boards behave like the real ones, because it
*is* their firmware running.

![bench](docs/screenshot.png)

## Quick start

```
./run.sh            # then open http://127.0.0.1:8642
```

1. Set **Startup switch** to ON. HVC walks its startup state machine (TEL heartbeat → MST handshake →
   health check → fans → NEG, POS → discharge relay → motor precharge → MPPT precharge → LLIM, HLIM → LV
   power-up → MONITORING). It takes about 50 s of car time; HVC's side panel says what it's waiting for.
2. To drive: hold **Brake**, click **Drive ▶**, release the brake, then push the **Throttle**. (In PARK
   the DRD sends zero throttle; the motor controller's panel says why the motor isn't turning.)
3. Click any cable to unplug it. **Restart unplugged** starts with every cable out so you can set the
   bench up yourself in the order of a real integration test.

New to the electrical system? Read **[docs/SYSTEM.md](docs/SYSTEM.md)**, then work through
**[docs/GUIDE.md](docs/GUIDE.md)**: eleven hands-on exercises, from setting up the bench to breaking the
firmware.

## Using the interface

- **Click a board or device** to inspect it: what it is, its controls, live MCU pin levels, fault
  injection, and for boards the SWO/printf debug console.
- **Click a cable** to plug/unplug it. Hover to see what it carries.
- **Scroll** to zoom, **drag** to pan, `0` or **Fit** to see the whole bench.
- **Bottom tabs**: CAN (every frame decoded with the team's DBC; send your own frames like a USB-CAN
  dongle), Logs (SWO consoles, UARTs, build/flash output), Telemetry (what the pit receives from TEL).
- **Flash**: edit code in the firmware repo, select the board, press Flash. The board's CMake build runs
  and, if it succeeds, that board reloads and resets. A board whose sources changed since it was loaded
  gets a highlighted Flash button.
- **Paths**: set where the `firmware_v4` and `sunlink` (DBC) checkouts are. *Save and restart* applies
  them and resets the bench.
- When firmware enters `Error_Handler` or a fault handler, it's trapped and shown as an alert with the
  calling function.

## Setup (once)

Needs Linux, Python 3.11+, and checkouts of `firmware_v4` and `sunlink` (defaults `~/solar/firmware_v4`
and `~/solar/sunlink`; change them in **Paths** or with `ELEC_FIRMWARE_DIR` / `ELEC_SUNLINK_DIR`).

1. `~/solar/firmware_v4/sim/setup/setup.sh`: installs the pinned Renode build the simulator uses.
2. Arm GCC 14.3 at `~/.local/opt/arm-gnu-toolchain-14.3.rel1-x86_64-arm-none-eabi` (or set
   `ELEC_ARM_TOOLCHAIN` to its `bin/` dir). Download it from Arm's GNU toolchain page; no root needed.
3. `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`
4. `./run.sh`: builds any board that hasn't been built yet, then serves the UI.

Other knobs: `ELEC_BUILD_TYPE` (Debug), `ELEC_BOARD_MIPS` (e.g. `drd=48`), `ELEC_STEP_MS`,
`ELEC_QUANTUM_S` (keep ≤ 1 ms: longer quanta lose SysTick ticks), `ELEC_HVC_ADC_DECIMATION` (default 5;
set 1 for exact HVC ADC timing).

**Speed**: seven Cortex-M3s don't fit in real time; expect ~0.5–0.7× (the top bar shows the factor).
Firmware timing is unaffected, because every board sees correct virtual time.

## Tests

`.venv/bin/pytest tests -v` boots the whole car and runs 17 end-to-end scenarios: startup, driving,
turn signals, LCD pages, horn, RTD unplug, module over-voltage, sense-cable unplug, isoSPI break,
E-stop, TEL heartbeat loss, motor-controller fault, motor over-temperature, PTT, eFuse trip, MPPT chain
and MST unplug, unplugged restart (~12 min).

## What's in here

| Path | What |
|---|---|
| `emulator/` | the simulator: `layout.py` (bench devices, connectors, cables), `plant.py` (everything outside the MCUs: power network, contactors, pack, motor, MPPTs, sensors), `canbus.py`, `sim.py`, `server.py`, `renode/` (board scripts + C# peripheral models) |
| `web/` | browser UI |
| `tests/` | whole-car regression tests |
| `tools/` | scenario scripts, perf tools, the Altium SchDoc extractor |
| `docs/SYSTEM.md` | how the whole electrical system works (start here) |
| `docs/GUIDE.md` | learning exercises |
| `docs/ASSUMPTIONS.md` | every modelling assumption, with its status (confirmed / likely / uncertain) and source |
| `docs/FIRMWARE_FINDINGS.md` | firmware issues the simulator exposed |
| `docs/OPEN_QUESTIONS.md` | things only a person on the team (or the real car) can answer |
| `docs/PROTOCOL.md`, `docs/RENODE_NOTES.md` | UI↔server protocol; Renode quirks and workarounds |
| `reference/` | supporting data: firmware I/O specs, board pinouts, the harness (see below) |

### How the system works

**[docs/SYSTEM.md](docs/SYSTEM.md)** is the master description of Cascadia's electrical system as the
simulator models it: the battery and BMS, the control board, startup and faults, LV distribution, the
driver side, drivetrain, solar array, telemetry, CAN, and how an integration test is run. Each
modelling choice and how sure it is (confirmed / likely / uncertain) is in
[docs/ASSUMPTIONS.md](docs/ASSUMPTIONS.md).

Supporting data in `reference/`:

| Path | Contents |
|---|---|
| `specs/firmware_io_bms.md`, `specs/firmware_io_pas.md` | per-board firmware I/O: GPIOs with polarity, ADC scaling, I2C/SPI devices, CAN TX/RX, state machines (cites `firmware_v4` file:line) |
| `boards/<BOARD>/connectors.md`, `boards/README.md` | connector and MCU pinouts extracted from the Altium schematics |
| `harness/harness.yaml` | the system wire harness: every cable, its ends, connectors and signals |

`tools/altium_extract.py` regenerates `boards/` from Altium projects placed in `reference/altium/`
(not committed).

## Limitations

Not emulated: the CAN physical layer (no ACK/error frames or bus-off), watchdog resets, analog noise,
the IMD (not fitted), Raspberry Pi/hotspot, radio audio, the charger. Boards without firmware in
`firmware_v4` (JCT, slaveboards, POS/NEG, MPPTs, Mitsuba) are behavioural models. Open hardware
questions are listed in `docs/OPEN_QUESTIONS.md` and marked *uncertain* in `docs/ASSUMPTIONS.md`.
