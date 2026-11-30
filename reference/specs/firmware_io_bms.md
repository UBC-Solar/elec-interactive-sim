# Emulator I/O & Behaviour Spec: `hvc`, `mst`, `dist` (`firmware_v4`)

All three boards use **STM32F103RCT6** (72 MHz SYSCLK from 8 MHz HSE × PLL9, APB1 = 36 MHz, APB2 = 72 MHz, bare-metal superloop, no FreeRTOS). All CAN buses run at **500 kbps** (`Prescaler=4, BS1=15TQ, BS2=2TQ, SJW=1TQ`).

---

## 1. HVC (`firmware/components/hvc`)

### 1.1 GPIO Table
Sources: [main.h](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/Core/Inc/main.h#L60-L125), [gpio.c](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/Core/Src/gpio.c#L54-L128), [hvc.ioc](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/hvc.ioc#L153-L302). All GPIO inputs/outputs use `GPIO_NOPULL`; all outputs reset to `GPIO_PIN_RESET` in `MX_GPIO_Init()`.

| Port/Pin | Name | Direction / Mode | Active Level | Pull | Physical Role |
|---|---|---|---|---|---|
| `PA1` | `THERMISTOR` | Analog (`ADC1_IN1`) | Analog | — | DCDC NTC thermistor divider |
| `PA2` | — | AF_PP (`USART2_TX`) | — | — | USART2 TX (unused by app) |
| `PA3` | — | Input (`USART2_RX`) | — | `NOPULL` | USART2 RX (unused by app) |
| `PA4` | `MOTOR_PRECHARGE` | Analog (`ADC1_IN4`) | Analog | — | Motor-side HV sense via HCNR201 |
| `PA5` | `MPPT_PRECHARGE` | Analog (`ADC1_IN5`) | Analog | — | MPPT-side HV sense via HCNR201 |
| `PA6` | `MASTERBOARD_FAULT` | EXTI (`EXTI9_5`, both edges) + polled | High = fault / MST init | `NOPULL` | Connected to MST `FAULT_OUT` (`PC9`) |
| `PA7` | `SUPP_SENSE` | Analog (`ADC1_IN7`) | Analog | — | Supplemental battery voltage divider |
| `PA8` | `DEBUG_LED` | Output PP | High = on (unused in FSM) | `NOPULL` | Debug LED |
| `PA9` | `MPPT_CTRL` | Output PP | High = on | `NOPULL` | Enables MPPT after HLIM closes |
| `PA10` | `DIST_CTRL` | Output PP | High = on | `NOPULL` | Powers DIST board (and thus TEL) |
| `PA11` | — | Input (`CAN_RX`) | — | `NOPULL` | CAN1 RX (default pins, no remap) |
| `PA12` | — | AF_PP (`CAN_TX`) | — | — | CAN1 TX |
| `PA13/14/PB3` | SWD/SWO | Debug (`SWDIO/SWCLK/TRACESWO`) | — | — | SWO debug prints (`DEBUG_IO_PRINT`) |
| `PB0` | `SUPP_ACTIVE` | EXTI (`EXTI0`, both edges; ISR no-op) + polled | **Low = supp supplying LV** | `NOPULL` | Power-path prioritizer status (supp active) |
| `PB1` | `LV_CURR_SENSE` | Analog (`ADC1_IN9`) | Analog | — | LV current sensor (TMCS2209A3U) |
| `PB2` | `BOOT1` | Input | — | `NOPULL` | Boot strapping pin (unread) |
| `PB6` | — | AF_OD (`I2C1_SCL`) | — | — | I2C1 SCL to INA237/INA228 |
| `PB7` | — | AF_OD (`I2C1_SDA`) | — | — | I2C1 SDA to INA237/INA228 |
| `PB8` | `FAN_PWM` | AF_PP (`TIM4_CH3` PWM1) | High = duty | — | Pack fan PWM (`ARR=65535`, ~1.1 kHz at 72 MHz) |
| `PB9` | `FAN_CTRL` | Output PP | High = on | `NOPULL` | Pack fan power enable |
| `PB10` | `POS_CTRL` | Output PP | High = closed (`CONTACTOR_CLOSE`) | `NOPULL` | Positive main HV contactor |
| `PB11` | `LLIM_CTRL` | Output PP | High = closed | `NOPULL` | Motor-side HV contactor (LLIM) |
| `PB12` | `MOTOR_PC_CTRL` | Output PP | High = closed | `NOPULL` | Motor precharge contactor |
| `PB13` | `HLIM_CTRL` | Output PP | High = closed | `NOPULL` | MPPT-side HV contactor (HLIM) |
| `PB14` | `MPPT_PC_CTRL` | Output PP | High = closed | `NOPULL` | MPPT precharge contactor |
| `PB15` | `DISCHARGE_TOGGLE_OFF` | Output PP | High = 250 ms open pulse | `NOPULL` | Latching discharge relay open coil |
| `PC0` | `LV_12V_SENSE` | Analog (`ADC1_IN10`) | Analog | — | 12 V LV rail voltage divider |
| `PC1` | `GPIO2` | Output PP | Unused | `NOPULL` | Spare output |
| `PC2` | `IMD_GPIO_IN` | EXTI (`EXTI2`, both edges) + polled | High = insulation fault | `NOPULL` | IMD fault input |
| `PC4` | `ESTOP` | EXTI (`EXTI4`, both edges) + polled | High = ESTOP pressed | `NOPULL` | Emergency stop input |
| `PC5` | `DCDC_ACTIVE` | EXTI (`EXTI9_5`, both edges) + polled | **Low = DCDC supplying LV** | `NOPULL` | Power-path prioritizer status (DCDC active) |
| `PC6` | `NEG_CTRL` | Output PP | High = closed | `NOPULL` | Negative main HV contactor |
| `PC7` | `ESTOP_LED` | Output PP | High = on | `NOPULL` | ESTOP indicator LED (latched on ESTOP) |
| `PC8` | `FAULT_LED` | Output PP | High = on (blinks 200 ms) | `NOPULL` | Fault indicator LED |
| `PC9` | `SUPP_LOW_LED` | Output PP | High = on (`supp < 10500 mV`) | `NOPULL` | Low supplemental battery LED |
| `PC10` | `HV_CURRENT_ALERT` | EXTI (`EXTI15_10`, both edges) + polled | High = alert tripped | `NOPULL` | Shunt monitor ALERT pin |
| `PC11` | `IMD_CTRL` | Output PP | High = enabled (set in `Reset()`) | `NOPULL` | IMD power/enable control |

### 1.2 ADC
- **Peripheral & Mode**: `ADC1` (12 MHz clock, `ADCPCLK2_DIV6`), 6-channel scan, `ContinuousConvMode=DISABLE`, externally triggered by `TIM3_TRGO` at **10 kHz** (`Prescaler=0, Period=7199`, 72 MHz / 7200 = 100 µs) ([tim.c](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/Core/Src/tim.c#L44-L59)), circular `DMA1_Channel1` into `adc_buffer[6 * 100 * 2]` ([adc_driver.c](file:///home/lars/solar/firmware_v4/firmware/components/hvc/driver/adc_driver.c#L9-L26)). Self-calibrated at startup (`HAL_ADCEx_Calibration_Start`).
- **Averaging**: Half-transfer & transfer-complete ISRs average 100 samples per channel (update rate 100 Hz), subtract `ADC_ERROR_BIAS` (`0`, [hvc_defs.h:190](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/hvc_defs.h#L190)), clamp `0..4095`, and convert to pin mV: `V_pin_mV = (uint64_t)raw * 3300 / 4095` ([adc_driver.c:64](file:///home/lars/solar/firmware_v4/firmware/components/hvc/driver/adc_driver.c#L64)).
- **Channel Map & Engineering Formulas** ([adc_runtime.c:12-35](file:///home/lars/solar/firmware_v4/firmware/components/hvc/runtime/adc_runtime.c#L12-L35), [hvc_defs.h:197-275](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/hvc_defs.h#L197-L275)):

| Rank | Channel | Pin | Signal | Formula (from `V_pin_mV`) |
|---|---|---|---|---|
| 1 | `ADC_CHANNEL_1` | `PA1` | `dcdc_temp_mc` (m°C) | `V_uV = V_pin_mV * 1000`; piecewise-linear LUT ([adc_driver.c:134-213](file:///home/lars/solar/firmware_v4/firmware/components/hvc/driver/adc_driver.c#L134-L213)) for NTC (`R_T` high-side, 10 kΩ low-side, `V_T = 3300000 * 10000 / (10000 + R_T)`): 25 °C = 1.65 V, 80 °C = 2.932 V (fault > 80000 m°C) |
| 2 | `ADC_CHANNEL_4` | `PA4` | `motor_precharge_mv` (mV) | `V_pin_mV * 63127 / 1000` (63.127×) |
| 3 | `ADC_CHANNEL_5` | `PA5` | `mppt_precharge_mv` (mV) | `V_pin_mV * 63858 / 1000` (63.858×) |
| 4 | `ADC_CHANNEL_7` | `PA7` | `supp_mv` (mV) | `V_pin_mV * 5700 / 1000` (5.7×; 4.7k + 1k divider) |
| 5 | `ADC_CHANNEL_9` | `PB1` | `lv_current_ma` (mA) | `(V_pin_mV - 330) * 1000 / 200` (TMCS2209A3U: 330 mV zero offset, 200 mV/A) |
| 6 | `ADC_CHANNEL_10` | `PC0` | `lv_12v_mv` (mV) | `V_pin_mV * 5700 / 1000` (5.7×) |

### 1.3 Buses
- **I2C1 (`PB6/PB7`, 100 kHz, 7-bit) — Shunt Monitor (`INA237` selected by default; `INA228` compile option)**:
  - **Address**: 7-bit `0x45` (`SHUNT_I2C_ADDRESS = 0x45 << 1 = 0x8A`, [shunt_runtime.h:24](file:///home/lars/solar/firmware_v4/firmware/components/hvc/runtime/shunt_runtime.h#L24)).
  - **Timeout**: `HAL_MAX_DELAY` on all blocking `HAL_I2C_Mem_Write`/`HAL_I2C_Mem_Read` calls ([i2c_driver.c:120,174](file:///home/lars/solar/firmware_v4/firmware/components/hvc/driver/i2c_driver.c#L120)).
  - **Init Writes** (`SHUNT_Init()`, [shunt_runtime.c:54-164](file:///home/lars/solar/firmware_v4/firmware/components/hvc/runtime/shunt_runtime.c#L54-L164), big-endian 16-bit):
    - `0x00` (`CONFIG`): `0x0010` (`ADCRANGE = 1`, ±40.96 mV)
    - `0x01` (`ADC_CONFIG`): `0xAAB9` (`MODE=0xA` continuous shunt, `VBUSCT=VSHCT=VTCT=5` (1052 µs), `AVG=1` (4 samples))
    - `0x0B` (`DIAG_ALRT`): `0xA001` (`ALATCH=1, SLOWALERT=1, MEMSTAT=1`)
    - `0x0C` (`SOVL`): `0x12D7` (`60 * 100496 / 1250 = 4823`)
    - `0x0D` (`SUVL`): `0xF9B9` (`-(20 * 100496 / 1250) = -1607`)
  - **Periodic Read** (every 10 ms via `SendShuntCurrent()`): reads **2 bytes** (INA237; 3 bytes if INA228) from `0x04` (`VSHUNT`), big-endian signed `int16_t`.
    - Scaling ([shunt_runtime.c:206-219](file:///home/lars/solar/firmware_v4/firmware/components/hvc/runtime/shunt_runtime.c#L206-L219)): `V_nV = raw * 1250`, `uncal_mA = V_nV * 1000 / 100496`, `I_mA = uncal_mA * 101204 / 100000 - 98`.
  - **Alert Read** (on `HV_CURRENT_ALERT` high): reads **2 bytes** from `0x0B` (`DIAG_ALRT`); bit 6 (`0x0040`) = `overcurrent`, else `reverse_current` ([shunt_runtime.c:238-254](file:///home/lars/solar/firmware_v4/firmware/components/hvc/runtime/shunt_runtime.c#L238-L254)).
- **USART2 (`PA2/PA3`, 115200 8N1, DMA1_Ch7 TX)**: initialized in `HVC_Init()`, never called in normal FSM.

### 1.4 CAN
- **Hardware**: `CAN1` on `PA11/PA12`, `AutoRetransmission=DISABLE` ([can.c:49](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/Core/Src/can.c#L49)), 32-slot software TX queue (overflow calls `Error_Handler()`).
- **TX Messages** ([can_messages.h:24-36](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/can_messages.h#L24-L36), [can_messages.c:58-376](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/can_messages.c#L58-L376); all **big-endian**):

| ID | Type | Period / Trigger | DLC | Payload |
|---|---|---|---|---|
| `0x320` | Std | 10 ms | 4 | `int32` shunt current (mA, negative = charging) |
| `0x321` | Std | 200 ms | 3 | Fault bitmask (MSB first): `[0]` b7=estop, b6=imd, b5=mst_fault, b4=mst_unhealthy, b3=overcurrent, b2=reverse_current, b1=dist_fault, b0=dcdc_fault; `[1]` b7=supp_fault, b6=watchdog, b5=dcdc_overtemp, b4=tel_startup_to, b3=mst_hs_to, b2=mst_stat_to, b1=hv_conn_to, b0=open_dch_to; `[2]` b7=motor_pc_to, b6=mppt_pc_to, b5=lv_pwr_to, b4=tel_hb_to, b3=mst_hb_to, b2=dist_hb_to |
| `0x322` | Std | 1000 ms | 4 | `uint32` heartbeat counter |
| `0x323` | Std | 500 ms in `STATE_LV_POWERUP` | 1 | `[0]=0x01` (LV powerup request to DIST) |
| `0x324` | Std | 200 ms | 1 | `[0]=(uint8)g_state` (`0..13`, see `FsmState` enum) |
| `0x325` | Std | 200 ms | 2 | `int16` LV current (mA) |
| `0x326` | Std | 200 ms | 4 | `int32` DCDC temp (m°C) |
| `0x327` | Std | 200 ms | 4 | `uint32` supplemental battery voltage (mV) |
| `0x328` | Std | 200 ms | 4 | `int32` motor precharge voltage (mV) |
| `0x329` | Std | 200 ms | 4 | `int32` MPPT precharge voltage (mV) |
| `0x32A` | Std | 200 ms | 4 | `uint32` 12 V LV rail voltage (mV) |
| `0x32B` | Std | 1000 ms | 5 | `[0..3]` git SHA (BE), `[4]` dirty flag |
| `0x1806E5F4` | **Ext** | On `0x18FF50E5` RX in `MONITORING` (`CHARGE_BATTERY` only) | 6 | `[0:1]` max V (0.1 V/bit, `1344`), `[2:3]` max I (0.1 A/bit, `137`), `[4]` switch (`0`), `[5]` enable (`0` first msg, then `1`) |

- **RX Filters & Handlers** (32-bit ID-list mode across banks 0–2 + ext bank 3, [can_messages.c:404-465](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/can_messages.c#L404-L465)):
  - `0x750` (Std, TEL heartbeat): sets `tel_heartbeat_received`.
  - `0x3A0` (Std, DIST heartbeat): sets `dist_heartbeat_received`.
  - `0x3A1` (Std, DIST fault): sets `g_fault_flags.dist_fault = true` (any payload).
  - `0x3A2` (Std, DIST LV powerup ack): sets `lv_powerup_received` (any payload).
  - `0x200` (Std, MST heartbeat): sets `mst_heartbeat_received`; `mst_healthy = (data[4] == 0) && ((data[5] & 1) == 0)`.
  - `0x201` (Std, MST volt summary): `mst_pack_voltage_mv` = **little-endian** `int32` from `data[0..3]`.
  - `0x18FF50E5` (Ext, charger status): copies 8 bytes into `charger_status_data`, sets `charger_status_received`.

### 1.5 Behaviour & State Machine
- **Watchdog**: `IWDG` active (`Prescaler=32, Reload=1250` → **~1.0 s** at 40 kHz LSI; refreshed every main-loop pass in [main.c:121](file:///home/lars/solar/firmware_v4/firmware/components/hvc/cube/Core/Src/main.c#L121)). On IWDG reset (`RCC_CSR_IWDGRSTF`), `FSM_Init()` starts directly in `STATE_FAULT` with `watchdog_fired=true` ([fsm.c:81-89](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/fsm.c#L81-L89)).
- **Startup & FSM States** ([fsm.c:187-651](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/fsm.c#L187-L651), [hvc_defs.h:221-287](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/hvc_defs.h#L221-L287)):
  0. `STATE_RESET`: checks startup fault pins (`ESTOP==1`, `IMD_GPIO_IN==1`, `HV_CURRENT_ALERT==1`, `SUPP_ACTIVE==1` → `supp_fault`); opens all 6 contactors, sets `DISCHARGE_TOGGLE_OFF=0, FAN_CTRL=0, MPPT_CTRL=0, DIST_CTRL=0, IMD_CTRL=1`. Immediately → `STATE_TEL_STARTUP` (or `STATE_FAULT`).
  1. `STATE_TEL_STARTUP`: sets `DIST_CTRL=1`; waits for `0x750` (TEL heartbeat) within `3000 ms`. On RX: enables 3000 ms heartbeat checks for TEL & DIST → `STATE_MST_HANDSHAKE`.
  2. `STATE_MST_HANDSHAKE`: waits for `MASTERBOARD_FAULT` (`PA6`) to be seen `HIGH` then `LOW` within `5000 ms`. On `LOW`: arms `mst_irq_armed=true` → `STATE_MST_STATUS_CHECK`.
  3. `STATE_MST_STATUS_CHECK`: waits for `mst_healthy==true` (from `0x200`) within `3000 ms`. On healthy: enables 3000 ms MST heartbeat & health check → `STATE_FANS_POWERUP`.
  4. `STATE_FANS_POWERUP`: `FAN_CTRL=1`, `TIM4_CH3=65535` (100%) for `1000 ms`, then `32767` (50%) → `STATE_HV_CONNECT`.
  5. `STATE_HV_CONNECT`: wait `200 ms` → `NEG_CTRL=1`; wait `200 ms` → `POS_CTRL=1`; wait until `DCDC_ACTIVE==0 && SUPP_ACTIVE==1` and `200 ms` elapsed (timeout `3600 ms`). Arms `dcdc_irq_armed=true` → `STATE_OPEN_DISCHARGE_RELAY`.
  6. `STATE_OPEN_DISCHARGE_RELAY`: waits for `motor_precharge_mv < 100000 mV` (timeout `3000 ms`), then pulses `DISCHARGE_TOGGLE_OFF=1` for `250 ms`, then `0` → `STATE_MOTOR_PRECHARGE`.
  7. `STATE_MOTOR_PRECHARGE`: `MOTOR_PC_CTRL=1`; waits for `motor_precharge_mv >= 85% * mst_pack_voltage_mv` AND `>= 15000 ms` (timeout `18000 ms`) → `STATE_MPPT_PRECHARGE`.
  8. `STATE_MPPT_PRECHARGE`: `MPPT_PC_CTRL=1`; waits for `mppt_precharge_mv >= 85% * mst_pack_voltage_mv` AND `>= 15000 ms` (timeout `18000 ms`) → `STATE_CLOSE_LLIM`.
  9. `STATE_CLOSE_LLIM`: `LLIM_CTRL=1`; after `200 ms`, `MOTOR_PC_CTRL=0` → `STATE_CLOSE_HLIM`.
  10. `STATE_CLOSE_HLIM`: `HLIM_CTRL=1`; after `200 ms`, `MPPT_PC_CTRL=0`, `MPPT_CTRL=1` → `STATE_LV_POWERUP`.
  11. `STATE_LV_POWERUP`: sends `0x323` every `500 ms`; waits for `0x3A2` within `3000 ms` → `STATE_MONITORING`.
  12. `STATE_MONITORING`: faults if `dcdc_temp_mc > 80000` (80 °C); if `CHARGE_BATTERY`, replies to `0x18FF50E5` with `0x1806E5F4`.
  13. `STATE_FAULT` (latching): `dcdc_irq_armed=false`, opens all 6 contactors, `DISCHARGE_TOGGLE_OFF=0`, `MPPT_CTRL=0`, keeps `DIST_CTRL=1` (fans stay on), blinks `FAULT_LED` every `200 ms`.
- **Background checks (every pass)**: `SUPP_LOW_LED = (supp_mv < 10500)`; heartbeat timeouts (`3000 ms`) once enabled; any set bit in `g_fault_flags` transitions to `STATE_FAULT`. Fault flags never clear until reset.

### 1.6 Emulation Gotchas
- **I2C hang on absent shunt**: `SHUNT_Init()` and `SendShuntCurrent()` use `HAL_MAX_DELAY` ([i2c_driver.c:120,174](file:///home/lars/solar/firmware_v4/firmware/components/hvc/driver/i2c_driver.c#L120)). An unmodeled/stalled I2C1 device will hang and trigger the 1 s IWDG reset → `STATE_FAULT` on reboot.
- **`HAL_ADCEx_Calibration_Start()`** runs in `ADC_Init()` — Renode's STM32F1 ADC must clear `CR2_CAL`.
- **Startup pin levels**: `SUPP_ACTIVE` (`PB0`) **must be LOW** at boot, and `ESTOP`, `IMD_GPIO_IN`, `HV_CURRENT_ALERT` **must be LOW**, or `Reset()` immediately faults.
- **`SHUNT_IsOvercurrent()` in ISR**: called directly inside `EXTI15_10_IRQHandler` with blocking I2C (`HAL_MAX_DELAY`) if `HV_CURRENT_ALERT` goes high; I2C1 priority is `0` vs EXTI priority `1`, so it works in hardware, but your I2C model must respond to `0x0B` reads.
- **CAN TX queue overflow**: `CAN_ErrorCallback()` is **not** wired to `HAL_CAN_ErrorCallback` in `hvc/cube/Core/Src/stm32f1xx_it.c`, and `AutoRetransmission=DISABLE` — if CAN TX mailboxes fail without firing `TxMailboxComplete`/`Abort`, the 32-entry queue overflows → `Error_Handler()` (opens contactors, halts).
- **Compile-time switches** ([hvc_defs.h:30-103,298](file:///home/lars/solar/firmware_v4/firmware/components/hvc/app/hvc_defs.h#L30-L103)): `HVC_TEST` (`TEST_NONE`), `FAKE_MST_*`, `FAKE_PRECHARGE_VOLTAGE`, `IGNORE_MST_FAULT`, `CHARGE_BATTERY` (all `false` by default).

---

## 2. MST — Masterboard BMS (`firmware/components/mst`)

### 2.1 GPIO Table
Sources: [main.h](file:///home/lars/solar/firmware_v4/firmware/components/mst/cube/Core/Inc/main.h#L60-L78), [gpio.c](file:///home/lars/solar/firmware_v4/firmware/components/mst/cube/Core/Src/gpio.c#L54-L85), [mst.ioc](file:///home/lars/solar/firmware_v4/firmware/components/mst/cube/mst.ioc#L84-L149). All GPIOs use `GPIO_NOPULL`; outputs reset to `GPIO_PIN_RESET` in `MX_GPIO_Init()`.

| Port/Pin | Name | Direction / Mode | Active Level | Pull | Physical Role |
|---|---|---|---|---|---|
| `PA13/14/PB3` | SWD/SWO | Debug | — | — | SWD + SWO |
| `PB1` | `LED_OUT` | Output PP | High = on | `NOPULL` | On when any of HLIM/LLIM/Contactor is disabled; toggles in error handlers |
| `PB2` | `BOOT1` | Input | — | `NOPULL` | Boot strapping pin (unread) |
| `PB6` | — | AF_PP (`USART1_TX`, **remapped**) | — | — | Debug UART1 TX (115200 8N1, DMA1_Ch4) |
| `PB7` | — | Input (`USART1_RX`, **remapped**) | — | `NOPULL` | Debug UART1 RX (unused) |
| `PB8` | — | Input (`CAN_RX`, **remapped `CAN1_2`**) | — | `NOPULL` | CAN1 RX |
| `PB9` | — | AF_PP (`CAN_TX`, **remapped `CAN1_2`**) | — | — | CAN1 TX |
| `PB12` | `SPI_ADBMS_NSS` | Output PP (soft CS) | **Low = selected** | `NOPULL` | isoSPI CS to ADBMS1818 daisy chain |
| `PB13` | — | AF_PP (`SPI2_SCK`) | — | — | SPI2 SCK (562.5 kHz, Mode 3: CPOL=1, CPHA=1) |
| `PB14` | — | Input (`SPI2_MISO`) | — | `NOPULL` | SPI2 MISO |
| `PB15` | — | AF_PP (`SPI2_MOSI`) | — | — | SPI2 MOSI |
| `PC0` | `BALANCE_EN_IN` | Input (polled) | High = balance enabled | `NOPULL` | Cell balancing enable switch |
| `PC1` | `SCRUTINEERING_EN_IN` | Input (polled) | High = scrutineering mode | `NOPULL` | Scrutineering mode switch |
| `PC9` | `FAULT_OUT` | Output PP | **High = fault / init handshake** | `NOPULL` | Wired to HVC `MASTERBOARD_FAULT` (`PA6`) |
| `PC10` | `LLIM_DIS_OUT` | Output PP | **High = LLIM disabled** (Low = enabled) | `NOPULL` | Disables LLIM on low-voltage warning (`<= 2850 mV`) |
| `PC11` | `HLIM_DIS_OUT` | Output PP | **High = HLIM disabled** (Low = enabled) | `NOPULL` | Disables HLIM on high-voltage warning (`>= 4100 mV`) |
| `PC12` | `CONTACTOR_DIS_OUT` | Output PP | **High = contactors disabled** (Low = enabled) | `NOPULL` | Disables contactors on any pack fault |

### 2.2 ADC
- **None** on the STM32 MCU. All cell voltages and thermistor voltages are digitized by the external **ADBMS1818** chain over SPI2.
- **Voltage scaling** ([module_data.c:227-232](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/module_data.c#L227-L232)): 16-bit LE register value (100 µV/LSB) → `voltage_mv = raw / 10`.
- **Thermistor scaling** ([module_data.c:17-37,159-164,268-306,342-350](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/module_data.c#L17-L37)): 16-bit LE AUX register value (100 µV/LSB) → `uV = raw * 100`. Piecewise-linear LUT with `V_T = 3000000 * R_T / (10000 + R_T)` (NTC on low side, 10 kΩ pull-up to 3.0 V `VREF2`; 25 °C = 1.50 V, 60 °C = 0.598 V, 0 °C = 2.295 V).

### 2.3 Buses
- **SPI2 (`PB13/PB14/PB15`, soft CS `PB12`, 562.5 kHz, CPOL=HIGH, CPHA=2EDGE, MSB-first) — 2× ADBMS1818 Daisy Chain** ([spi_driver.c](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/spi_driver.c#L100-L378), [module_data.c](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/module_data.c#L43-L417)):
  - **Framing**: Every command is 4 bytes: `[CMD_HI, CMD_LO, PEC_HI, PEC_LO]` using CRC-15 (`poly=0x4599`, init `0x0010`, left-shifted 1 bit, LSB=0). After setting `CS=HIGH`, driver clocks 4 dummy RX bytes ([spi_driver.c:137-142](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/spi_driver.c#L137-L142)).
  - **Wakeup**: `CS` toggled LOW→1ms→HIGH→1ms twice (`SLAVE_NUM_DEVICES=2`) before almost every command.
  - **Timeout**: `SLAVE_TIMEOUT_MS = 100 ms` for HAL SPI calls and `Poll_()`.
  - **Commands sent by normal loop**:
    - `CMD_WRCFGA` (`0x0001`), `CMD_WRCFGB` (`0x0024`): writes 2 × (6 data bytes + 2 PEC bytes), **device 1 first, then device 0** ([spi_driver.c:312](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/spi_driver.c#L312)). CFGA byte 0 bits `[4:3]` set the 2-bit external temp mux (`0..3`); CFGA bytes `[4..5]` and CFGB byte `[0]` bits `[7:4]` carry DCC balancing bits; CFGB byte `[0]` bit `1` sets scrutineering mode (active-high for `SLAVEBOARD_REV == 1`).
    - `CMD_MUTE` (`0x0028`) / `CMD_UNMUTE` (`0x0029`): 4-byte command only, used if `balancing_active`.
    - `CMD_ADCV` (`0x0360`, `MD=2, DCP=0, CH=0`): starts cell voltage conversion.
    - `CMD_ADAX_ALL` (`0x0560`, `MD=2, CHG=0`): starts GPIO/AUX conversion.
    - `CMD_PLADC` (`0x0714`): sends 4-byte cmd, then reads 1 dummy byte, then loops reading 1 byte until **any non-zero byte** is returned (timeout `100 ms`) ([spi_driver.c:168-203](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/spi_driver.c#L168-L203)). **Fake device must return non-zero (e.g. `0xFF`) during `PLADC` polling.**
    - `CMD_RDCVA..F` (`0x0004, 0x0006, 0x0008, 0x000A, 0x0009, 0x000B`): reads 2 × (6 data bytes + 2 PEC bytes), **device 0 first, then device 1**. Driver checks `CalculatePec15_(rx_8_bytes, 8) == 0` ([spi_driver.c:362](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/spi_driver.c#L362)) — **PEC must be valid!** Mapping: Device 0 holds modules `0..15` (groups A–E: 3 each, group F slot 0 = mod 15); Device 1 holds modules `16..31` (same layout).
    - `CMD_RDAUXA..C` (`0x000C, 0x000E, 0x000D`): same 2 × 8-byte format with valid PEC. Used slots per device (indexed by `mux_state` `0..3`): AUXA slot 2 (GPIO3) → mods `0..3` (dev 1: `16..19`), AUXB slot 0 (GPIO4) → `4..7` (`20..23`), AUXB slot 1 (GPIO5) → `8..11` (`24..27`), AUXC slot 0 (GPIO6) → `12..15` (`28..31`).
- **USART1 (`PB6/PB7`, 115200 8N1, DMA1_Ch4 TX)**: debug logging (`LOG_INFO`/`LOG_ERROR`), TX-only. `UART_Transmit()` busy-waits `while (HAL_UART_GetState(huart) != HAL_UART_STATE_READY)` ([uart_driver.c:16](file:///home/lars/solar/firmware_v4/firmware/components/mst/driver/uart_driver.c#L16)).

### 2.4 CAN
- **Hardware**: `CAN1` remapped to `PB8/PB9`, `AutoRetransmission=ENABLE` ([can.c:49](file:///home/lars/solar/firmware_v4/firmware/components/mst/cube/Core/Src/can.c#L49)), 32-slot TX queue (overflow → `Error_Handler()`).
- **RX**: **None** (no filters configured, RX ISR not enabled in NVIC).
- **TX Messages** ([mst_defs.h:96-105](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/mst_defs.h#L96-L105), [can_messages.c](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/can_messages.c#L9-L254); all **Standard 11-bit**, **little-endian** except `0x204`):

| ID | Period / Trigger | DLC | Payload |
|---|---|---|---|
| `0x200` | 1000 ms (also in `IsoSpiErrorHandler_`) | 8 | `[0..3]` LE `uint32` heartbeat counter; `[4..5]` LE `uint16` status bits: b0=comm_fail, b1=self_test, b2=OV, b3=UV, b4=OT, b5=UT, b6=warn_HV, b7=warn_LV, b8=warn_HT, b9=llim_en, b10=hlim_en, b11=bal_en, b12=bal_act, b13=scrut_en; `[6..7]` LE `uint16` `num_total_comm_fails` (clamped `0xFFFF`) |
| `0x201` | Every mainloop (after 4 init loops) | 6 | `[0..3]` LE `uint32` `total_voltage_mV`; `[4]` `min_voltage_idx+1` (1–32); `[5]` `max_voltage_idx+1` (1–32) |
| `0x202` | Every mainloop (after 4 init loops) | 4 | `[0..1]` `avg_temp_c` (**BUG**: `[1]` is always `0x00`, see Gotchas); `[2]` `min_temp_idx+1`; `[3]` `max_temp_idx+1` |
| `0x203` | Every mainloop (after 4 init loops) | 4 | `[0..3]` LE `uint32` bitmask of `pack_modules[0..31].is_balancing` |
| `0x204` | 1000 ms | 5 | `[0..3]` git SHA (**BE**), `[4]` dirty flag |
| `0x210..0x217` | 1 group/mainloop round-robin (after 4 init loops) | 8 | 4 modules per frame (group `g` = mods `4g..4g+3`), each LE `uint16` voltage in mV |
| `0x220..0x227` | 1 group/mainloop round-robin (after 4 init loops) | 8 | 4 modules per frame, each 2 bytes temp in °C (**BUG**: high byte always `0x00`) |
| `0x230..0x233` | 1 group/mainloop round-robin (after 4 init loops) | 8 | 8 modules per frame (group `g` = mods `8g..8g+7`): `[i] = ((faults.raw & 0x0F) << 4) | (warnings.raw & 0x07)` (faults: b0=OV, b1=UV, b2=OT, b3=UT; warnings: b0=HV, b1=LV, b2=HT) |

### 2.5 Behaviour & Logic
- **Watchdog**: None. (RCC Clock Security System enabled.)
- **Startup (`Initialize()`, [mst_main.c:83-110](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/mst_main.c#L83-L110))**:
  1. Drives `FAULT_OUT=1`, `HLIM_DIS_OUT=1`, `LLIM_DIS_OUT=1`, `CONTACTOR_DIS_OUT=1`.
  2. Initializes UART1, CAN1, SPI2 + ADBMS1818 config (`WriteConfigRegisters`), `SetScrutineeringMode(false)`.
  3. Loops for `INIT_FAULT_HOLD_DURATION_MS` (`2000 ms`), writing config registers every `100 ms`.
  4. Drives `FAULT_OUT=0` (completes HVC's `STATE_MST_HANDSHAKE`).
- **Main loop** (`pack_state.mainloop_count` starts at 1, [mst_main.c:113-251](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/mst_main.c#L113-L251)):
  1. `CollectBoardData()`: polls `BALANCE_EN_IN`, `SCRUTINEERING_EN_IN`.
  2. `CollectModuleData()`: if balancing active, sends `MUTE`; runs `ADCV` + `PLADC` + `RDCVA..F`; if balancing active, sends `UNMUTE`; runs `ADAX_ALL` + `PLADC` + `RDAUXA..C`, then advances temp mux `(mux+1) % 4` (`TEMP_STRATEGY_ALL_AT_ONCE = false`).
  3. `AnalyzeModuleData()`: skipped for first `4` loops (`NUM_INIT_MAINLOOPS`). Checks limits per module ([analysis.c:95-103](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/analysis.c#L95-L103)):
     - **Faults** (latched in `pack_faults`, asserts `FAULT_OUT=1`): `V >= 4200 mV`, `V <= 2750 mV`, `T >= 60 °C`, `T <= 0 °C`.
     - **Warnings** (non-latching): `V >= 4100 mV` (`warn_high_voltage`), `V <= 2850 mV` (`warn_low_voltage`), `T >= 55 °C` (`warn_high_temperature`).
  4. `DriveOutputs()`: `HLIM_DIS_OUT = warn_high_voltage`, `LLIM_DIS_OUT = warn_low_voltage`, `CONTACTOR_DIS_OUT = (pack_faults.raw != 0)`, `LED_OUT = any_disabled`. Runs balancing (`balance_en && 100 <= V - V_min <= 300 && !faults && !warn_LV && !warn_HT`) and writes CFGA/CFGB + scrutineering bit.
  5. `SendCanMessages()`: `0x200` and `0x204` every 1000 ms (even during first 4 loops); summary/module frames only after loop 4.
- **isoSPI Error Handling** ([mst_main.c:42-80](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/mst_main.c#L42-L80)): 3 comm errors (`NUM_CONSECUTIVE_COMM_ERR`) within `2000 ms` → `IsoSpiErrorHandler_()` (sets `FAULT_OUT=1` and all `*_DIS_OUT=1`, loops forever sending `0x200`/`0x204` and toggling `LED_OUT` every 1 s).

### 2.6 Emulation Gotchas
- **isoSPI slave required**: If `SPI2` returns zeros or bad PECs, 3 failures within 2 s permanently trap MST in `IsoSpiErrorHandler_()` (unless `ISOSPI_CONNECTED false`).
- **CAN `AutoRetransmission=ENABLE`**: If no other CAN node ACKs MST's frames, TX mailboxes never empty, the 32-entry queue overflows within ~1 s → `Error_Handler()` (disables IRQs, asserts `FAULT_OUT` and all `*_DIS_OUT`, blinks `LED_OUT` via NOP loop).
- **UART1 DMA busy-wait**: `LOG_INFO` runs every loop (`CURRENT_LOG_LEVEL = LOG_LEVEL_INFO`). `UART_Transmit()` spins forever if `DMA1_Channel4` / `USART1_IRQn` doesn't complete TX and reset `huart1.gState` to `HAL_UART_STATE_READY`.
- **Signed temp CAN packing bug**: [can_messages.c:113,182](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/can_messages.c#L113) writes `(uint8_t)temp >> 8` (always `0`), so `0x202` and `0x220..0x227` high bytes are always `0x00`.
- **Compile-time switches** ([mst_defs.h:14-41,210-217](file:///home/lars/solar/firmware_v4/firmware/components/mst/app/mst_defs.h#L14-L41)): `RUN_MAIN_LOOP` (`true`), `ISOSPI_CONNECTED` (`true`), `CAN_CONNECTED` (`true`), `GENERATE_FAKE_BATTERY_DATA` (`false`), `IGNORE_TEMPEREATURE_VALUES` (`false`), `UNIT_TEST_*` / `INT_TEST_*` (all `SKIP`).

---

## 3. DIST — Power Distribution (`firmware/components/dist`)

### 3.1 GPIO Table
Sources: [main.h](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/Core/Inc/main.h#L60-L99), [gpio.c](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/Core/Src/gpio.c#L54-L97), [adc.c](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/Core/Src/adc.c#L88-L108), [faulting_runtime.c](file:///home/lars/solar/firmware_v4/firmware/components/dist/runtime/faulting_runtime.c#L14-L35), [dist.ioc](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/dist.ioc#L83-L174). All GPIOs use `GPIO_NOPULL`; outputs reset to `GPIO_PIN_RESET` in `MX_GPIO_Init()`.

| Port/Pin | Name | Direction / Mode | Active Level | Pull | Physical Role |
|---|---|---|---|---|---|
| `PA1` | — | Analog (`ADC1_IN1`) | Analog | — | Configured in CubeMX, unused in app |
| `PA4` | `SPARE_CURRNT` | Analog (`ADC1_IN4`) | Analog | — | Spare eFuse IMON current sense |
| `PA5` | `SPARE_MUX_CURRENT` | Analog (`ADC1_IN5`) | Analog | — | Spare-mux eFuse IMON current sense |
| `PA6` | `SPARE_CTRL_CURRENT` | Analog (`ADC1_IN6`) | Analog | — | Spare-ctrl eFuse IMON current sense |
| `PA7` | `MDI_CURRENT` | Analog (`ADC1_IN7`) | Analog | — | MDI eFuse IMON current sense |
| `PA8` | `SPARE_MUX_CTRL` | Output PP | High = eFuse ON | `NOPULL` | Enables Spare-mux TPS259631 eFuse |
| `PA10` | `SPARE_CTRL` | Output PP | High = eFuse ON | `NOPULL` | Enables Spare-ctrl TPS259631 eFuse |
| `PA11` | `MDI_CTRL` | Output PP | High = eFuse ON | `NOPULL` | Enables MDI TPS259631 eFuse |
| `PA12` | `DRD_CTRL` | Output PP | High = eFuse ON | `NOPULL` | Enables DRD TPS259631 eFuse |
| `PA13/14/PB3` | SWD/SWO | Debug | — | — | SWD + SWO |
| `PB1` | `SUPP_ADC` | Analog (`ADC1_IN9`) | Analog | — | Supp voltage ADC (unused in app) |
| `PB2` | `BOOT0` | Input | — | `NOPULL` | Boot strapping pin (unread) |
| `PB5` | `MUX_STATUS` | Input (polled) | — (debug-printed only) | `NOPULL` | Power mux status indicator |
| `PB6` | — | AF_OD (`I2C1_SCL`) | — | — | I2C1 SCL to IS31FL3236A |
| `PB7` | — | AF_OD (`I2C1_SDA`) | — | — | I2C1 SDA to IS31FL3236A |
| `PB8` | — | Input (`CAN_RX`, **remapped `CAN1_2`**) | — | `NOPULL` | CAN1 RX |
| `PB9` | — | AF_PP (`CAN_TX`, **remapped `CAN1_2`**) | — | — | CAN1 TX |
| `PB10` | `LED_TOGGLE` | Output PP | High = chip enabled (SDB) | `NOPULL` | IS31FL3236A hardware enable (`SDB`) |
| `PB12` | `DRD_FUSE` | **Reconfigured EXTI falling** (`EXTI15_10`) | **Low = tripped** (open-drain) | `NOPULL` | DRD TPS259631 FAULT pin |
| `PB13` | `MDI_FUSE` | **Reconfigured EXTI falling** (`EXTI15_10`) | **Low = tripped** (open-drain) | `NOPULL` | MDI TPS259631 FAULT pin |
| `PB14` | `SPARE_CTRL_FUSE` | **Reconfigured EXTI falling** (`EXTI15_10`) | **Low = tripped** (open-drain) | `NOPULL` | Spare-ctrl TPS259631 FAULT pin |
| `PB15` | `SPARE_FUSE` | **Reconfigured EXTI falling** (`EXTI15_10`) | **Low = tripped** (open-drain) | `NOPULL` | Spare TPS259631 FAULT pin |
| `PC0` | `ESTOP_GPIO` | Input (polled) | **Low = ESTOP asserted** | `NOPULL` | Emergency stop sense ([faulting_runtime.c:61](file:///home/lars/solar/firmware_v4/firmware/components/dist/runtime/faulting_runtime.c#L61)) |
| `PC4` | `DRD_CURRENT` | Analog (`ADC1_IN14`) | Analog | — | DRD eFuse IMON current sense |
| `PC5` | *(unconfigured in .ioc)* | Read as `ADC1_IN15` | Analog | — | TEL ACS70331 current sensor ([adc_driver.c:90](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/adc_driver.c#L90)) |
| `PC6` | `SPARE_MUX_FUSE` | Input (unread in app) | Low = tripped | `NOPULL` | Spare-mux eFuse FAULT pin (not monitored) |
| `PC9` | `DEBUG` | Output PP | High = on | `NOPULL` | Status LED (100 ms blink startup, solid normal, 200 ms blink fault) |

### 3.2 ADC
- **Peripheral & Mode**: `ADC1` (12 MHz), single-channel software-triggered polling (`ScanConvMode=DISABLE, ContinuousConvMode=DISABLE`, `SamplingTime=28.5 cycles`, poll timeout `10 ms`, [adc_driver.c:36-52](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/adc_driver.c#L36-L52)). Self-calibrated in `ADC_Driver_Init()`.
- **Formulas** (`V = raw / 4095.0f * 3.3f`, `GIMON = 653e-6f`, [adc_driver.c:3-93](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/adc_driver.c#L3-L93)):

| Channel | Pin | Signal | Formula (Amps) |
|---|---|---|---|
| `ADC_CHANNEL_14` | `PC4` | `drd` | `(V / (653e-6 * 910) + 0.00328378) / 0.961085` |
| `ADC_CHANNEL_7` | `PA7` | `mdi` | `V / (653e-6 * 7500)` |
| `ADC_CHANNEL_4` | `PA4` | `spare` | `(V / (653e-6 * 910) + 0.00328378) / 0.961085` |
| `ADC_CHANNEL_5` | `PA5` | `spare_mux` | `(V / (653e-6 * 910) + 0.00328378) / 0.961085` |
| `ADC_CHANNEL_6` | `PA6` | `spare_ctrl` | `(V / (653e-6 * 910) + 0.00328378) / 0.961085` |
| `ADC_CHANNEL_15` | `PC5` | `tel` | `(V - 0.250) / 0.400` (ACS70331: 250 mV zero, 400 mV/A) |

### 3.3 Buses
- **I2C1 (`PB6/PB7`, 100 kHz, 7-bit) — `IS31FL3236A` 36-Channel LED Driver (optional)**:
  - **Addresses probed** (in order, 3 attempts × 4 addresses, `HAL_I2C_IsDeviceReady` timeout `10 ms` each, [led_runtime.c:11-16,93-118](file:///home/lars/solar/firmware_v4/firmware/components/dist/runtime/led_runtime.c#L11-L16)): 8-bit `0x78` (7-bit `0x3C`, AD=GND), `0x7E` (`0x3F`, AD=VCC), `0x7A` (`0x3D`, AD=SCL), `0x7C` (`0x3E`, AD=SDA).
  - **Graceful degradation**: If no address ACKs, `LED_Driver_Init()` returns `0` and the FSM runs normally without I2C writes.
  - **Init Writes** (blocking `HAL_I2C_Master_Transmit`, timeout `100 ms`, 2 bytes `[reg, val]`, [led_runtime.c:120-132](file:///home/lars/solar/firmware_v4/firmware/components/dist/runtime/led_runtime.c#L120-L132), [is31fl3236_driver.c](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/is31fl3236_driver.c#L3-L55)):
    - `0x4F` (`RESET`): `0x00`
    - `0x00` (`SHUTDOWN`): `0x01` (normal operation)
    - `0x4B` (`PWM_FREQ`): `0x00` (3 kHz)
    - `0x26..0x49` (`LED_CTRL[0..35]`): `0x01` (max current, ON)
    - `0x25` (`UPDATE`): `0x00`
  - **Runtime Writes** (interrupt-driven `HAL_I2C_Master_Transmit_IT` via 16-entry queue): in `FSM_STATE_FAULT`, every 200 ms toggles OUT6 (`DIST_FAULT`) by writing `[0x06, 0xFF/0x00]` then `[0x25, 0x00]`.
- **No SPI or UART** configured.

### 3.4 CAN
- **Hardware**: `CAN1` remapped to `PB8/PB9`, `AutoRetransmission=DISABLE` ([can.c:49](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/Core/Src/can.c#L49)), `HAL_CAN_ErrorCallback` drains errored TX mailboxes ([stm32f1xx_it.c:248-251](file:///home/lars/solar/firmware_v4/firmware/components/dist/cube/Core/Src/stm32f1xx_it.c#L248-L251)), 32-slot TX queue.
- **TX Messages** ([can_driver.h:13-19](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/can_driver.h#L13-L19), [can_driver.c:256-345](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/can_driver.c#L256-L345), [fsm.c:80-93,213-267](file:///home/lars/solar/firmware_v4/firmware/components/dist/app/fsm.c#L80-L93); all **Standard 11-bit**, **big-endian**):

| ID | Period / Trigger | DLC | Payload |
|---|---|---|---|
| `0x3A0` | 500 ms (all states) | 4 | `uint32` heartbeat counter (BE) |
| `0x3A1` | 200 ms in `FSM_STATE_FAULT` | 1 | `[0]=0x01` (DIST fault) |
| `0x3A2` | 500 ms (**all states**, see Gotchas) + once on entering `NORMAL` | 1 | `[0]=0x01` (`LV_POWERUP_RECIEVED_ID`) |
| `0x3A3` | 1000 ms (all states) | 5 | `[0..4]` = `drd, mdi, spare_ctrl, spare_mux, spare` currents, **5 mA/LSB** (`0..255` → `0..1275 mA`) |
| `0x3A4` | 1000 ms (all states) | 1 | `[0]=0x01` (`DIST_BRANCH_ID`) |
| `0x3A5` | 1000 ms (all states) | 5 | `[0..3]` git SHA (BE), `[4]` dirty flag |
| `0x3A6` | 1000 ms (all states) | 2 | `uint16` TEL current in mA (BE, clamped `0..65535`) |

- **RX Filters & Handlers** (bank 0 → FIFO1, 32-bit ID-list, [dist_main.c:23-24](file:///home/lars/solar/firmware_v4/firmware/components/dist/app/dist_main.c#L23-L24), [can_driver.c:199-234](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/can_driver.c#L199-L234)):
  - `0x321` (`HVC_FAULT_ID`): if **any** byte in `data[0..DLC-1]` is non-zero → sets `ext_fault_received = 1`.
  - `0x323` (`LV_POWERUP_ID`): if `data[0] & 0x01` → sets `startup_received = 1`.

### 3.5 Behaviour & State Machine
- **Watchdog**: None.
- **FSM States** ([fsm.c:104-208](file:///home/lars/solar/firmware_v4/firmware/components/dist/app/fsm.c#L104-L208)):
  0. `FSM_STATE_STARTUP`: blinks `DEBUG` every `100 ms`. Exits: `ext_fault_received` → `FAULT`; `ESTOP == LOW` (disabled when `BENCHTOP_TESTING` defined!) → `FAULT`; `startup_received` (`0x323` bit 0) → `ACTIVATE_CTRL`.
  1. `FSM_STATE_ACTIVATE_CTRL`: drives `SPARE_CTRL`, `MDI_CTRL`, `DRD_CTRL`, `SPARE_MUX_CTRL` HIGH (`CTRL_Enable_All()`), calls `Fault_Clear()`, sets `DEBUG=1`, immediately → `NORMAL`.
  2. `FSM_STATE_NORMAL`: checks critical faults (`ESTOP` if not `BENCHTOP_TESTING`, `ext_fault_received`) every pass → `FAULT`. After a `200 ms` stabilisation window, checks `FAULT_DRD_FUSE | FAULT_MDI_FUSE | FAULT_SPARE_FUSE | FAULT_SPARE_CTRL_FUSE` (latched by falling-edge EXTI) → `FAULT`.
  3. `FSM_STATE_FAULT` (latching): calls `CTRL_Disable_All()` every pass (all 4 `*_CTRL` LOW); every `200 ms` toggles `DEBUG`, sends `0x3A1`, and toggles IS31FL3236A OUT6 if `led_driver_ready`.

### 3.6 Emulation Gotchas
- **`BENCHTOP_TESTING` is currently DEFINED** in [dist_main.h:3](file:///home/lars/solar/firmware_v4/firmware/components/dist/app/dist_main.h#L3) — the built ELF **ignores `ESTOP_GPIO` (`PC0`)** unless that macro is commented out!
- **Unconditional `0x3A2` (`LV_POWERUP_RECIEVED_ID`)**: `send_lv_on_if_due()` runs every 500 ms in **all states** ([fsm.c:90,213-220](file:///home/lars/solar/firmware_v4/firmware/components/dist/app/fsm.c#L90)), so DIST transmits `0x3A2` even while still in `STARTUP` or `FAULT` (which can prematurely satisfy HVC's `STATE_LV_POWERUP` if HVC enters it while DIST is in `STARTUP`).
- **`PC5` (`ADC_CHANNEL_15`) unconfigured in CubeMX**: `ADC_Read_Currents()` reads `ADC_CHANNEL_15` ([adc_driver.c:90](file:///home/lars/solar/firmware_v4/firmware/components/dist/driver/adc_driver.c#L90)) even though `PC5` is never set to `GPIO_MODE_ANALOG` in `adc.c` or `dist.ioc`.
- **eFuse fault pins must idle HIGH**: `PB12..PB15` use falling-edge EXTI with `GPIO_NOPULL`. Hold them HIGH in Renode; a HIGH→LOW transition after `ACTIVATE_CTRL` latches a fault (checked 200 ms after entering `NORMAL`).
- **IS31FL3236A probe delay**: If no I2C1 device ACKs during `LED_Driver_Init()`, startup takes up to `10 ms + 3 × 4 × 10 ms ≈ 130 ms` before CAN starts (normal, non-fatal).
