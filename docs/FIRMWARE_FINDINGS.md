# Firmware findings

Things noticed in `firmware_v4` (main @ 458663a) while building the emulator. Each was checked in the
source; "seen in emulator" means the emulator reproduces the effect. None of these were changed —
the emulator runs the firmware as-is.

| # | Board | Finding | Where | Effect |
|---|---|---|---|---|
| 1 | DIST | `BENCHTOP_TESTING` is defined, so DIST ignores its ESTOP input. | `dist/app/dist_main.h:3` | Pressing an E-stop faults HVC (opening contactors) but DIST stays in NORMAL until HVC's fault frame reaches it. Comment it out for the car. |
| 2 | DIST | `0x3A2` (LV power-up acknowledge) is sent every 500 ms in every state, not only after `0x323`. | `dist/app/fsm.c` (`send_lv_on_if_due`) | HVC's LV_POWERUP check can be satisfied by DIST before DIST has actually turned the rails on (not yet demonstrated in the emulator). |
| 3 | STR | Turn-signal pins are "switched in hardware, corrected in code" in the EXTI handler, but `GPIOInitState()` reads them un-swapped. | `str/driver/gpio_driver.c` | If a lever is on at boot, the wrong signal is initialised; after that, every flick toggles the right one, so the two stay inverted until both are cycled. To try it: turn on *Left signal* before STR boots (not yet verified in the emulator). |
| 4 | STR | `firmware_v4`'s STR pin map doesn't match the STR **Rev 4.0** schematic in Altium (RTS_IN, LTS_IN, NEXT_PAGE, HEARTBEAT, DEBUG_LED on different pins; CRUISE_INC/DEC, REGEN unconnected). | `str/cube/Core/Inc/main.h` vs `reference/boards/STR/connectors.md` | The firmware targets STR 3.0 (the board in the car per the architecture doc). Flashing it onto a 4.0 board won't work. The emulator models 3.0 pins. |
| 5 | DRD | `calculate_soc_flagHandle` is declared but never created (`osEventFlagsNew` never called); `TasksCalculateSoc` waits on a NULL handle. | `drd/cube/Core/Src/freertos.c:109` | SoC is never calculated on the DRD. |
| 6 | DRD | `BRK_IN` interrupts on the *falling* edge but is polled as *active high*. | `drd/cube/Core/Src/gpio.c`, `drd/app/drive_state.c` | The immediate "zero torque" ISR path fires on brake *release*, not press. The 25 ms poll is what actually handles braking. |
| 7 | DRD | `0x500` (debug state request) is handled in `can_app.c` but not in any acceptance filter. | `drd/driver/can_driver.c` | That frame never reaches the DRD. |
| 8 | DRD | The motor command (`0x401`, nominally every 25 ms) runs from a Low-priority task while LCD drawing runs at Normal priority. | `drd/runtime/tasks.c` | Seen in emulator: `0x401` drops to ~25–35 Hz while the LCD redraws. MDI's 100 ms command timeout still holds, but with little margin when the screen is busy. Worth measuring on hardware. |
| 9 | MST | Temperatures are packed as `(uint8_t)temp >> 8` (cast before shift), so the high byte is always 0. | `mst/app/can_messages.c:113,182` | Sub-zero temperatures are sent as large positive values in `0x202`/`0x220–0x227`. |
| 10 | TEL | `DiagnosticsInit()` *declares* `void McuHealthDriverInit(void);` instead of calling it. | `tel/app/diagnostics.c:28` | The ADC is never calibrated; MCU Vdd/temperature readings are uncalibrated. |
| 11 | TEL, STR | `vdd = 1200 * 4095 / vrefint_raw` with no zero check. | `*/driver/mcu_health_driver.c` | Division by zero if the VREFINT read fails. |
| 12 | HVC | CAN `AutoRetransmission` is disabled and `CAN_ErrorCallback` isn't hooked to `HAL_CAN_ErrorCallback`; a 32-deep TX queue overflow calls `Error_Handler()` (opens all contactors). | `hvc/driver/can_driver.c` | Any TX stall longer than ~0.5 s faults the car. |
| 13 | HVC | Firmware defaults to an INA237 at 0x45 (`shunt_runtime.h`), while the HVC/shunt hardware docs and BOM list an INA228. | `hvc/runtime/shunt_runtime.h` | Resolved: the shunt DR doc says the breakout is fitted with an INA237 (U2), so the firmware default is right; the BOM and architecture doc are stale. |
| 14 | HVC | An I2C error from the shunt monitor only resets the driver state (`HAL_I2C_ErrorCallback`); nothing raises a fault. | `hvc/driver/i2c_driver.c:247` | In the emulator, unplugging the shunt breakout cable leaves HVC in MONITORING with no current readings and no overcurrent ALERT. Worth a heartbeat/timeout check. |
