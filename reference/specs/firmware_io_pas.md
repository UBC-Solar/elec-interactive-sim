# RESULT — Emulator-Oriented I/O & Behaviour Spec (`drd`, `str`, `tel`, `mdi`)

All four boards run **STM32F103RCT6** (72 MHz SYSCLK from 8 MHz HSE × 9 PLL, APB1 = 36 MHz, APB2 = 72 MHz, CAN1 at 500 kbps: Prescaler = 8, BS1 = 4 TQ, BS2 = 4 TQ).
Shared compile-time config (`firmware/common/car_configs/car_configs.h`): `CAR_CONFIG_CAN_MSG_ALL = 1` (L30), `CAR_CONFIG_SPEED_KPH = 1` (L37).
Shared IWDG (`firmware/common/iwdg/iwdg_common.c`): `IwdgRefresh()` is compiled out when `DEBUG` is defined (L20-L22); all 4 boards configure `IWDG_PRESCALER_4`, `Reload = 4095` (~409.6 ms at 40 kHz LSI) and skip `MX_IWDG_Init()` under `#ifndef DEBUG`.
Shared commit hash CAN payload (`firmware/common/git_version/git_version.h:31-38`, DLC 5): `data[0..3]` = big-endian 32-bit git SHA, `data[4]` = dirty flag (`0`/`1`).

---

## 1. `drd` — Driver Display (FreeRTOS, CMSIS_V2)

### 1.1 GPIO Table (`drd/cube/Core/Inc/main.h:60-101`, `drd/cube/Core/Src/gpio.c:54-109`, `drd/cube/drd.ioc:107-212`)

| Pin | Name | Mode / Dir | Pull | Init | Active Level | Physical Function & Code Usage |
|---|---|---|---|---|---|---|
| PA0 | `DEBUG_LED` | Output PP | NOPULL | LOW | Toggle | Toggled on every EXTI interrupt (`drive_state.c:221`) |
| PA1 | `DEBUG_LEDA1` | Output PP | NOPULL | LOW | Toggle | Heartbeat LED toggled every 1000 ms in `DiagnosticTimeSinceBootup()` (`diagnostic.c:114`) |
| PA4 | `DISPLAY_/CS` | AF PP (`SPI1_NSS`, hard output) | — | — | Active-LOW | ST7565 LCD chip select (`spi.c:46,80`) |
| PA5 | `DISPLAY_SCL` | AF PP (`SPI1_SCK`) | — | — | — | ST7565 SPI clock (`spi.c:80`) |
| PA6 | `DISPLAY_A0` | Output PP | NOPULL | LOW | LOW=cmd, HIGH=data | ST7565 command/data select (`lcd_driver.c:242,251`) |
| PA7 | (unlabeled) | AF PP (`SPI1_MOSI`) | — | — | — | ST7565 SPI MOSI (`spi.c:80`) |
| PA10 | `DRIVE_STATE_NEXT` | EXTI Falling (`EXTI15_10`) | PULLUP | — | Active-LOW (falling edge) | Sets `next_state_request = true` (`drive_state.c:229-231`) |
| PA11 | `DRIVE_STATE_PREV` | EXTI Falling (`EXTI15_10`) | PULLUP | — | Active-LOW (falling edge) | Sets `prev_state_request = true` (`drive_state.c:233-235`) |
| PB0 | (unlabeled) | Analog (`ADC1_IN8`) | — | — | — | Accelerator pedal sensor 1 (`adc.c:60,131`) |
| PB1 | (unlabeled) | Analog (`ADC2_IN9`) | — | — | — | Accelerator pedal sensor 2 — **disabled in code** (`ADC_2_ACTIVE 0`, `accel_driver.c:16`) |
| PB5 | `PTT_EN` | Output PP | NOPULL | LOW | Active-HIGH | Push-to-talk enable, mirrors STR CAN `0x580` `data[0]` bit 6 (`drive_state.c:291-293`, `gpio_driver.c:29-35`) |
| PB6 | `HAZARD` | Input | NOPULL | — | Active-HIGH (`ReadHazardPin` truthy) | Hazard lights switch (`external_lights.c:34,44`) |
| PB7 | `ECO_POWER` | EXTI Falling (`EXTI9_5`) | PULLUP | — | HIGH = Eco, LOW = Power | Polled every 25 ms (`drive_state.c:247-257`); EXTI fires `ToggleLedPin(DEBUG_LED)` only (no switch case) |
| PB8 / PB9 | CAN_RX / CAN_TX | AF (`CAN1`) | — | — | — | 500 kbps CAN bus |
| PB10 | `DISPLAY_RESET` | Output PP | NOPULL | LOW | Active-LOW | Pulsed LOW 30 ms then HIGH 30 ms on LCD init (`lcd_driver.c:259-262`) |
| PB12 | `RTS_OUT` | Output PP | NOPULL | LOW | Active-HIGH | Front-right turn signal lamp (`external_lights_driver.c:30`) |
| PB13 | `BRK_OUT` | Output PP | NOPULL | LOW | Active-HIGH | Brake light output; driven by both `drive_state.c:192,244` and `external_lights.c:133` |
| PB14 | `ESTOP` | Output PP | NOPULL | LOW | Active-HIGH | E-stop indicator/output, mirrors HVC CAN `0x321` `data[0]` bit 7 (`fault_handler.c:62-64`, `fault_handler_driver.c:22-24`) |
| PB15 | `BL_LIGHTS` | Output PP | NOPULL | LOW | Active-HIGH | Rear-left turn/brake light (`external_lights_driver.c:31`) |
| PC6 | `BR_LIGHTS` | Output PP | NOPULL | LOW | Active-HIGH | Rear-right turn/brake light (`external_lights_driver.c:32`) |
| PC7 | `FLT_MCU` | Output PP | NOPULL | LOW | Active-HIGH | Flashes 200 ms ON / 200 ms OFF while `g_motor_fault` is true (`fault_handler.c:30-34`, `fault_handler_driver.c:15-20`) |
| PC8 | `LTS_OUT` | Output PP | NOPULL | LOW | Active-HIGH | Front-left turn signal lamp (`external_lights_driver.c:29`) |
| PC9 | `BRK_IN` | EXTI Falling (`EXTI9_5`) | NOPULL | — | **Mixed!** EXTI on falling edge (`gpio.c:88`), polled Active-HIGH (`drive_state.c:191`, `external_lights.c:31`) | Mechanical brake switch. Falling edge triggers ISR `BreakOnHandler()` (immediate zero-torque CAN TX + `BRK_OUT` HIGH); 25 ms/50 ms poll reads `HAL_GPIO_ReadPin()==1` as braking! |
| PC10 / PC11 | UART4_TX / RX | AF (`UART4`) | — | — | — | Configured in CubeMX (`main.c:100`), unused in app |

### 1.2 ADC (`drd/cube/Core/Src/adc.c`, `drd/driver/accel_driver.c`, `drd/driver/accel_driver.h`)
- **Mode**: Single conversion, software-triggered, polled (`HAL_ADC_PollForConversion` timeout = `10 ms`, `accel_driver.c:17,45-55`). ADCCLK = 12 MHz (`PCLK2/6`), 1.5-cycle sample time (`adc.c:62`).
- **Channels**:
  - `ADC1_IN8` (PB0): Accelerator pedal 1. Read every 25 ms in `TasksDriveState`.
  - `ADC2_IN9` (PB1): Accelerator pedal 2 — **bypassed** because `#define ADC_2_ACTIVE 0` (`accel_driver.c:16`).
  - `ADC1_VREFINT` / `ADC1_TEMPSENSOR`: Implemented in `mcu_health_driver.c:37-55` (`Vdd = 1200 * 4095 / raw`, `Temp = (1430 - sense_mv) * 1000 / 4300 + 25`), **but commented out** in `tasks.c:111,117`.
- **Validation & Conversion** (`accel_driver.h:20-30`, `accel_driver.c:82-158`):
  - Out-of-range fault if `adc1 < 10` (`ADC_LOWER_DEADZONE`) or `adc1 > 4000` (`ADC_UPPER_DEADZONE`) → returns `0`, sets `throttle_ADC_out_of_range`.
  - Valid mapping (`NormalizeToDac`, L128-L158):
    - `adc1 <= 520` (`ADC_LOWEST_VALID`) → `0`
    - `adc1 >= 4095` (`ADC_HIGHEST_VALID`) → `1023` (unreachable because `> 4000` faults)
    - Otherwise: `dac = ((uint32_t)(adc1 - 520) * 1023) / (4095 - 520)` (max valid output at `adc1=4000` is `995`).

### 1.3 Buses
- **SPI1 → ST7565 128×64 monochrome LCD** (`spi.c:40-52`, `lcd_driver.c:239-279`):
  - Mode 0 (`CPOL=0, CPHA=1EDGE`), 8-bit MSB-first, 18 MHz (`PCLK2/4`), `SPI_NSS_HARD_OUTPUT` (PA4), TX-only (`HAL_SPI_Transmit`, timeout `10 ms`, never reads MISO).
  - Init sequence (`lcd_driver.c:259-278`): `DISPLAY_RESET` LOW 30 ms → HIGH 30 ms; commands (`A0=0`): `0xA0`, `0xAE`, `0xC8`, `0xA2`, `0x2F`, `0x26`, `0x81`, `0x0C`, `0x40`, `0xAF`, `0xA4`.
  - Refresh (every 200 ms on dirty pages): for each dirty page `y` (0..7), sends commands `0xB0|y`, `0x00`, `0x10`, then 128 data bytes (`A0=1`). Any SPI sink that ignores MOSI satisfies it; no response expected.
- **UART4**: Initialized, unused.

### 1.4 CAN (`drd/driver/can_driver.c`, `drd/driver/can_driver.h`, `drd/app/can_app.c`)
- **Hardware Filters** (`can_driver.c:54-148`, all FIFO0, IDLIST mode):
  - Bank 0 (16-bit Std): `0x622`, `0x623`, `0x624`
  - Bank 1 (16-bit Std): `0x6A5`, `0x6B5`, `0x6C5`, `0x6D5`
  - Bank 2 (16-bit Std): `0x200`, `0x592`, `0x751`
  - Bank 3 (16-bit Std): `0x6A2`, `0x6B2`, `0x6C2`
  - Bank 4 (16-bit Std): `0x580`, `0x625`, `0x321`, `0x501`
  - Bank 5 (32-bit Ext): `0x08A50225`, `0x08850225`
  - Bank 6 (32-bit Ext): `0x18FF50E5`
  - *(Note: `0x500` DEBUG state-request ID is handled in `can_app.c:129` but NOT in any filter bank!)*
- **Transmitted Frames**:
  - **`0x401` (Std, DLC 5, every 25 ms + immediately in `BRK_IN` ISR)** — Motor Command (`can_app.c:61-89`, `drive_state.c:206-214`):
    - `[0..1]` `uint16 LE` `accel_DAC_value` (0..1023; 0 in PARK or braking)
    - `[2..3]` `uint16 LE` `regen_DAC_value` (0 or 1023; 1023 only in FORWARD when not braking and `regen_on`)
    - `[4]` flags: bit 0 = direction (`1`=FORWARD/PARK, `0`=REVERSE), bit 1 = `eco_mode_on`, bit 2 = speed units (`1`=KPH, `0`=MPH)
  - **`0x08F89540` (Ext, DLC 1, every 100 ms = every 4th 25 ms tick)** — MDU data request (`tasks.c:34-36`, `can_app.c:52-59`): `[0] = 0x07` (`0b111`).
  - **`0x403` (Std, DLC 8, every 100 ms)** — DRD Diagnostics (`diagnostic.c:127-149`, `diagnostic.h:20-52`):
    - `[0..1]` `uint16 LE` `raw_adc1`, `[2..3]` `uint16 LE` `raw_adc2` (0)
    - `[4]` flags: b0=`mech_brake_pressed`, b1=`regen_enabled`, b2=`throttle_ADC_out_of_range`, b3=`throttle_ADC_mismatch`, b4=`watchdog_reset`, b5=`motor_comm_fault` (never set), b6=`mcu_overtemp_fault`, b7=`mcu_undervolt_fault`
    - `[5]` `DriveStateStates` (`1`=FWD, `2`=CRUISE, `3`=PARK, `4`=REV)
    - `[6]` cyclic timeout flags (1000 ms stale): b0=`speed`, b1=`drive_state`, b2=`soc`, b3=`voltage`, b4=`current`, b5=`accel`
    - `[7]` `uint8` SoC % (`SocGetSoc() * 100`)
  - **`0x404` (Std, DLC 4, every 1000 ms)** — Heartbeat/uptime (`diagnostic.c:104-116`): `[0..3]` `uint32 LE` seconds since boot.
  - **`0x405` (Std, DLC 5, every 1000 ms)** — Git commit hash (`diagnostic.c:118-125`).
- **Received Frames**:
  - `0x08850225` (Ext, `FRAME0`): Motor RPM = `(data[4] >> 3) | ((data[5] & 0x7F) << 5)`; `v_ms = (0.283 * 2 * pi * rpm) / 60`; sets `velocity_under_threshold = (v_ms < 0.5)` (`drive_state.c:260-284`). Also motor controller temp = `((data[3] >> 6) | ((data[4] & 0x7) << 2)) * 5` °C (`fault_handler.c:164-169`).
  - `0x580` (Std, STR): `data[0]` b0=`regen_on`, b1=`cruise_on`, b2=`next_page` (falling edge advances LCD page 1→5→1, `lcd_handler.c:137-144`), b3=`LTS`, b4=`RTS`, b6=`ptt_on` → drives `PTT_EN` (`drive_state.c:286-295`, `external_lights.c:145-171`, `can_app.c:148-152`).
  - `0x623` (Std): Pack voltage = `((data[1]<<8)|data[0]) / 468`, triggers `calculate_soc_flagHandle` (`can_app.c:139-147`).
  - `0x321` (Std, HVC faults): `data[0]` b7 drives `ESTOP` (PB14) and LCD fault (`fault_handler.c:61-86`).
  - `0x08A50225` (Ext, Motor faults): parses 19 fault bits; `g_motor_fault = d[0].b3 || d[2].b1 || d[2].b3 || d[3].b0` → flashes `FLT_MCU` (`fault_handler.c:36-59`).
  - `0x622` (Batt warnings), `0x6A5/6B5/6C5/6D5` (MPPT faults), `0x501` (MDI faults), `0x200` (MST faults), `0x592` (STR faults), `0x751` (TEL faults), `0x18FF50E5` (Ext, OBC faults), `0x625` (BMS min/max temp `[1],[3]`), `0x6A2/6B2/6C2` (MPPT float temp at `[4..7]`): all update LCD fault/warning/temp displays (`fault_handler.c:88-191`).

### 1.5 Behaviour & Startup
- **Startup** (`main.c:95-116`): `MX_*_Init()` → `CanTasksInit()` (creates CAN queues/task) → `osKernelInitialize()` → `MX_FREERTOS_Init()` (8 static tasks + `defaultTask`) → `osKernelStart()`.
- **Drive FSM** (`drive_state.c:29-161`, 25 ms period): Initial state = `PARK`, `velocity_under_threshold = true`, `regen_on = true`. Transitions require `brake_on && velocity_under_threshold && !(next && prev)`:
  - `PARK` + `next` → `FORWARD`; `PARK` + `prev` → `REVERSE`
  - `FORWARD` + `prev` → `PARK`; `REVERSE` + `next` → `PARK`
  - `CRUISE` enum exists (`0x02`) but has no transitions.
- **External Lights FSM** (`external_lights.c:28-134`, 50 ms period, toggle every 13 ticks = 650 ms half-period): Priority `HAZARD` > `LTS` > `RTS` > `BRAKE` (rear `BL_LIGHTS`/`BR_LIGHTS` solid ON) > `IDLE`. `BRK_OUT` always follows `BRK_IN`.
- **Watchdog**: `TasksIWDG` refreshes every 100 ms (`tasks.c:150-160`).

### 1.6 Emulation Gotchas
- **`calculate_soc_flagHandle` is never created!** `drd/cube/Core/Src/freertos.c:109-115` defines attributes, but `osEventFlagsNew()` is never called in `MX_FREERTOS_Init()` (L242-245). `TasksCalculateSoc` calls `osEventFlagsWait(NULL, ...)` and `LcdAppCanRxHandler` calls `osEventFlagsSet(NULL, ...)`.
- **`CanTasksInit()` called before `osKernelInitialize()`** (`main.c:107-112`) — works with FreeRTOS heap_4 but note ordering.
- **`BRK_IN` polarity mismatch**: EXTI triggers on falling edge (`gpio.c:88`), but polling treats HIGH as pressed (`drive_state.c:191`).
- **`LcdDriverInit()` uses `HAL_Delay(30)`** inside RTOS task `TasksLcdUpdate` (`lcd_driver.c:260,262`) — relies on SysTick ticking.

---

## 2. `str` — Steering Wheel (FreeRTOS, CMSIS_V2)

### 2.1 GPIO Table (`str/cube/Core/Inc/main.h:60-95`, `str/cube/Core/Src/gpio.c:54-98`, `str/cube/str.ioc:96-178`)

| Pin | Name | Mode / Dir | Pull | Init | Active Level | Physical Function & Code Usage |
|---|---|---|---|---|---|---|
| PA0 | `RTS_IN` | EXTI Both (`EXTI0`) | NOPULL | — | Active-LOW at init; toggle on edge | **Swapped in HW**: `GPIOInitState` reads `RTS_IN`→`rts_en` (L30), but EXTI toggles **`lts_en`** (`gpio_driver.c:42-44`) |
| PA1 | `LTS_IN` | EXTI Both (`EXTI1`) | NOPULL | — | Active-LOW at init; toggle on edge | **Swapped in HW**: `GPIOInitState` reads `LTS_IN`→`lts_en` (L31), but EXTI toggles **`rts_en`** (`gpio_driver.c:46-48`) |
| PA2 | `NEXT_PAGE` | EXTI Both (`EXTI2`) | NOPULL | — | Toggle on edge | Toggles `next_page` bit (`gpio_driver.c:63-65`) |
| PA3 | `HEARTBEAT` | Output PP | NOPULL | LOW | — | Configured in CubeMX, unused in code |
| PA4 | `ADC_TP1` | Analog (`ADC1_IN4`) | — | — | — | Test point, unused in code |
| PA5 | `ADC_TP2` | Analog (`ADC1_IN5`) | — | — | — | Test point, unused in code |
| PA7 | `HORN_MCU` | EXTI Both (`EXTI9_5`) | NOPULL | — | Toggle on edge | Toggles `horn_en` bit (`gpio_driver.c:59-61`) |
| PA8 | `CRUISE_DEC` | EXTI Falling (`EXTI9_5`) | NOPULL | — | Active-LOW (falling edge) | **Swapped in HW**: sets `cruise_inc = true`, increments `cruise_velocity_kmh` if `cruise_en && v > 0` (`gpio_driver.c:86-100`) |
| PA9 | `CRUISE_INC` | EXTI Falling (`EXTI9_5`) | NOPULL | — | Active-LOW (falling edge) | **Swapped in HW**: sets `cruise_dec = true`, decrements `cruise_velocity_kmh` (>0) if `cruise_en && v > 0` (`gpio_driver.c:102-120`) |
| PA12 | `REGEN` | EXTI Both (`EXTI15_10`) | NOPULL | — | Active-LOW (`GPIO_PIN_RESET`) | Level-read on init and every edge (`gpio_driver.c:28,76-79`) |
| PB6 / PB7 | I2C1_SCL / SDA | AF OD (`I2C1`) | — | — | — | 100 kHz I2C to AS1115 display (`i2c.c:40-48,74-77`) |
| PB8 / PB9 | CAN_RX / CAN_TX | AF (`CAN1`) | — | — | — | 500 kbps CAN bus |
| PB10 | `PTT_MCU` | EXTI Both (`EXTI15_10`) | NOPULL | — | Active-LOW (`GPIO_PIN_RESET`) | Level-read on init and every edge (`gpio_driver.c:33,67-69`) |
| PB13 | `CRUISE_CONTROL` | EXTI Falling (`EXTI15_10`) | NOPULL | — | Active-LOW (falling edge) | Toggles `cruise_en`; on enable latches current vehicle speed (`gpio_driver.c:122-130`) |
| PC3 | `DEBUG_LED` | Output PP | NOPULL | LOW | Toggle | Heartbeat LED toggled every 1000 ms (`diagnostic_app.c:30`) |
| PC10 / PC11 | UART4_TX / RX | AF (`UART4`) | — | — | — | Configured in CubeMX (`main.c:104`), unused |

### 2.2 ADC (`str/driver/mcu_health_driver.c:5-50`, `str/cube/str.ioc:228`)
- **Mode**: Single software-triggered poll (`TIMEOUT_MS = 10 ms`, `ADC_SAMPLETIME_239CYCLES_5`), calibrated once in `McuHealthDriverInit()` (`HAL_ADCEx_Calibration_Start(&hadc1)`). Note: CubeMX sets `ADCPCLK2_DIV2` = **36 MHz** (`main.c:169`), above 14 MHz datasheet spec (fine in Renode).
- **Channels** (polled every 100 ms in `TasksDiagnostic`):
  - `ADC_CHANNEL_VREFINT`: `vdd_mv = 4095.0f * 1200.0f / vrefint_raw` (`mcu_health_driver.c:27-33`). **Div-by-zero if `vrefint_raw == 0`!**
  - `ADC_CHANNEL_TEMPSENSOR`: `temp_mv = temp_raw * vdd_mv / 4095.0f`; `temp_c = (1430.0f - temp_mv) / 4.3f + 25` (`mcu_health_driver.c:35-44`).
- Thresholds (`diagnostic_app.c:8-9,64-65`): `mcu_under_voltage = (vdd_mv < 2400)`, `mcu_over_temp = (temp_c > 105)`.

### 2.3 Buses
- **I2C1 → AS1115 7-segment display driver** (`hex_driver.c:12-70`, `hex_driver.h:18-19`):
  - **7-bit address `0x00`** (`AS1115_ADDR_HAL = 0x00`), 100 kHz, write-only 2-byte `{reg, data}` via `HAL_I2C_Master_Transmit(..., HAL_MAX_DELAY)`.
  - Init sequence (`hex_driver.c:25-62`): `{0x0F, 0x00}` (test off) → `{0x09, 0x03}` (decode digits 0–1) → `{0x0B, 0x01}` (scan 2 digits) → `{0x0A, 0x08}` (intensity) → `{0x0C, 0x01}` (normal op) → `{0x01, 0x0A}` & `{0x02, 0x0A}` (display `--`).
  - Periodic update (every 100 ms, `hex_app.c:40-80`): writes `{0x01, tens}`, `{0x02, ones}` (clamped 0..99, or `0x0A`/`0x0A` when speed stale >1000 ms).
  - Fake device requirement: must ACK 7-bit address `0x00` (otherwise `HAL_MAX_DELAY` may hang if bus errors aren't returned as NACK, or init aborts).

### 2.4 CAN (`str/driver/can_driver.c`, `str/driver/can_driver.h`, `str/app/can_app.c`)
- **Hardware Filter** (`can_driver.c:51-62`): Bank 0, 32-bit IDMASK, ID=0, Mask=0 → **accepts all CAN IDs** into FIFO0.
- **Transmitted Frames**:
  - **`0x580` (Std, DLC 8, every 100 ms)** — Steering Control State (`can_app.c:118-158`):
    - `[0]`: b0=`regen_en`, b1=`cruise_en`, b2=`next_page`, b3=`lts_en`, b4=`rts_en`, b5=`horn_en`, b6=`ptt_en`
    - `[1..2]` `uint16 LE` `cruise_set_velocity_kmh` (0 if `!cruise_en`)
    - `[3]`: b0=`cruise_inc` (one-shot, cleared on TX), b1=`cruise_dec` (one-shot, cleared on TX)
    - `[4..7]`: `0x00`
  - **`0x581` (Std, DLC 4, every 1000 ms)** — Time since bootup (`diagnostic_app.c:18-32`): `[0..3]` `uint32 LE` seconds.
  - **`0x583` (Std, DLC 5, every 1000 ms)** — Git commit hash (`diagnostic_app.c:34-41`).
  - **`0x591` (Std, DLC 6, every 100 ms)** — MCU Health (`diagnostic_app.c:58-78`): `[0..1]` `uint16 LE` `vdd_mv`, `[2..3]` `int16 LE` `temp_c`, `[4]` TEC, `[5]` REC.
  - **`0x592` (Std, DLC 1, every 100 ms + 3 ms delay)** — STR Fault Flags (`diagnostic_app.c:47-56`): `[0]` b0=`mcu_under_voltage`, b1=`mcu_over_temp`.
- **Received Frames** (`can_app.c:72-115`):
  - `0x08850225` (Ext, `FRAME0`): `rpm = (data[4]>>3) | ((data[5]&0x7F)<<5)`, `v_kmh = (uint32_t)((0.283 * 2 * pi * rpm / 60) * 3.6)`. Updates cyclic speed (1000 ms timeout) and cruise base velocity.
  - `0x401` (Std, DRD motor command): `s_speed_units = (data[4] >> 2) & 1` (`1`=KPH, `0`=MPH; MPH multiplies displayed km/h by `0.621371`).

### 2.5 Behaviour & Startup
- **Startup** (`main.c:97-114`): `MX_*_Init()` → `CanAppInit()` → `osKernelInitialize()` → `MX_FREERTOS_Init()` (5 static tasks + `defaultTask`) → `osKernelStart()`.
- **Tasks** (`tasks.c:27-82`): `StartSteeringOutputsTask` (100 ms), `StartHexDisplayTask` (100 ms), `TasksDiagnostic` (100 ms), `TasksIWDG` (100 ms; note `IwdgResetHandle()` is commented out at L63), `TimeSinceBootUp` (1000 ms).

### 2.6 Emulation Gotchas
- **`HAL_MAX_DELAY` on I2C1 address `0x00`** (`hex_driver.c:69`): Renode I2C controller must have a slave at `0x00` or return NACK promptly; `0x00` is also I2C general-call address.
- **`McuHealthReadVddMv()` divides by `vrefint_raw` with no zero check** (`mcu_health_driver.c:30`): emulator ADC1 `VREFINT` channel must return non-zero (e.g., ~1490 for 3.3 V) to avoid float inf/UB!
- **`RTS_IN`/`LTS_IN` and `CRUISE_INC`/`CRUISE_DEC` HW swap** (`gpio_driver.c:30-48,86-120`): also note `RTS_IN`/`LTS_IN`/`HORN_MCU`/`NEXT_PAGE` use `RISING_FALLING` EXTI and **toggle** booleans instead of reading pin level (so a press+release toggles twice, leaving state unchanged unless initialized properly).

---

## 3. `tel` — Telemetry (FreeRTOS, CMSIS_V2)

### 3.1 GPIO Table (`tel/cube/Core/Inc/main.h:60-95`, `tel/cube/Core/Src/gpio.c:54-119`, `tel/cube/tel.ioc:161-310`)

| Pin | Name | Mode / Dir | Pull | Init | Active Level | Physical Function & Code Usage |
|---|---|---|---|---|---|---|
| PA0,PA1,PA4,PA5,PC0–PC5 | (unlabeled) | Analog (`ADC1/2`) | — | — | — | Configured as analog inputs in `.ioc`, unused in code |
| PA2 / PA3 | USART2_TX / RX | AF PP / Input | NOPULL | — | — | Cellular module UART (230400 8N1, DMA1 Ch7 TX, `usart.c:91-117,223`) |
| PA6 | `G_SAFEBOOT` | Output PP | PULLUP | HIGH | Active-LOW | u-blox GPS safeboot pin (kept HIGH, never driven in code) |
| PA7 | `MCU_WHEEL_TICK` | Input | NOPULL | — | — | Wheel tick input (unused in code) |
| PA8 | `R_RTS` | Output PP | NOPULL | LOW | — | Radio RTS (kept LOW, unused in code) |
| PA9 | `R_RESET` | Output OD | PULLUP | LOW | Active-LOW reset | Driven HIGH on every radio TX (`telemetry_driver.c:25`) |
| PA10 | `R_RSSI` | Input | NOPULL | — | — | Radio RSSI (unused in code) |
| PA11 / PA12 | CAN_RX / CAN_TX | AF (`CAN1`) | — | — | — | 500 kbps CAN bus (note: PA11/PA12, unlike PB8/PB9 on drd/str/mdi!) |
| PB0 | `G__RESET` | Input | NOPULL | — | — | GPS reset sense (unused in code) |
| PB1 | `G_DIRECTION` | Input | NOPULL | — | — | GPS direction (unused in code) |
| PB6 / PB7 | I2C1_SCL / SDA | AF OD (`I2C1`) | — | — | — | 160 kHz I2C to BNO086 IMU (`i2c.c:41-42`) |
| PB9 | `R_ASSOCIATE_LED` | Input | NOPULL | — | — | Radio associate LED sense (unused in code) |
| PB10 / PB11 | I2C2_SCL / SDA | AF OD (`I2C2`) | — | — | — | 400 kHz I2C to u-blox GPS (`i2c.c:70-71`) |
| PB12 | `G_WAKE_ON_MOTION` | Input | NOPULL | — | — | GPS WoM (unused) |
| PB13 | `G_FIX_LED` | Input | NOPULL | — | — | GPS fix LED sense (unused) |
| PB14 | `DEBUG_LED_1` | Output PP | NOPULL | LOW | Toggle | Heartbeat LED toggled every 1000 ms (`diagnostics.c:43`, `gpio_driver.c:16`) |
| PB15 | `HEARTBEAT` | Output PP | NOPULL | LOW | — | Unused in code |
| PC6 | `RADIO_CEL_STATE` | Input | NOPULL | — | HIGH=Cellular (`USART2`), LOW=Radio (`UART4`) | Sampled **once at boot** in `TelemetryDriverInit()` (`telemetry_driver.c:16-19`) |
| PC7 | `I_NRST` | Output PP | NOPULL | LOW | Active-LOW reset | Pulsed LOW 10 ms then HIGH in `ImuDriverInit()` (`imu_driver.c:62-64`) |
| PC8 | `I_INTN` | Input | NOPULL | — | Active-LOW (`GPIO_PIN_RESET`) | BNO086 data-ready interrupt pin, polled in `ImuDriverDataReady()` (`imu_driver.c:53-56`) |
| PC9 | `R_CTS` | Input | NOPULL | — | — | Radio CTS (unused) |
| PC10 / PC11 | `R_UART_TX` / `R_UART_RX` | AF PP / Input (`UART4`) | PC11 PULLDOWN | — | — | Radio module UART (230400 8N1, DMA2 Ch5 TX, `usart.c:44-52,148`) |
| PC12 / PD2 | UART5_TX / RX | AF (`UART5`) | NOPULL | — | — | 115200 8N1, unused |

### 3.2 ADC (`tel/driver/mcu_health_driver.c:6-49`, `tel/driver/mcu_health_driver.h:7-8`)
- **Mode**: Single software-triggered poll on `ADC1` (`TIMEOUT_MS = 10 ms`, `ADC_SAMPLETIME_239CYCLES_5`, ADCCLK = 12 MHz). Polled every 100 ms in `TasksDiagnostics`.
- **Formulas**:
  - `vdd_mv = (int16_t)(1200 * 4095 / raw_vrefint)` (L39; **div-by-zero if `raw == 0`**).
  - `sensor_mv = raw_temp * vdd_mv / 4095`; `temp_c = (int16_t)((sensor_mv - 1430) / -4.3 + 25)` (L46-L47).
- **Thresholds**: `mcu_overtemp = (temp_c > 125)`, `mcu_undervoltage = (vdd_mv < 2000)` (`diagnostics.c:79-80`).

### 3.3 Buses
1. **I2C1 → BNO086 IMU** (`imu_app.h:15-32`, `imu_driver.c:21-262`):
   - **7-bit address `0x4B`** (`IMU_ADDRESS = 0x4B << 1`), 160 kHz, `HAL_MAX_DELAY` on all TX/RX!
   - **Boot protocol** (`ImuDriverInit`, up to 5 attempts × 200 ms wait + 100 ms delay): pulls `I_NRST` (PC7) LOW 10 ms → HIGH, then polls `I_INTN` (PC8) == LOW. On LOW, reads 4-byte SHTP header (`len = ((h[1]<<8)|h[0]) & 0x7FFF`), then re-reads full `len` bytes. Waits for `ch == 2` (`SHTP_CHANNEL_CONTROL`), `payload[0] == 0xF1`, `(payload[2] & 0x7F) == 0x04` (init complete).
   - **Enable commands** (21-byte SHTP writes on ch 2): `[0..1]=21, [2]=2, [3]=seq++, [4]=0xFD` (Set Feature), `[5]=report_id` (`0x04`=accel, `0x02`=gyro, `0x03`=mag), `[9..12]=10000` µs LE, rest `0`.
   - **Polling** (every 100 ms): if `I_INTN == LOW`, reads 4-byte header then `len` bytes. Expects `ch == 3` (`SHTP_CHANNEL_REPORTS`); skips `0xFB` (5 bytes); parses 10-byte reports:
     - `0x04` (accel): `int16 LE` at `+4,+6,+8`, divide by `256.0f` (m/s²).
     - `0x02` (gyro): `int16 LE` at `+4,+6,+8`, divide by `512.0f` (rad/s).
     - `0x03` (mag): `int16 LE` at `+4,+6,+8`, divide by `16.0f` (µT).
2. **I2C2 → u-blox GPS (DDC/I2C)** (`gps_driver.c:15-349`):
   - **7-bit address `0x42`** (`0x42 << 1`), 400 kHz, timeout `100 ms`.
   - **Init**: `HAL_I2C_IsDeviceReady` (5 trials), then writes UBX-CFG-VALSET (`B5 62 06 8A 09 00 00 01 00 00 02 00 72 10 00 <ckA> <ckB>`) to disable NMEA on I2C. Retried every ~900 ms if failed (`gps_app.c:94-101`).
   - **Poll cycle** (every 1000 ms: 100 ms wait + 900 ms delay):
     - Sends UBX-NAV-PVT poll (`B5 62 01 07 00 00 08 19`) and UBX-NAV-SAT poll (`B5 62 01 35 00 00 36 A5`).
     - Delays 100 ms, then loops reading 2-byte big-endian available count from reg `0xFD` and up to 128-byte chunks from reg `0xFF` (max 4096 bytes).
     - Parses UBX frames (`0xB5 0x62`, 8-bit Fletcher checksum): `NAV-PVT` (class `0x01`, id `0x07`, len ≥ 92) and `NAV-SAT` (class `0x01`, id `0x35`, counts 12-byte blocks after 8-byte header where byte `+2` > 0 as `num_sv_heard`).
3. **UART4 (Radio) / USART2 (Cellular)** (`telemetry_driver.c:16-37`, `telemetry_driver.h:22-30`, `telemetry_app.c:94-183`):
   - 230400 8N1, DMA TX (`HAL_UART_Transmit_DMA`), gated by binary semaphore `usart1_tx_semaphore` released in `HAL_UART_TxCpltCallback` (`interrupts.c:12-18`).
   - **24-byte packed frame** (`TEL_Msg_TypeDef`):
     - `[0..7]`: `double` UNIX epoch timestamp (seconds + ms), **byte-reversed** (`BITOPS_64BIT_REVERSE`)
     - `[8]`: `'#'` (`0x23`)
     - `[9..12]`: `uint32` CAN ID, **byte-reversed** (`BITOPS_32BIT_REVERSE`)
     - `[13..20]`: 8 data bytes
     - `[21]`: `DLC & 0x0F`
     - `[22..23]`: `'\r'`, `'\n'`
   - No UART RX is used.

### 3.4 CAN (`tel/driver/can_driver.c`, `tel/driver/can_driver.h`, `tel/app/can_app.c`)
- **Hardware Filter** (`can_driver.c:147-160`): Bank 0, 16-bit IDMASK, ID=0, Mask=0 → **accepts all CAN IDs** into FIFO0.
- **Received**: Every RX frame updates `canload` bit counter and is forwarded over UART telemetry (filtered by `filter_whitelist` in `tel/app/can_app.h:23-88` only if `!CAR_CONFIG_CAN_MSG_ALL && !DEBUG`).
  - `0x300` (Std, `RTC_TIMESTAMP_MSG_ID`): one-shot RTC sync (`rtc_app.c:17-47`): `[0]=sec, [1]=min, [2]=hr, [3]=day, [4]=month, [5]=year` (binary, year since 2000).
- **Transmitted** (all Std; every TX except `0x763` is also forwarded via `TelAppTransmitInternalMsg()`):
  - `0x750` (DLC 4, 1000 ms): `uint32 LE` uptime seconds (`diagnostics.c:31-47`).
  - `0x751` (DLC 1, 100 ms): TEL fault flags (`diagnostics.h:18-29`): b0=`tel_crash_iwdg`, b1=`imu_read_fail`, b2=`imu_write_fail`, b3=`gps_read_fail`, b4=`gps_write_fail`, b5=`mcu_overtemp`, b6=`mcu_undervoltage`.
  - `0x752`/`0x753`/`0x754` (DLC 8, 100 ms when IMU reports): IEEE-754 `float LE` `[0..3]=accel_{x,y,z}`, `[4..7]=gyro_{x,y,z}` (`imu_driver.c:264-285`).
  - `0x755`/`0x756`/`0x757` (DLC 4, 100 ms when IMU reports): IEEE-754 `float LE` `[0..3]=mag_{x,y,z}` (`imu_driver.c:287-301`).
  - `0x758` (DLC 8, 1000 ms if `FIX_OK`): `[0..3]` `int32 LE` lon×1e7, `[4..7]` `int32 LE` lat×1e7 (`gps_app.c:138-147`).
  - `0x759` (DLC 8, 1000 ms if `FIX_OK`): `[0..3]` `int32 LE` height MSL (mm), `[4..5]` `uint16 LE` ground speed (cm/s), `[6..7]` `uint16 LE` heading (deg×100) (`gps_app.c:149-159`).
  - `0x75A` (DLC 8, 1000 ms if new PVT): `[0]` fix_type, `[1]` flags (b0=fix_ok, b1=diff_soln, b2=date_valid, b3=time_valid, b4=fully_resolved), `[2]` num_sv, `[3]` num_sv_heard, `[4..5]` `uint16 LE` PDOP×100, `[6..7]` `uint16 LE` h_acc (cm) (`gps_app.c:161-182`).
  - `0x75B` (DLC 6, 1000 ms if date+time valid): `[0]=sec, [1]=min, [2]=hr, [3]=day, [4]=month, [5]=year-2000` (`gps_app.c:184-197`).
  - `0x75C` (DLC 5): Commit hash — defined (`diagnostics.c:62-72`), **never called** in `tasks.c`.
  - `0x763` (DLC 1, 100 ms): `[0]` `uint8` CAN bus load % over 500 ms sliding window (`can_app.c:56-64`, `canload.c:76-84`).
  - `0x764` (DLC 6, 100 ms): `[0..1]` `uint16 LE` `vdd_mv`, `[2..3]` `int16 LE` `temp_c`, `[4]` TEC, `[5]` REC (`diagnostics.c:74-95`).

### 3.5 Behaviour & Startup
- **Startup** (`main.c:102-127`): `MX_*_Init()` → `TelemetryDriverInit()` (latches `PC6`) → `CanAppInit()` → `osKernelInitialize()` → `MX_FREERTOS_Init()` (creates `usart1_tx_semaphore` + 6 static tasks + `defaultTask`) → `osKernelStart()`.
- **Tasks**: `TasksDiagnostics` (High1, 100 ms), `TasksIMU` (Low1, 100 ms), `TasksCanload` (Low1, 100 ms), `TasksGPS` (Low1, 1000 ms), `TimeSinceStartup` (Low1, 1000 ms), `TasksIWDG` (Low, 100 ms).

### 3.6 Emulation Gotchas
- **UART DMA TX completion IRQ is mandatory**: `TelAppTransmitMsg` / `TelAppTransmitInternalMsg` blocks on `osSemaphoreAcquire(usart1_tx_semaphore, osWaitForever)` (`telemetry_app.c:106,124`). If DMA1 Ch7 (USART2) or DMA2 Ch5 (UART4) + UART TC IRQ don't fire `HAL_UART_TxCpltCallback`, **every task that transmits telemetry deadlocks**!
- **IMU `HAL_MAX_DELAY` on I2C1 (`0x4B`)**: If `I_INTN` (PC8) is LOW, `ImuDriverReadPacket()` blocks with `HAL_MAX_DELAY` (`imu_driver.c:169,179`). Keep `I_INTN` HIGH if not emulating BNO086 so `ImuDriverInit` times out cleanly after 5×(200+100) ms.
- **`ReadVdd_mV()` divides by `ReadAdc(VREFINT)` with no zero check** (`mcu_health_driver.c:39`), and `DiagnosticsInit()` has a bug (`void McuHealthDriverInit(void);` declaration instead of call, `diagnostics.c:28`) so ADC calibration is never run.
- **`ImuDriverInit()` uses `HAL_Delay(10)`** inside RTOS task (`imu_driver.c:63`).

---

## 4. `mdi` — Motor Drive Interface (Bare-Metal Superloop)

### 4.1 GPIO Table (`mdi/cube/Core/Inc/main.h:60-98`, `mdi/cube/Core/Src/main.c:379-457`, `mdi/cube/mdi.ioc:83-200`)

| Pin | Name | Mode / Dir | Pull | Init | Active Level | Physical Function & Code Usage |
|---|---|---|---|---|---|---|
| PA0 | `ACCEL_LED` | Output PP | NOPULL | LOW | — | Configured, unused in code |
| PA1 | `REGEN_LED` | Output PP | NOPULL | LOW | Active-HIGH | Mirrors STR `0x580` `data[0]` bit 0 (`can_app.c:108-115`, `gpio_driver.c:39-45`) |
| PA2 | `ECO_LED` | Output PP | NOPULL | LOW | Active-HIGH | Mirrors DRD `0x401` `data[4]` bit 1 (`can_app.c:94-99`, `gpio_driver.c:31-37`) |
| PA3 | `SPI1_RDY` | Input | NOPULL | — | — | MAX31865 DRDY (unused in code; driver polls) |
| PA4 | `SPI1_CS` | Output PP | NOPULL | HIGH | Active-LOW | MAX31865 software chip select (`rtd_driver.c:147,152,174,183`) |
| PA5/PA6/PA7 | SPI1_SCK/MISO/MOSI | AF (`SPI1`) | — | — | — | MAX31865 RTD interface (Mode 1: CPOL=0, CPHA=2EDGE, 4.5 MHz, `main.c:319-327`) |
| PA11 | `MC_LED` | Input | NOPULL | — | — | Motor controller status input (unused in code) |
| PB2 | `BOOT1` | Output PP | NOPULL | LOW | — | Unused in code |
| PB6 / PB7 | `REG_SCL` / `REG_SDA` | AF OD (`I2C1`) | — | — | — | 100 kHz I2C to Regen DAC7571 (`mdi_driver.c:37`) |
| PB8 / PB9 | CAN_RX / CAN_TX | AF (`CAN1`) | — | — | — | 500 kbps CAN bus |
| PB10 / PB11 | `ACC_SCL` / `ACC_SDA` | AF OD (`I2C2`) | — | — | — | 100 kHz I2C to Accel DAC7571 (`mdi_driver.c:32`) |
| PB12 | `PWR` | Output **OD** | NOPULL | LOW | **Active-LOW = Eco**, HIGH (open-drain release) = Power | Motor controller eco/power line (`mdi_driver.c:53-54`: `eco_mode ? RESET : SET`) |
| PB13 | `PIN_6` | Output PP | NOPULL | LOW | — | Unused in code |
| PB14 | `DIR` | Output **OD** | NOPULL | LOW | HIGH (OD release) = FWD, LOW = REV | Motor controller direction line (`mdi_driver.c:51-52`: `direction ? SET : RESET`) |
| PC1 | `FWD_LED` | Output PP | NOPULL | LOW | Active-HIGH | ON when DRD `0x401` `data[4]` b0 == 1 (`can_app.c:100-105`, `gpio_driver.c:21-29`) |
| PC2 | `REV_LED` | Output PP | NOPULL | LOW | Active-HIGH | ON when DRD `0x401` `data[4]` b0 == 0 (`can_app.c:100-105`, `gpio_driver.c:21-29`) |
| PC6 | `ROT_IP` | Input | NOPULL | — | — | Unused in code |
| PC10 / PC11 | UART4_TX / RX | AF (`UART4`) | — | — | — | 115200 8N1, unused |
| PC12 | `DEBUG_LED` | Output PP | NOPULL | LOW | Toggle | Heartbeat LED toggled every 1000 ms (`diagnostic.c:85`) |
| PD2 | `RTD_LED` | Output PP | NOPULL | LOW | Active-HIGH | ON when debounced RTD faults != 0 (`diagnostic.c:104`, `gpio_driver.c:12-19`) |

### 4.2 ADC
None — `mdi` does not configure or use any ADC peripheral.

### 4.3 Buses
1. **I2C1 (Regen) & I2C2 (Accel) → 2× TI DAC7571 (12-bit DAC)** (`mdi_driver.h:15,19`, `mdi_driver.c:17-39`):
   - **Both at 7-bit address `0x4C`** (`0x4C << 1`) on separate buses (`hi2c1` = regen, `hi2c2` = accel), 100 kHz, `HAL_MAX_DELAY`!
   - Clamps input 10-bit code to `MDI_MAX_DAC_VALUE = 920` (`(uint16_t)(0.90f * 0x3FF)`), shifts left by 2 (`<< 2`) into 12-bit DAC7571 format, transmits 2 bytes big-endian: `{val >> 8, val & 0xFF}` (upper 4 bits `0000` = normal mode).
2. **SPI1 → MAX31865 RTD-to-Digital Converter (3-wire PT1000)** (`rtd_driver.c:10-282`, `main.c:319-330`):
   - Mode 1 (`CPOL=0, CPHA=2EDGE`), 8-bit MSB-first, 4.5 MHz, software CS on PA4, timeout `100 ms` (`HAL_SPI_TransmitReceive`, 2 bytes per register access: TX `{addr, val}` for write; TX `{addr & 0x7F, 0x00}`, RX `{junk, data}` for read).
   - **Init writes** (`rtd_driver.c:112-128`):
     - `0x83` (High Fault MSB) = `0x71`, `0x84` (LSB) = `0xA6` (`0x71A6` = 200 °C)
     - `0x85` (Low Fault MSB) = `0x36`, `0x86` (LSB) = `0x52` (`0x3652` = -40 °C)
     - `0x80` (Config) = `0xD0` (`VBIAS|AUTO|3WIRE|60Hz`), then `0x80` = `0xD2` (adds `FAULTCLR`, which self-clears).
   - **Every 1000 ms read** (`RtdDriverGetTemp`, `rtd_driver.c:64-110`):
     - Reads reg `0x00` (Config): **must return `0xD0`** (with self-clearing bits `0x22` masked off), else re-runs `RtdDriverInit()` and returns `RtdStatusHalError` (`mdi_rtd_comm_error = 1`)!
     - Reads reg `0x01` (RTD MSB) and `0x02` (RTD LSB) → 16-bit `buf`.
     - If `buf & 0x01`: reads reg `0x07` (Fault Status, masked `& 0xFC`), feeds leaky debounce counter (+1 fault / -1 clean, latches at 5, clears at 0), clears fault (`write 0x80 = 0xD2`).
     - Otherwise: `raw15 = buf >> 1`; `R = (raw15 / 32768.0f) * 3987.0f`; `temp_c = (int32_t)((R - 1000.0f) / (0.00385 * 1000.0f))`. (e.g., 25 °C → `R ≈ 1096.25 Ω` → `raw15 ≈ 9009` → `buf = 0x4662`.)

### 4.4 CAN (`mdi/driver/can_driver.c`, `mdi/driver/can_driver.h`, `mdi/app/can_app.c`, `mdi/app/diagnostic.c`)
- **Hardware Filter** (`can_driver.c:42-61`): Bank 0, 32-bit IDLIST, FIFO0 → accepts **only** Std IDs `0x401` and `0x580`.
- **Received Frames** (processed in `HAL_CAN_RxFifo0MsgPendingCallback` ISR):
  - `0x401` (Std, DRD motor command): `[0..1]` `uint16 LE` `accel_DAC`, `[2..3]` `uint16 LE` `regen_DAC`, `[4]` b0=`direction` (`1`=FWD, `0`=REV), b1=`eco_mode`. Sets `FWD_LED`/`REV_LED`/`ECO_LED` immediately in ISR; queues command for superloop and resets 100 ms watchdog timestamp (`can_app.c:74-107`, `mdi_driver.c:57-68`).
  - `0x580` (Std, STR): `data[0]` b0 drives `REGEN_LED` (`can_app.c:108-115`).
- **Transmitted Frames**:
  - **`0x500` (Std, DLC 4, every 1000 ms)**: `[0..3]` `uint32 LE` uptime seconds (`diagnostic.c:75-88`).
  - **`0x501` (Std, DLC 3, once at boot + every 1000 ms)**: `[0]` flags (b0=`mdi_crash_iwdg`, b1=`mdi_voltage_over_threshold` [never set], b2=`mdi_motor_over_temp` [set ≥100 °C, clear ≤95 °C], b3=`mdi_rtd_fault`, b4=`mdi_rtd_comm_error`), `[1]` TEC, `[2]` REC (`diagnostic.c:136-144`, `diagnostic.h:12-23`).
  - **`0x502` (Std, DLC 6, every 1000 ms)**: `[0]` `rtd_read_success` (`0`/`1`), `[1..4]` `int32 LE` `rtd_temp_c` (°C, 0 on error), `[5]` debounced `RtdFaultFlags` (`diagnostic.c:98-134`).
  - **`0x504` (Std, DLC 5, every 1000 ms, 500 ms out of phase with diagnostics)**: Git commit hash (`tasks.c:26,48-52`, `diagnostic.c:90-96`).

### 4.5 Behaviour & Startup
- **Startup** (`tasks.c:13-29`): `CanAppInit()` → `RtdDriverInit()` → `DiagnosticInit()` → `MdiStopMotor()` (`accel=0, regen=0, DIR=HIGH/FWD, PWR=LOW/ECO`) → `DiagnosticSendFlags()` → `DiagnosticSetIwdgCrash(IwdgResetHandle())`.
- **Superloop** (`tasks.c:30-64`):
  - Every `100 ms`: `IwdgRefresh(&hiwdg)`.
  - Every `1000 ms`: sends `0x500`, `0x502` (reads MAX31865), `0x501` (all 3 Tx mailboxes).
  - Every `1000 ms` (offset 500 ms): sends `0x504`.
  - **Command timeout (`100 ms`, `MDI_MAX_TIMEOUT_VALUE`)**: if no `0x401` received within 100 ms, calls `MdiStopMotor()` on **every superloop iteration**!
  - On new `0x401`: applies `MdiSetMotorCommand()` (writes both DACs + `DIR`/`PWR`).

### 4.6 Emulation Gotchas
- **DAC7571 `HAL_MAX_DELAY` on I2C1 and I2C2 (`0x4C`)** (`mdi_driver.c:32,37`): Called at boot in `MdiStopMotor()` AND continuously in the superloop whenever `0x401` times out (>100 ms)! Both I2C1 and I2C2 **must** have a responding slave at `0x4C` (even a dummy sink) or `mdi` hangs during startup/timeout.
- **MAX31865 config readback check** (`rtd_driver.c:218-234`): A dummy SPI returning `0x00`/`0xFF` causes `RtdCheckConfig()` to fail every second, setting `mdi_rtd_comm_error = 1` and re-running `RtdDriverInit()`. Fake MAX31865 must store reg `0x00` (auto-clearing bit 1 `0x02`) and return `0xD0` on read `0x00`.
- **CAN Tx without queue**: `CanDriverSend()` drops frames silently if all 3 mailboxes are full (hence `0x504` is phase-shifted 500 ms from `0x500`/`0x502`/`0x501`).

---

## UNCERTAINTIES
- **Build type (`DEBUG` vs `Release`)**: As noted in `CLAUDE.md`, `make <board> Release` builds `Debug` (which disables IWDG on all 4 boards and bypasses TEL's CAN whitelist filter). Confirm whether your Renode ELFs are compiled with `-DDEBUG` or without it.
- **`drd` `BRK_IN` external circuitry**: Whether external hardware inverts `BRK_IN` (explaining falling-edge EXTI vs active-HIGH polling) cannot be confirmed from firmware alone; model behavior follows the exact HAL calls above.
