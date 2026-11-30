# Open questions

Things the simulator had to guess. If you know the answer, let Lars Sawadsky know on Slack or
fix the named code and the matching row in [ASSUMPTIONS.md](ASSUMPTIONS.md).

## Hardware

1. With the DC/DC running, does turning the startup switch OFF drop all LV, or does HVC stay on? (#1, #26)
2. The order of the driver and canopy E-stops in the E-stop loop. (#10)
3. What drives the amber canopy BPS light? (#12)
4. The accelerator pedal's voltage when released and when floored. (#13)
5. What the ADBMS1818 actually reads for a module whose sense connector is unplugged. (#20)
6. How HVC's fan connector and JCT's fan connectors join up. (#28)
7. Where the two slaveboards sit in the battery box, and which way round. (#31)
8. Wire-harness items marked `inferred: true` in `reference/harness/harness.yaml`.

## To compare on the real car

9. **DRD 0x401 rate** while the LCD redraws (FIRMWARE_FINDINGS #8): in the simulator it stretches from
   25 ms to 30–40 ms. Log `0x401` with a Memorator and check.
10. **Precharge time** for MOTOR_PRECHARGE and MPPT_PRECHARGE. The simulator takes ~15–20 s each (the
    firmware's 15 s minimum and an assumed RC of 2.5 s).
11. **STR revision** in the car: 3.0 (matches `firmware_v4`) or 4.0? (FIRMWARE_FINDINGS #4)
