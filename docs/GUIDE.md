# Learning Cascadia's electrical system on the emulator

Eleven exercises, each about 5–10 minutes. They follow a real integration test: power up, check each
subsystem, drive, then break things on purpose. Keep the **CAN** tab and the board's side panel open:
most answers are in a frame or a pin.

Tip: click a board to see what it is, its live MCU pins, and its SWO debug console (Logs tab,
`swo:<board>`).

## 0. Set up the bench (like a real integration test)
Press **Restart unplugged**: every cable on the table is out. Plug things in following the team's own
integration-test checklist (see docs/SYSTEM.md, "Integration test"). Hover a cable end to see what it is.
1. **Pack**: each module's sense cable into its slaveboard slot (J2.k takes modules 2k−1 and 2k), then the
   isoSPI chain MST J601 → slaveboard A → B. Which modules does a slaveboard need before it powers up?
2. **Control board**: HVC to the POS board, NEG board, shunt, JCT, DC/DC and MST (it plugs straight onto
   HVC); the pack busbars to POS and NEG; NEG to the shunt; supp into JCT.
3. **Motor**: MOTOR Anderson to the controller, phases and hall sensor to the motor.
4. **MPPTs**: JCT → MPPT A → B → C → D (CAN terminated at D), each MPPT to the ARRAY Anderson and its string.
5. **LV boards**: DIST to JCT; DIST to DRD, MDI and TEL; startup switch and E-stop harnesses to DIST and JCT.
Flip the startup switch at each stage. What's the first board that wakes, and which missing cable stops HVC
in which state? (The HVC panel says what it's waiting for.)

## 1. Who's awake before startup?
Leave the startup switch OFF. Every board is dark. Switch it ON and watch which boards light up first.
- Why are HVC and MST first? (They live in the pack, on the supplemental battery.)
- What turns DIST on? Find `DIST_CTRL` in HVC's pin list. Why does TEL come on with DIST but DRD doesn't?

## 2. Follow HVC's state machine
Select HVC; its panel says what it's waiting for in each state. In the CAN tab filter `0x324` (state)
and `0x321` (faults).
- Which frame lets HVC leave TEL_STARTUP? (Filter `0x750`.)
- During MST_HANDSHAKE, watch MST's `FAULT_OUT` pin and HVC's `MASTERBOARD_FAULT` pin. What is the
  "handshake"?
- During MOTOR_PRECHARGE, watch *Motor bus* on the POS board and frame `0x328`. Why does HVC need
  MST's `0x201` to decide precharge is done?

## 3. Where does the 12 V come from?
Watch *LV from* on the supplemental battery card: it flips from `supp` to `DCDC` in HV_CONNECT. Which
two HVC input pins tell the firmware this happened? What would HVC do if `SUPP_ACTIVE` were high at boot?

## 4. Drive
Brake ON → *Drive ▶* → brake OFF → throttle. Trace the throttle through the system:
pedal voltage → DRD ADC (`0x403` RawADC1) → `0x401` ThrottleDAC → MDI's ACCEL out (V) → motor
controller → `0x08850225` → STR's display. Why does STR know the speed without talking to MDI?

## 5. Lights and the horn
Turn on the left signal, then hazards. Which board decides the blink rate? Press the horn, then
unplug **SUPP↔STR** and press it again. Does any firmware run when you honk?

## 6. Pull a CAN cable
Unplug **DIST→MDI** while driving. What happens to the motor within 100 ms, and why? (Hint: MDI's
command timeout; check MDI's `DIR`/`PWR` pins and DAC outputs.) Plug it back: MDI reboots — watch its
boot count.

## 7. Battery faults
Click a battery module (M1–M32) and raise its ΔV until something happens.
- At 4.1 V, which MST line changes and what does it do to HLIM? (warning, not a fault)
- At 4.2 V: what does MST put in `0x200`, which line goes to HVC, and what state does HVC end in?
- Why can't you clear it by lowering ΔV again? How do you clear it on the real car?
- Restart, then unplug one module's sense cable instead. Which fault does MST report, and why does
  "unplugged" look like an empty cell? Then try the isoSPI cable between slaveboard A and B: which
  modules does MST still see?

## 8. E-stops
Press the driver E-stop. Which boards notice, and how quickly? Now restart, and unplug the
**ESTOP loop** cable instead. Why is "unplugged" treated the same as "pressed"?
Bonus: read `dist/app/dist_main.h` line 3 — why didn't DIST fault on the E-stop?

## 9. Change the firmware
In `~/solar/firmware_v4`, make a visible change (e.g. a text on a DRD LCD page, or STR's
`0x580` period), then select the board and press **Flash**. Watch the build log, the reboot and your
change. Check the commit-hash frame (`0x405`/`0x583`): the last byte is now `01` (dirty build).
Revert your change and flash again.

## 10. Break the firmware
Make HVC's CAN TX queue overflow (e.g. send a burst of frames in a loop in `SendState`) and flash it.
The emulator traps the `Error_Handler` entry and shows the calling function. What happens to the
contactors? Compare with docs/FIRMWARE_FINDINGS.md #12.

---
More: docs/FIRMWARE_FINDINGS.md lists real quirks the emulator reproduces (try #1, #3, #8);
docs/SYSTEM.md describes the whole system; reference/specs/ has every board's pins, CAN frames and state machines.
