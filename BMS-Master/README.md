# BMS-Master

Controller board of the BMS. It sits on the LV side and:

- reads the six `BMS-Module`s (96 cells, temperatures) through a BQ79600-Q1
  bridge on the daisy chain,
- reads the pack current (LEM DHAB S/124),
- runs the limit checks, SoC estimation, balancing control and fault latch,
- drives `AMS_OK` to the SDC board, stops the charger, and sends CAN1 (full
  telemetry) and CAN2 (summary to the ECU/dashboard).

New to the project: read the [root README](../README.md) and
[`Reference Docs/README.md`](../Reference%20Docs/README.md) first. The
schematic is in [`BMS-Master_Schematics.pdf`](BMS-Master_Schematics.pdf).

## Contents

Each section explains one part of the board: what was chosen, why, and the
sources. The Altium sheet is in brackets.

- [Block diagram](#block-diagram)
- [Schematic structure](#schematic-structure): how the sheets connect (`Top.SchDoc`)
- MCU
  - [MCU selection: STM32G474](#mcu-selection-stm32g474) (`MCU_STM32.SchDoc`)
  - [Balancing switch](#balancing-switch) (`MCU_STM32.SchDoc`)
  - [Crystal](#crystal) (`MCU_STM32.SchDoc`)
- Daisy chain to the modules
  - [Isolation transformer](#daisy-chain-isolation-transformer-selection) (`Stack_Interface.SchDoc`)
- CAN
  - [CAN transceiver](#can-transceiver-selection) (`CAN.SchDoc`)
- Current measurement
  - [Current sensor](#current-sensor-selection) (`Current_Sense.SchDoc`)
- Outputs to the car
  - [`AMS_OK` signal to the SDC](#ams_ok-signal-to-the-sdc) (`AMS_SDC.SchDoc`)
  - [Charger interface](#charger-interface) (`Charger.SchDoc`)
- Power (`Power.SchDoc`)
  - [Power budget](#power-budget)
  - [LV input protection](#lv-input-protection)
  - [Buck converter: TPS62933F](#buck-converter-tps62933f)
  - [LDOs (+5V, +3V3)](#ldos-5v-3v3)
  - [Power indicator LEDs](#power-indicator-leds)
- [Connectors](#connectors) (`Connectors.SchDoc`)
- [PCB renders](#pcb-renders)
- [PCB trace widths](#pcb-trace-widths)
- [Test points](#test-points)
- [Progress](#progress): what's done and the to-do list

## Block diagram

![BMS-Master block diagram](docs/block-diagram.svg)

- SPI to the **BQ79600-Q1 bridge** (plus `SPI_RDY` and `NFAULT` interrupts),
  reading the daisy-chained cell-monitor stack.
- Reads the accumulator **current sensor**.
- Runs **limit checks, SoC estimation, balancing control, fault latch**.
- Drives the **`AMS_OK` signal** (12 V) directly (not via CAN/ECU) to the SDC
  board, which holds the latch and relay. Low opens the SDC, in both driving
  and charging states.
- **CAN1**: full telemetry (96 cells, 192 temps, balancing state, I, V).
  **CAN2**: summarized state (SoC, max cell V, max temp, fault code) to
  ECU/dashboard.
- Drives the **isolated charger regulation bus** (opto STOP signal).
- v1 uses the STM32's internal watchdog (IWDG). An external watchdog is planned
  for v2.

## Schematic structure

Hierarchical design: `Top.SchDoc` only holds sheet symbols and the wires
between them. Project options: net identifier scope **Hierarchical**,
**Higher Level Names Take Priority** on, multi-channel designators
`$Component_$RoomName`.

![Top.SchDoc: sheet symbols and the wires and harnesses between them](docs/top-level.png)

| Sheet symbol | File | Talks to |
|---|---|---|
| `MCU` | `MCU_STM32.SchDoc` | everything below |
| `CONN` | `Connectors.SchDoc` | J1–J4: `PWR`, `CAN1`, `CAN2`, `SDC`, `ISENSE`, `STACK`, `CHG`, `MCU` (SWD) |
| `PWR` | `Power.SchDoc` | `LV_IN` from J1 |
| `CAN1`, `CAN2` | `CAN.SchDoc` (same file twice) | bus to J1, `CAN_MCU` to `MCU` |
| `STACK` | `Stack_Interface.SchDoc` | `ISO_COMH_P/N` to J2, `BQ97600_SPI` to `MCU` |
| `ISENSE` | `Current_Sense.SchDoc` | `ISENSE_HI/LO` from J1, `ISENSE_ADC` to `MCU` |
| `CHG` | `Charger.SchDoc` | `REGBUS_STOP` to J3, `CHG_EN` from `MCU` |
| `SDC` | `AMS_SDC.SchDoc` | `AMS_OK` to J1, `AMS_OK_MCU` from `MCU` |

**Rules we follow:**

- **Harness for grouped logic signals** that always travel together between
  the same two sheets: `CAN_MCU` (TXD, RXD), `BQ97600_SPI`, `ISENSE_ADC`,
  `SWD` (SWDIO, SWCLK, SWO, NRST).
- **Plain ports for differential pairs and single signals:** CAN P/N,
  `ISO_COMH_P/N`, `ISENSE_HI/LO`, `LV_IN`, `AMS_OK`, `REGBUS_STOP`, `CHG_EN`,
  `AMS_OK_MCU`. A harness would hide the pair and the net names.
- **Differential pairs end in `_P`/`_N`** (Altium only pairs nets with those
  suffixes by default) and carry a Differential Pair directive
  (`DifferentialPair = True`): `CAN_P`/`CAN_N` on `CAN.SchDoc`,
  `COMH_P`/`COMH_N` and `ISO_COMH_P`/`ISO_COMH_N` on `Stack_Interface.SchDoc`.
  CAN_H is `_P`, CAN_L is `_N`. The compiled project has four pairs:
  `CAN1`, `CAN2`, `COMH`, `ISO_COMH`.
  ([Altium: defining differential pairs](https://www.altium.com/documentation/altium-designer/schematic/defining-differential-pairs))
- **Power nets are power ports** (`+12V`, `+5V`, `+3V3`, `GND`,
  `+5V_REGBUS`, `GND_REGBUS`), global, so they never need a sheet entry.
- **One sheet for every off-board connector** (`Connectors.SchDoc`), so the
  cable pinout is on one page and matches [Connectors](#connectors).
- **CAN is one channel drawn once** and placed twice (`CAN1`, `CAN2`). The
  Without help the nets would come out as `CAN_CAN1_P`, `CAN_CAN1_N`, ...
  so `Top.SchDoc` has net labels `CAN1_P`, `CAN1_N`, `CAN2_P`, `CAN2_N` on the
  CAN wires; they win over the sheet's `CAN_P`/`CAN_N` because of Higher Level
  Names Take Priority.

## MCU selection: STM32G474

**Chosen: STM32G474** (LQFP64), fitted as the STM32G474RBT6 (see [Part change](#part-change-stm32g474ret6--stm32g474rbt6-2026-12-16)). Fallback: **STM32G473**, same pins and
features, only if the G474 is out of stock.

Six other candidates also meet every must-have (verdict table below). The
G474 is the only one that also meets every nice-to-have: built-in
op-amps/PGAs, the most ADCs, and the deepest CAN buffering.

### Requirements

| # | Requirement | Priority | Why |
|---|---|---|---|
| 1 | At least 2 CAN peripherals | Must | CAN1 = telemetry/diagnostics, CAN2 = ECU/dashboard. Classic CAN or CAN FD both count. |
| 2 | CAN FD support | Nice | With 64 B CAN FD frames a snapshot takes ~7 frames, against ~55 on classic CAN. Classic CAN at 1 Mbps still sends a full snapshot in ~7 ms, so this didn't decide anything. |
| 3 | SPI master for BQ79600-Q1 | Must | One SPI peripheral, plus `SPI_RDY` and `NFAULT` pins. |
| 4 | Hardware FPU | Must | SoC estimation algorithms. |
| 5 | RAM / Flash capacity | Must | Snapshot is ~420 B, plus limit tables, balancing state, fault latch, CAN queues. |
| 6 | Fast multi-channel ADC | Must | The Hall current sensor outputs a voltage proportional to current. The ADC reading is converted to a current and feeds the overcurrent check directly (fault latch and `AMS_OK`, not just telemetry). |
| 7 | Internal PGA / op-amp | Not needed | The sensor is a Hall sensor with a voltage output, not a shunt, so nothing needs amplifying before the ADC. |
| 8 | GPIO: 2 EXTI + outputs and a switch input | Must | `SPI_RDY` and `NFAULT` (interrupts), `AMS_OK_MCU`, charger opto (`CHG_EN`), balancing switch (`BAL_EN_N`), and the external watchdog toggle in v2. |
| 9 | Deep CAN buffering (non-blocking TX) | Should | Telemetry must not block the safety path (`AMS_OK`, fault latch, watchdog). |

### Candidates evaluated

STM32G474, G473, G491, G431, H503, H523/H563, H723/H743, F446, F405, F413,
F429/F407 and G0B1, from ST's CAN-capable families. The F303 was added
because ENNOID-BMS uses it (see
`Reference Docs/Shared/Open-Source BMS Projects/README.md`).

### Comparison matrix

| Requirement | Priority | G474 | G473 | G491 | G431 | H503 | H523/H563 | H723/H743 | F446 | F405 | F413 | F429/F407 | G0B1 | F303 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ≥2 CAN peripherals | Must | Meets | Meets | Meets | **Fails** | Verify | Meets | Meets | Meets | Meets | Meets | Meets | Meets | **Fails** |
| CAN FD support | Nice | Meets | Meets | Meets | Partial | Verify | Meets | Meets | Partial | Partial | Partial | Partial | Meets | Fails |
| SPI master for BQ79600-Q1 | Must | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets |
| Hardware FPU | Must | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | **Fails** | Meets |
| RAM / Flash capacity | Must | Meets | Meets | Meets | Partial | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets |
| Fast multi-channel ADC | Must | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Partial | Meets |
| Internal PGA / op-amp | Nice | **Meets** | Meets | Partial | Meets | Fails | Fails | Fails | Fails | Fails | Fails | Fails | Fails | Verify |
| GPIO requirements | Must | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Meets |
| Deep CAN buffering | Should | Meets | Meets | Meets | Meets | Meets | Meets | Meets | Partial | Partial | Partial | Partial | Meets | Partial |

The matrix was filled in from memory, not checked against each datasheet.
Check the CAN count, ADC count and memory sizes in CubeMX or the datasheet
before ordering (it's on the to-do list). The H503's CAN count is
unconfirmed.

### Verdict summary

| Variant | Must-haves (of 6) | Should/Nice (of 3) | Result | Verdict |
|---|---|---|---|---|
| **STM32G474** | 6/6 | 3/3 | Pass | **Recommended.** |
| STM32G473 | 6/6 | 3/3 | Pass | Same as G474. Fallback if out of stock. |
| STM32G491 | 6/6 | 2/3 | Pass | Fine with an external current sensor. |
| STM32G431 | 4/6 | 2/3 | Fail | Only one CAN. |
| STM32H503 | 5/6 | 1/3 | Fail | Check CAN count first. |
| STM32H523/H563 | 6/6 | 2/3 | Pass | Only worth it for a faster core or secure boot. |
| STM32H723/H743 | 6/6 | 2/3 | Pass | Overkill, big packages. |
| STM32F446 | 6/6 | 0/3 | Pass | Best F4 choice. Classic CAN is enough. |
| STM32F405 | 6/6 | 0/3 | Pass | Works. |
| STM32F413 | 6/6 | 0/3 | Pass | Works, 3x CAN. |
| STM32F429/F407 | 6/6 | 0/3 | Pass | Works, oversized. |
| STM32G0B1 | 4/6 | 2/3 | Fail | No FPU. Minimal-cost option only. |
| STM32F303 | 5/6 | 0/3 | Fail | Only one CAN, shared with USB packet SRAM. |

### Why G474 over the other passing candidates

- The G474 has the most ADCs of the candidates, more than the current
  sensor needs.
- The F4 parts have 3 CAN TX mailboxes, so they'd need a software TX queue to
  keep CAN from blocking the safety path. The G474's FDCAN has message RAM.
- The H7 and the larger F4 parts (F429/F407, F413) also pass everything, but
  are bigger and more expensive for no benefit here.
- The G473 is the same family, with the same analog blocks and CAN count. It's
  the fallback, not a second option.

The op-amps that the F4, H5 and H7 parts lack don't matter here, because
none are needed (requirement 7).

### Package

LQFP64: enough pins for everything above, with spares and the SWD pins.

### Part change: STM32G474RET6 → STM32G474RBT6 (2026-12-16)

The board was designed with the STM32G474RET6 (512 KB flash, LCSC C521608).
On 2026-12-16 JLCPCB had 0 in stock, so U1 is now the
**STM32G474RBT6** (LCSC C529413, 2,542 in stock, $6.37 at qty 1).

- Same die, same datasheet (DS12288 covers STM32G474xB/xC/xE). Only the
  flash size changes: 128 KB instead of 512 KB. RAM is 128 KB on both.
- Same LQFP64 pinout: checked pin by pin in the CubeMX database
  (`db/mcu/STM32G474R(B-C-E)Tx.xml`). No layout or routing change.
- The other pin-compatible parts with every pin function we use were also
  out of stock or not listed at JLC on 2026-12-16: G474RCT6, G473RCT6,
  G473RBT6 (pre-order), G483RET6 and G484RET6 (pre-order), G471R and
  G4A1RE (not listed). The G473RET6 (C730120, 164 in stock, $24.03) and
  G491RET6 (C3231005, 316 in stock, $13.35) are drop-in options if 128 KB
  runs out.

Flash use, measured with `arm-none-eabi-size` on the Debug build (`-O0`,
2026-12-16): 15,488 B flash, 1,992 B RAM. That build has only the CubeMX
init code. Our estimate for the full firmware (BQ79600 driver, limit checks
and fault latch, SoC, balancing, CAN1/CAN2 messages): 40–60 KB in a Debug
build. Not measured. A CAN bootloader or float `printf` would each add a
lot; neither is planned.

Changed: CubeMX project and linker script (`STM32G474RBTX_FLASH.ld`, 128 KB),
U1 parameters on `MCU_STM32.SchDoc`, `fab/BMS-Master-BOM.csv`. The symbol
and footprint are unchanged (the symbol keeps the name `STM32G474RET6`).

### Schematic (`MCU_STM32.SchDoc`)

![MCU_STM32.SchDoc: STM32G474RBT6 with decoupling, 20 MHz SMD crystal (SX5A20, 12 pF load caps), NRST and BOOT0, every used pin labelled, balancing switch, inputs on the left and outputs and buses on the right](docs/sch/mcu.png)

Sheet size A3. Layout follows signal flow:

| Where | What |
|---|---|
| Middle | STM32G474RBT6. Decoupling above it, crystal, NRST and BOOT0 to its left |
| Left | Inputs from other sheets: `CAN1_MCU`, `CAN2_MCU`, `ISENSE_ADC`, and the balancing switch (`BAL_EN_N`) |
| Right | Outputs `CHG_EN` and `AMS_OK_MCU`, and the `BQ97600_SPI` and `SWD` buses, next to the pins they use |

- Every used pin has a short wire and a net label with the CubeMX name. The
  harness entries and ports carry the same labels, so the connections are
  by name.
- The 29 unused pins have a no-ERC mark (X) and are left open.
- NRST: 10k pull-up, 100 nF to GND (DS12288 Figure 27), and a reset
  pushbutton to GND in parallel with the cap (XKB TS-1187A-B-A-B, SMD
  5.1 × 5.1 mm, 160 gf, LCSC C318884). Pins 1–2 and 3–4 are joined inside the
  switch; pin 2 goes to NRST, pin 4 to GND.

### Crystal

**Chosen: SCTF SX5A20.000F2010F30G** (LCSC C5830635), a 5032 (5.0 × 3.2 mm)
2-pad SMD crystal: 20 MHz, load capacitance CL = 10 pF, ESR ≤ 40 Ω, shunt
C0 ≤ 5 pF, ±10 ppm @ 25 °C, −40…+85 °C. Load caps are **12 pF C0G**
(Samsung CL05C120JB5NNNC, LCSC C26406).

- C5830634 (±10 ppm) was the first pick but has no EasyEDA model, so its
  identical-footprint sibling C5830635 (±20 ppm) is used instead.
- Gain-margin check (AN2867 Rev 23): `gmcrit = 4·ESR·(2πF)²·(C0 + CL)² ≈
  0.57 mA/V`, against the STM32G474 HSE limit of 1.5 mA/V (DS12288 Table 41)
  — a 2.6× margin, passes.

Source: `Reference Docs/Master/Crystal/SCTF SX5A Crystal Datasheet.pdf` (and
AN2867 Rev 23 for the gmcrit formula, plus DS12288 Table 41 Gm = 1.5 mA/V).

### Pin configuration

![STM32G474RBT6 pin configuration: assigned pins in green with their labels](../Firmware/docs/pinout.svg)

Pins are set in the CubeMX project
[`Firmware/BMS-Master/BMS-Master.ioc`](../Firmware/BMS-Master/BMS-Master.ioc). The
net labels on `MCU_STM32.SchDoc` use the same names. The full pin table and
peripheral settings are in [`Firmware/README.md`](../Firmware/README.md#pins).

### Sources

- [Google Sheet — stm32_requirements_matrix](https://docs.google.com/spreadsheets/d/1AgWugIduUw6VQksLgAckyC9UT4bKEkQZ88cZwor0tiw/edit?usp=sharing)
- `Reference Docs/Master/STM32 MCU/` — STM32G474xB/xC/xE datasheet (DS12288)
- `Reference Docs/Master/BQ79600/` — BQ79600-Q1 datasheet, design recommendations, software reference, bring-up
- `Reference Docs/Shared/Open-Source BMS Projects/README.md` — other BMS projects that use an STM32
- `Reference Docs/Master/Current Sensor/` — LEM DHAB S/124 datasheet (the current sensor in requirements 6 and 7)

## Balancing switch

A slide switch on the board that can force balancing off. It only overrides
to off: switching it on never starts balancing by itself. Balancing runs only
when all of these are true:

- switch on (`BAL_EN_N` low)
- no fault, temperatures OK
- max cell > 3.9 V and spread > 20 mV
- not driving

Balancing works with the charger unplugged and stops when the spread closes.

### Circuit (`MCU_STM32.SchDoc`)

<img src="docs/parts/alps-ssss811101.jpg" width="180" alt="ALPS SSSS811101 slide switch">

![Balancing switch on MCU_STM32.SchDoc: 10k pull-up from +3V3 and 100 nF on BAL_EN_N, switch pin 3 to BAL_EN_N, pin 2 and tabs 4-7 to GND](docs/sch/balancing-switch.png)

| Part | Connection | Why |
|---|---|---|
| ALPS SSSS811101 (LCSC C109335) | pin 2 (common) and tabs 4–7 to GND, pin 3 to `BAL_EN_N`, pin 1 unused | SMD right-angle slide switch, SPDT. Only reachable with the box open, so it can't be knocked by accident. |
| 10k pull-up | +3V3 to `BAL_EN_N` | Holds the line high (balancing off) when the switch is off, during MCU reset (no internal pull-up yet) and if a joint fails. |
| 100 nF | `BAL_EN_N` to GND | With the 10k, ~1 ms filter against contact bounce and noise. |

- **Active low:** switch on connects `BAL_EN_N` to GND = balancing allowed.
  Anything that goes wrong reads high = balancing off, the safe direction.
- **10k vs the switch's minimum load:** the switch needs at least 50 µA at
  3 V to switch reliably. 3.3 V / 10k = 330 µA. Keep the pull-up below ~66k.
- **Ratings:** 0.3 A / 5 V DC max, 50 µA / 3 V DC min, −40 to +85 °C.
- **PCB:** the land pattern has two ø0.9 mm locating holes; make sure the
  footprint has them.
- **Firmware:** read `BAL_EN_N` a few times before acting (debounce).

Source: `Reference Docs/Master/Balancing Switch/ALPS SSSS811101 Datasheet.pdf`

## Daisy-chain isolation transformer selection

**Chosen: Bourns SM91502ALE** (LCSC C915690), on both ends of every
daisy-chain link: the BQ79600-Q1 side on this board and COMH/COML on every
`BMS-Module`.

<img src="docs/parts/bourns-sm91502ale.jpg" width="200" alt="Bourns SM91502ALE transformer">

On this board the transformer is the TS/LV isolation barrier: the BQ79600-Q1
and STM32 are LV, and everything past the transformer is TS. Between modules
it only isolates TS from TS (one module's voltage, ~67 V).

![Stack_Interface.SchDoc: BQ79600-Q1 with SPI pull-ups, COMH filter and ESD diodes, SM91502ALE transformer to ISO_COMH_P/N](docs/sch/stack-interface.png)

`Stack_Interface.SchDoc`: the BQ79600-Q1 (top) and the COMH link through the
transformer to J2 (bottom).

`R29`, the 1 kΩ COML termination, was removed: `COMLP`/`COMLN` are left
unconnected, matching TI SLUAA16A §1.5 ("leave unconnected if not used").

### TI's validated list

The BQ79616 datasheet points to SLVAEP4 (BQ79616-Q1 Daisy Chain
Communications) for transformer parts. Table 5-1 lists the parts TI tested
with the BQ7961x:

| Part | Supplier | Inductance (OCL) | Height |
|---|---|---|---|
| HMU1228NL | Pulse | 150–370 µH | 6.85 mm |
| HM2147NL | Pulse | 580–1285 µH | 3.45 mm |
| SM91502AL | Bourns | 150–450 µH | 5.72 mm |

TI's rules from the same section:

1. Prefer parts in the **150–600 µH** range.
2. Use the **same part number on both ends** of every link (COML of the upper
   device and COMH of the lower one).
3. Anything **off this list** needs your own system-level validation over
   temperature, fast transactions and EMI.

Only parts on this list were considered.

### Rule check (max TS voltage 403 V)

The FSG 2026 rules (used by FSUK) apply to the transformer on this board,
because it is the TS/LV barrier:

- **EV 1.2.1 — galvanic isolation.** The AC test voltage (RMS, 1 min) must be
  above 3 × max TS voltage or 750 V, whichever is higher: **> 1209 Vrms**. The
  barrier's working voltage, if specified, must be above max TS voltage:
  **> 403 V**.
- **EV 4.3.6 — TS and LV on the same PCB.** At 300–600 V: **3.0 mm clearance**,
  and **20 mm creepage**, or **4.0 mm with conformal coating**.

### Candidates compared

All values from each part's datasheet in `Reference Docs/Shared/BMS Isolation Transformers/`.

| | **SM91502AL** (Bourns) | HMU1228NL (Pulse) | HM2147NL (Pulse) |
|---|---|---|---|
| Inductance (OCL) | 150–450 µH | 150–370 µH | 500 µH min (TI: 580–1285 µH) |
| Inside TI's 150–600 µH window | **Yes** | Yes | **No** |
| Height | 5.72 mm | 6.85 mm | 3.45 mm |
| Hipot, primary to secondary | 4300 VDC, 1 mA, 60 s | 4300 VDC, 60 s | 4300 Vrms, 60 s |
| Working voltage | 1000 VDC | 1000 VDC | 1500 VDC |
| Insulation grade | Functional | **Basic** | Functional |
| Creepage / clearance (part) | Not stated | **10 mm / 7 mm** | >3 mm / not stated |
| Operating temp | −40 to +125 °C | −40 to +125 °C | −40 to +125 °C |
| AEC-Q200 | Yes | Not stated | Yes |
| Built-in common-mode choke | Yes | Yes (1CT:1CT) | No |
| TI reference design | — | TIDA-010271 | — |

All three pass EV 1.2.1. The working voltage is above 403 V for all three.
The hipot needs one line of explanation for the two VDC-rated parts: a
4300 VDC test stresses the barrier to 4300 V peak, the same as a ~3040 Vrms AC
test, which is well above the 1209 Vrms required.

### Why SM91502AL

- **Inside TI's preferred inductance range.** 150–450 µH sits in the middle of
  the 150–600 µH window. HM2147NL is above it.
- **AEC-Q200 compliant**, rated −40 to +125 °C.
- **Lower than the HMU1228NL** (5.72 mm vs 6.85 mm). There are two transformers
  on each of six module boards inside the TSAC.
- **Common-mode choke built in**, so no separate choke is needed on the link.
- **Second source with the same footprint:** the CND-tek CB0603S has the same
  package dimensions and land pattern (check the pinout), 150–370 µH, 4300 VDC hipot, 1000 VDC working
  voltage, and states >5 mm creepage. It is **not** on TI's list, so treat it
  as a fallback that needs its own validation, not a drop-in.

### Caveats

- **Functional insulation, creepage not stated.** The SM91502AL datasheet
  rates the construction as "Functional insulation" and gives no creepage or
  clearance figure.

  | Grade | What it means |
  |---|---|
  | **Functional** | Only enough insulation for the circuit to work. Not designed or certified to protect people from shock. |
  | **Basic** | Certified as one level of protection against shock. |
  | Supplementary / Reinforced | Stronger, for double protection. |

  On this board the transformer is the TS/LV barrier. EV 1.2.1 doesn't ask
  for a grade, only test voltage > 1209 Vrms, working voltage > 403 V and
  insulation ≥ 0.2 MΩ, and the SM91502AL passes all three on paper. The risk
  is a scrutineer refusing a TS/LV barrier labelled "Functional".

  **Action before ordering:** ask the competition's electrical officials (the
  ESA here means FSUK's electrical scrutineers, via the rules Q&A; not our
  ESO) whether a Functional-rated transformer that meets EV 1.2.1 is accepted.
  If not, or to avoid the risk, switch to the **Pulse HMU1228NL**: Basic,
  10 mm creepage stated, used in TI's TIDA-010271. Downsides: taller (6.85 mm
  vs 5.72 mm), and it must be the same part on both ends, so the module boards
  change too.
- **PCB spacing is a layout job.** On this board the two pad rows of the
  transformer are the TS/LV boundary. Measured on the placed footprint in
  Altium: **6.5 mm** copper edge to copper edge (pad size, not the mask
  opening). The earlier estimate from the datasheet land
  pattern was 4.5 mm. 6.5 mm meets 4.0 mm with conformal coating and the
  3.0 mm clearance, but not 20 mm uncoated. **This board needs conformal coating**, or a slot under the
  transformer. Mark the TS and LV areas on the silkscreen, as EV 4.3.6
  requires.
- **Same part on both ends.** With identical module boards this is automatic.
  It's noted on the schematic so nobody substitutes a different transformer on
  one board later.
- **Ordering code.** `SM91502ALE` = SM91502, A (AEC-Q200), L (Cu/Ni/Sn
  termination), E (tape and reel, 800 pcs/reel).

### Sources

- `Reference Docs/Shared/BQ796xx/BQ79616-Q1 Daisy Chain Communications (slvaep4).pdf` — Section 5.1, Table 5-1
- `Reference Docs/Shared/BMS Isolation Transformers/` — datasheets for SM91502AL, HMU1228NL, the Pulse BM101 family (HM2147NL), and CND-tek CB0603S
- `Reference Docs/Module/TIDA-010271 Reference Design/` — uses HMU1228NL
- `Reference Docs/Shared/FSUK Rules/FSG-Rules_2026_v1.1.pdf` — EV 1.2.1, EV 4.3.6 and Table 5

## CAN transceiver selection

**v1 (this prototype): TCAN1042V-Q1** (SOIC-8, `TCAN1042VDRQ1`, LCSC
C485806) on CAN1 and CAN2. VIO is on `+3V3`, the same rail as the STM32, so
the logic connects directly. VCC is on `+5V`.

**v2: TCAN1462V-Q1.** This was the first pick (reasons below). LCSC, our only
supplier, has the SOIC-8 `TCAN1462VDRQ1` out of stock and only the VSON-8
`TCAN1462VDRBRQ1`, which is leadless and needs reflow or hot air. v1 is hand
soldered, so it uses the TCAN1042V-Q1: same vendor, same AEC-Q100 grade, same
functional-safety documentation, but no SIC. **Check LCSC for the SOIC-8
`TCAN1462VDRQ1` before v2** and switch if it's in stock.

![CAN.SchDoc: CAN_MCU harness, TXD/RXD pull-ups and 0R series resistors, TCAN1042VDRQ1, split termination 2x 60.4R with 4.7 nF, 20 pF bus filter caps, PESD2CAN24 TVS at the bus ports](docs/sch/can.png)

`CAN.SchDoc` is one channel; `Top.SchDoc` uses it twice (CAN1, CAN2).

### Circuit, checked against the TCAN1042-Q1 datasheet

| Part | Value | Datasheet (SLLSES9D) |
|---|---|---|
| VCC | `+5V`, 4.7 µF + 100 nF | 4.5–5.5 V; 4.7 µF bulk + 0.1 µF bypass (section 11) |
| VIO | `+3V3`, 100 nF | 3.0–5.5 V (Table 7.4); 0.1 µF at the pin |
| STB | 0R to GND | Low = normal mode. STB has an internal pull-up, so left open the transceiver goes to standby (9.3.5) |
| TXD, RXD | 10k pull-ups, 0R series | TXD pull-up optional, needed only for open-drain hosts; series resistors optional (12.1) |
| Split termination | 2× 60.4 Ω 1206 0.25 W (UNI-ROYAL 1206W4F604JT5E, C57572) + **4.7 nF** to GND (Samsung CL05B472KB5NNNC, C84705) | Fig. 10-2. The 4.7 nF holds the bus common mode steady; the old 20 pF did nothing. 1206 because a CAN_H short to 12 V puts ~1.2 W in the pair |
| Bus filter caps | 20 pF CAN_H→GND and CAN_L→GND, kept equal | Optional C4/C5 in Fig. 12-1; a mismatch would unbalance the bus |
| TVS | Nexperia PESD2CAN24T-QR, SOT-23, AEC-Q101 (C28933048) | Figs. 10-3/10-4, section 12.1: TVS at the connector |

**Termination:** only the two ends of each bus are terminated (10.2.2.1). A
third 120 Ω makes 40 Ω, below the 50 Ω the driver is specified for
(10.2.1.1). Fit both 60.4 Ω only on a bus where the BMS is an end node;
leave both off otherwise, so the two lines stay balanced.

**PCB:** TVS, bus caps and termination right at J1, in the signal path (12.1).

### Isolation: not required

Checked in the rulebooks (`Reference Docs/Shared/FSUK Rules/`):

- **EV 4.3.1:** "The entire TS and LVS must be galvanically isolated." This is
  about the TS/LV boundary.
- Both CAN buses are LV only (STM32 to ECU/dashboard). On this board the TS/LV
  boundary is the daisy-chain transformer to the BQ79600-Q1, which is already
  isolated.
- Searching both rulebooks for "isolat" and "galvanic" only finds the TS/LV
  boundary (EV 4.3.1) and component cases (EV 5.6.3, AIRs), nothing about CAN.
- The LSU FSAE BMS (`FSAE_LSU_BMS`) names its CAN nets `ISO_CAN1+/-`, but has
  no isolator in its schematics or BOM, so the name doesn't mean isolated.

### Requirements and candidates

| Requirement | Why |
|---|---|
| 3.3 V logic (VIO) | Connects directly to the STM32G474's 3.3 V pins, no level shifter. |
| Automotive grade (AEC-Q100) | The board sees vibration, heat near HV parts and electrical noise. |

Four candidates, specs from each datasheet (`Reference Docs/Master/CAN Transceivers/`):

| | TCAN1462V-Q1 | TCAN1042V-Q1 | TJA1057 | MCP2562FD |
|---|---|---|---|---|
| VCC / VIO | 4.5-5.5V / 1.7-5.5V | 4.5-5.5V / 3.3V or 5V | 4.5-5.5V / 2.91-5.5V | 4.5-5.5V / 1.8-5.5V |
| Max data rate | 8 Mbps (CAN FD + SIC) | 2 Mbps (5 Mbps "G" suffix) | 5 Mbps (all but "T" variant) | 8 Mbps (CAN FD) |
| Bus fault tolerance | ±58V | ±58V (±70V "H" variant) | ±42V | Not confirmed |
| AEC-Q100 | Grade 1, confirmed | Grade 1, confirmed | Qualified, confirmed | **Not in datasheet** — marketing language only |
| Functional Safety docs | Yes | Yes | No | No |
| Distinguishing feature | SIC — reduces ringing on multi-stub topologies | Direct TI/BQ79616 precedent | — | — |

### Why TCAN1462V-Q1 over TCAN1042V-Q1 (the v2 reasoning)

Both work (same vendor, same AEC-Q100 grade, same functional-safety
documentation). The difference:

- **SIC** (signal improvement capability) on the TCAN1462V-Q1 reduces ringing
  on buses with several unterminated stubs. The car harness has several CAN
  nodes (BMS-Master, ECU, dashboard) branching off the bus, not a clean
  daisy chain.
- **MCP2562FD:** ruled out, AEC-Q100 isn't stated in the datasheet.
- **TJA1057:** AEC-Q100, but no functional-safety documentation and no SIC.
  We stayed with TI like the rest of the chain (BQ79600-Q1, BQ79616).
- v1 uses the TCAN1042V-Q1 only because of package and stock. The SIC reason
  for v2 still stands.

### Sources

- `Reference Docs/Master/CAN Transceivers/` — datasheets for all four candidates
- `Reference Docs/Shared/FSUK Rules/` — FSUK and FSG rulebooks (isolation requirement check)
- `Reference Docs/Shared/Open-Source BMS Projects/FSAE_LSU_BMS/` — CAN wiring of another FSAE BMS (and the `ISO_CAN` naming above)

## Current sensor selection

**Chosen: LEM DHAB S/124** (two-channel open-loop Hall sensor, analog
outputs), around the 18 mm orange TS cable inside the TSAC. **Pending:**
FSUK's written confirmation of the isolation argument below, before the
Master layout is frozen.

<img src="docs/parts/lem-dhab-s124.jpg" width="240" alt="LEM DHAB S/124 current sensor">

The TS cable goes through the hole. The connector carries 5 V, GND and the two
outputs.

### What the rules require

| Rule | Requirement | Consequence |
|---|---|---|
| EV 5.8.2 | Full AMS inside the TSAC | Sensor and Master both inside the TSAC |
| EV 5.8.3 | AMS continuously measures TS current | This sensor |
| EV 5.8.10 | Open SDC if current exceeds a critical value for > 500 ms, accounting for accuracy and noise | Trip threshold includes the sensor error margin |
| EV 5.8.13, T 11.9 | AMS signals are System Critical Signals: open circuit, short to GND, short to supply and implausible values must give a safe state | Firmware fault checks, see below |
| EV 5.8.14 | Each monitored value's fault must be triggerable at inspection | Unplugging the sensor connector trips the AMS |
| EV 2.2.1 / 2.2.2 | Max 80 kW, max 500 A at the TSAC outlet | ~200 A at 403 V full pack, ~330 A at 240 V empty, 500 A peak |
| T 11.6.9 | BSPD and its sensors outside the TSAC | The BSPD needs its own current sensor; it cannot share this one |
| EV 1.2.1 | Anything crossing TS/LV is an isolation barrier | See isolation section |

### How it works

1. **Current makes a magnetic field.** The pack current in the cable creates
   a field circling it, proportional to the current.
2. **A core collects the field into a gap.** A magnetic ring around the cable
   gathers the field. All of it has to cross one small air gap, so the field
   in the gap is strong and proportional to the current
   (B<sub>gap</sub> ≈ μ₀·I / g).

   ![Cross-section: cable through the magnetic core, Hall chip in the air gap](docs/current-sensor/1-core-and-gap.svg)

   There are two cores side by side, one per channel. Channel 1 (FeNi core,
   ±75 A) gives fine resolution near zero. Channel 2 (FeSi core, ±500 A)
   covers full power.

3. **The Hall chip turns field into voltage.** A small constant current flows
   through a thin semiconductor plate. The field pushes the charges to one
   edge, creating a voltage across the plate proportional to the field, so
   to the cable current.

   ![Hall effect: bias current through a plate, field into the page, charges pushed to one edge](docs/current-sensor/2-hall-effect.svg)

4. **The ASIC amplifies and trims it** to a ratiometric output: 2.5 V at 0 A,
   moving up or down with current, always clamped between 0.25 V and 4.75 V
   while the sensor works.

```
Uout = (UC / 5) · (S · IP + 2.5)      ⇒      IP = (5 · Uout / UC − 2.5) / S
```

| Channel | Range | Sensitivity S | Output at full range | Used for |
|---|---|---|---|---|
| 1 (FeNi) | ±75 A | 26.7 mV/A | 0.50 / 4.50 V | Low current, charging, SoC |
| 2 (FeSi) | ±500 A | 4 mV/A | 0.50 / 4.50 V | Full power, overcurrent trip |

Supply 5 V ±5% (20 mA max), bandwidth 70 Hz, load ≥ 10 kΩ and ≤ 100 nF,
connector TE 1-1456426-5 (A = 5 V, B = high range, C = GND, D = low range).

### Interface to the Master

Each output goes through a 12 kΩ / 18 kΩ divider (×0.6) to an STM32 ADC pin.
The sensor's 5 V supply is measured on a third channel with the same divider,
because the output is ratiometric.

![Signal path from the DHAB output through the divider to the STM32 ADC](docs/current-sensor/3-signal-path.svg)

![Current_Sense.SchDoc: PESD5V0L2BT ESD diode on ISENSE_HI and ISENSE_LO at the ports, 12k/18k dividers with 22 nF and 100 nF, supply monitor divider, ISENSE_ADC harness](docs/sch/current-sense.png)

**ESD:** TDSEMI PESD5V0L2BT (C46956345, SOT-23, the same part as on the
stack interface) on `ISENSE_HI` and `ISENSE_LO` where they enter from J1.
Bidirectional, 5 V working voltage, 5.8–8.3 V breakdown, ≤ 100 nA leakage
at 5 V, 39 pF, 20 kV contact. The signals stay at or below 5 V, so the diode
never conducts in use. 39 pF + 22 nF is far under the sensor's 100 nF load
limit. On the PCB, place it at the connector pins. The sensor's `+5V` feed has
no TVS (a 5 V-standoff part on a 5 V rail would leak).

- 4.75 V max → 2.85 V at the pin; a short to 5 V → 3.0 V, so the two are distinguishable.
- The 18 kΩ bottom resistor pulls a broken wire to 0 V, which the range check catches.
- 30 kΩ total load, above the 10 kΩ minimum.
- Resolution: ~0.05 A/LSB on channel 1, ~0.34 A/LSB on channel 2, finer than the sensor error.

### Fault detection (T 11.9)

At startup the AIRs are open, so the true current is 0 A. The firmware checks
the supply, checks both channels are in range, checks both read ~0 A, and
stores the offset. Only then does the AMS report OK.

Every sample (~1 kHz) while running:

```mermaid
flowchart LR
    A[Supply 4.75–5.25 V?] -->|yes| B[Ch1 and ch2 in 0.2–4.8 V?]
    B -->|yes| C[Compute current, subtract startup offset]
    C --> D{"|I| below 70 A on ch2?"}
    D -->|yes| E[Ch1 and ch2 agree within ~20 A?]
    D -->|no| F[Use ch2]
    E -->|yes| G[Use ch1]
    G --> H{"|I| above trip limit?"}
    F --> H
    H -->|no| OK[OK]
    A -->|no| X[FAULT]
    B -->|no| X
    E -->|no| X
    H -->|yes| X
    X --> T[Persists ~100 ms → open SDC, latch]
```

The channel is chosen from channel 2's reading because above ~84 A channel 1
sits at its 4.75 V clamp, which still looks valid.

| Failure | What the ADC sees | Caught by |
|---|---|---|
| Signal wire broken | 0 V (pull-down) | Range check |
| Signal short to GND | 0 V | Range check |
| Signal short to 5 V | 5.0 V | Range check |
| Sensor supply lost | 0 V, supply monitor low | Supply + range check |
| Sensor GND broken | Probably high | Range check, **to be confirmed on the bench** |
| Stuck at a valid value | In range | Startup zero check, ch1/ch2 plausibility |
| Connector unplugged | 0 V on both | Range check (this is the inspection test) |

### Accuracy

Worst-case total error from the datasheet:

| | −40 °C | 25 °C | 125 °C |
|---|---|---|---|
| Ch1 at 0 A | ±0.35 A | ±0.15 A | ±0.35 A |
| Ch1 at ±75 A | ±2.50 A | ±1.30 A | ±2.50 A |
| Ch2 at 0 A | ±1.80 A | ±1.00 A | ±1.80 A |
| Ch2 at ±500 A | ±15.0 A | ±9.0 A | ±15.0 A |

The overcurrent trip is set to the cell limit minus channel 2's error
(e.g. 450 A cell limit → 435 A trip), so a sensor reading low can never hide
a real overcurrent (EV 5.8.10).

### Isolation (EV 1.2.1)

The copper is at TS voltage; the Hall chip and its wires are LV. Under a
single insulation fault the cable can sit the full 403 V from LV ground. There
are two barriers in series between them:

![Two isolation barriers in series: cable insulation, then the sensor housing](docs/current-sensor/4-isolation-barriers.svg)

| EV 1.2.1 (max TS 403 V) | Sensor housing alone | Orange cable insulation |
|---|---|---|
| Insulation resistance ≥ 500 Ω/V (≥ 0.2 MΩ) | 500 MΩ at 500 V ✅ | Not in datasheet, measure with a megger |
| Test voltage > 3 × 403 = 1209 V, 1 min | 2.5 kV ✅ | 2500 V ✅ |
| Working voltage, if stated, > 403 V | **UL 300 V ❌** | 600 V nominal ✅ |

The sensor housing on its own fails on paper: its UL 508 rating is 300 V, and
scrutineers check this line per component (FSCZ 2025 EV inspection sheet,
items 34–35). With a bare busbar this would rule the DHAB out. With an
insulated cable, the argument is that **the 600 V-rated cable insulation is
the isolation barrier and the sensor never touches TS potential**; the housing
is a second layer. This is our interpretation, so it needs FSUK's written
confirmation.

The cable is Jainson NBR rubber welding cable, orange (`Reference Docs/Master/TS
Cable/`): 600 V nominal, 2500 V test, −30 to +90 °C, which also meets EV 4.5.2
(insulation rated for max TS voltage) and EV 4.5.3 (≥ 85 °C). The datasheet
doesn't say whether 600 V is AC or DC.

### Mounting

The sensor hole is Ø 22.5 mm with one flat side 21.55 mm across; the cable
measures 18 mm. Fill the ~2 mm gap with a sleeve or split grommet so the cable
stays centred, and clamp the cable on both sides (EV 4.3.5; an open-loop
sensor's reading shifts slightly if the conductor moves in the hole).

### Alternatives considered

| | DHAB S/124 | LEM CAB 500-C/SP5 | LEM CAB-SF 500-C/SP1 | Isabellenhütte IVT-S | Amphenol HCSO-1WD 75/500 |
|---|---|---|---|---|---|
| Voltage rating | UL 300 V | UL 600 V | Not stated | 1000 V basic (IEC 60664) | Not stated |
| Insulation test | 2.5 kV | 2.5 kV | 2.5 kV | — | Not stated |
| Creepage | 3.1 mm | 7.2 mm | 7.2 mm | — | 3.95 mm |
| Output | Analog, 2 ch | CAN | CAN + CRC + counter, ASIL B | CAN | Analog, 2 ch |
| Supply | 5 V | 12 V | 12 V | 12/24 V | 5 V |

The CAN sensors avoid the 300 V question entirely but change the Master
design (third CAN bus instead of ADC inputs, CAN timeout/CRC checks instead of
range checks). They are the fallback if FSUK rejects the cable-insulation
argument. The HCSO-1W is electrically almost identical to the DHAB but its
datasheet gives no insulation figures at all.

### Open items

1. Read the cable type from its jacket printing: 18 mm matches both the
   double-insulated NBR/NBR 70 mm² (18.7 mm) and the single NBR 95 mm²
   (18.2 mm). Needed for EV 4.5.5 anyway.
2. Ask FSUK (rules Q&A) to confirm the cable insulation as the barrier for
   the DHAB S/124, naming the cable as welding cable.
3. Megger the cable-through-sensor assembly at 500/1000 V DC, and hipot it
   above 1209 Vrms (or ~1710 V DC) for 60 s, copper to all four sensor pins.
   Results and photos go in the ESF.
4. Bench calibration with N turns of wire through the hole (N × I looks like
   N × the current), both channels, both directions.
5. Fault-injection test for every row of the fault table, recording that the
   AMS opens the SDC in under 500 ms (T 11.9.7).

### Sources

- `Reference Docs/Master/Current Sensor/` — DHAB S/124 (v5), CAB-SF 500-C/SP1, HCSO-1W datasheets
- `Reference Docs/Master/TS Cable/Jainson NBR Welding Cable Datasheet.pdf`
- `Reference Docs/Shared/FSUK Rules/` — FSG 2026 v1.1 (EV 1.2.1, EV 2.2, EV 4.3.5, EV 4.5, EV 5.8, T 11.6, T 11.9) and FSUK 2026 supplementary
- [LEM CAB 500-C/SPx datasheet v4](https://www.lem.com/sites/default/files/products_datasheets/cab_500-c_spx_public_datasheet_v4.pdf), [Isabellenhütte IVT-S datasheet](https://www.isabellenhuette.com/hubfs/Files/Data-sheets/IVT-S.pdf?hsLang=en)
- [FS Czech 2025 EV inspection sheet](https://fsczech.cz/wp-content/uploads/2025/07/FSCZ25_InspectionSheet_EV.pdf) — isolation barrier checks
- [FSN 2022 accumulator inspection checklist](https://www.formula-student.nl/wp-content/uploads/2022/07/FSN-2022-Scrutineering-System-Accu-Inspection-Master.pdf) — current sensor disconnect test

## AMS_OK signal to the SDC

The SDC board (another team member) holds the AMS latch, reset and relays.
The BMS only sends one signal, `AMS_OK`, into a logic/comparator input on
that board: **12 V = OK, 0 V = open the SDC**.
`AMS_OK` is also used with the charger: the same signal opens the charging SDC (EV 7.2), so the AMS stops charging the same way it stops driving. It works alongside the Reg Bus soft stop on `Charger.SchDoc` (`CHG_EN`).

![AMS_OK driver schematic (AMS_SDC.SchDoc)](docs/ams-ok/ams-ok-driver.png)

Q1 = AO3401A (12 V high-side switch), Q2 = AO3400A (level shift). Q1's drain goes straight to J1 pin 3: the 2K2 output resistor (R36) was removed after a discussion with the SDC team (2026-12). The driver image above still shows it.

| Case | Result |
|---|---|
| MCU says OK | Q1 on, Q2 on, `AMS_OK` = 12 V |
| MCU says fault, MCU reset, BMS unpowered | 100k holds Q1 off, Q2 off, 0 V = SDC opens |
| Wire broken | SDC board pull-down reads 0 V = SDC opens |
| Short to GND | 0 V = SDC opens. With R36 removed, the current through Q1 is limited only by Q1 itself and F1 (1 A slow-blow) |

**Why two MOSFETs:** a MOSFET switches on gate minus source (V_GS).
- One P-MOSFET: its source is at 12 V, so a 3.3 V pin can never pull the gate high enough to turn it off.
- One N-MOSFET on top: its gate would need to be above 12 V + threshold, which needs a charge pump.
- One N-MOSFET to GND: a short to GND would read as OK, which T 11.9 forbids.

Q2 only level-shifts the drive for Q1. The two 10k split the gate drive to about −6 V, inside the AO3401A's ±12 V limit.

### Parts

| | Part | LCSC | Key specs |
|---|---|---|---|
| Q1 | AO3401A (P, UMW) | C347476 | V_GS(th) −0.5 to −1.3 V, V_GS ±12 V, V_DS −30 V |
| Q2 | AO3400A (N, UMW) | C347475 | V_GS(th) 0.65 / 1.05 / 1.45 V, C_iss 630 pF, C_rss 50 pF, I_GSS ±100 nA, V_GS ±12 V |

Both are UMW parts; the earlier AOS parts (C15127/C20917) were marked "not recommended for new designs" on LCSC.

The AO3400A replaced the 2N7002: the 2N7002's 2.5 V max threshold left only ~0.37 V of margin at a 3.3 V pin.

### Resistor values

Inputs: STM32G474 V_OH ≥ V_DD − 0.4 = **2.9 V** up to **8 mA** (DS12288 Table 55), floating pin leakage **±150 nA** (Table 54). Q2 sinks the Q1 divider: 12 V / 20k = **0.6 mA**, so Q2 needs V_G ≥ V_GS(th)max + 0.2 V = **1.65 V**.

**Gate resistor R_G (Q2 gate):**
- Min, protect the pin: the gate looks like a short at each edge (and permanently if Q2 fails gate-source short). R_G ≥ 3.3 V / 8 mA = **412 Ω**.
- Max, Q2 must still turn on through the R_G / R_PD divider: 2.9 × 100k / (100k + R_G) ≥ 1.65 V → R_G ≤ **75 kΩ**.
- Speed is not a limit: 1k × 630 pF = 0.63 µs against the 500 ms rule.
- **1k chosen:** peak 2.9 mA (< 8 mA), V_G = 2.9 × 100/101 = **2.87 V**, 1.4 V above the worst-case threshold.

**Pull-down R_PD (Q2 gate to GND)**, holds Q2 off while the pin floats (MCU reset, before init, MCU unpowered):
- Max, leakage must not lift the gate: (150 nA pin + 100 nA gate) × 100k = **25 mV**, far below V_GS(th)min 0.65 V.
- Min, must not steal the gate drive: R_PD ≥ 1k × 1.65 / (2.9 − 1.65) = **1.3 kΩ**.
- Power-up glitch through C_rss as the 12 V rail ramps: 100k × 50 pF × 12 V/1 ms = **60 mV**.
- **100k chosen:** wastes only 3.3 V / 101k = 33 µA when on.

**Output resistor 2K2 (R36): removed (2026-12, after the discussion with the SDC team).** The reasoning below is kept as the record of why it was there.
`AMS_OK` leaves the board on a cable. If that wire touches GND or the chassis,
nothing else limits the current through Q1. A resistor limits it at once (a
PTC would let amps through until it trips).
- Max, the SDC input must still see "high": with their worst-case 10k
  pull-down and LV sagging to 11 V, 11 × 10k / (10k + R) ≥ 8 V → R ≤ **3.7k**.
- Min, the resistor must survive a short: it takes the full LV voltage,
  P = V² / R. Keep it near half of the 0805's 125 mW: 12² / R ≤ 62.5 mW →
  R ≥ **2.3k** (1.15k at the full rating).
- **2K2 chosen:** short = 5.5 mA / 65 mW (94 mW at 14.4 V while charging).
  Normal = 9.8 V at a 10k pull-down, 11.7 V at 100k. 0603 (0.1 W) is too
  small for 94 mW.

### Interface to the SDC board

Values agreed with the SDC team (their input takes anything from 3 to 12 V):

| Item | Value |
|---|---|
| Signal | `AMS_OK`, one wire, for the driving SDC and the charging SDC |
| OK | High, LV supply level (12 V nominal; no series resistor since R36 was removed) |
| Fault | Low, 0 V |
| Their input | Pull-down to GND, 10k–100k, so a broken wire or a dead BMS reads 0 V = fault |
| Their threshold | ~6 V |
| Their input must tolerate | Up to 16 V (LV battery while charging). It feeds 5 V logic, so a divider or comparator in front |
| Their latch | Trips on `AMS_OK` going low |

All four failures give a fault on their side: BMS says fault, BMS dead or
reset, broken wire, short to GND. Their first design used "high = fault" with
a pull-up; that can't detect a short to GND (T 11.9), which is why the
polarity is high = OK.

**v2:** SDC readback input, heartbeat `AMS_OK`, external watchdog.

Sources (`Reference Docs/Master/AMS_OK Driver/`):
- onsemi AND9093, Using MOSFETs in Load Switch Applications: Fig. 3 is this circuit (P-channel switch, small NMOS level shift)
- TI SLVAES1A: a high-side N-channel MOSFET needs a bootstrap or charge pump
- AO3401A datasheet: V_GS max ±12 V, V_GS(th) −0.5 to −1.3 V
- AO3400A datasheet: V_GS(th) 0.65–1.45 V, C_iss 630 pF, C_rss 50 pF, I_GSS ±100 nA
- 2N7002 datasheets (Diodes Inc, Hongjiacheng): V_GS(th) up to 2.5 V, why it was replaced
- STM32G474 datasheet DS12288, Tables 54–55 (`Reference Docs/Master/STM32 MCU/`)
- UNI-ROYAL 0805W8F2201T5E 2.2 kΩ 125 mW: [LCSC C17520](https://www.lcsc.com/product-detail/C17520.html)
- FSG Rules 2026 v1.1, T 11.9 (`Reference Docs/Shared/FSUK Rules/`)

## Charger interface

The pack is charged with a Manzanita Micro PFC charger. The BMS stops it
through the charger's Reg Bus jack (`REG BUS`, top left of the front panel),
using the BLACK line (`Charger.SchDoc`): +5 V on BLACK = charger stops, near
0 V = charger runs.

<img src="docs/parts/manzanita-pfc-charger.jpg" width="520" alt="Manzanita Micro PFC charger: front panel with the REG BUS jack, dimensions in inches">

Front panel and dimensions (inches), from the Manzanita datasheet.

![Charger.SchDoc: CHG_EN through 330R to the PC817B LED, transistor pulls REGBUS_STOP, 10k pull-up to +5V_REGBUS](docs/sch/charger.png)

- **Fail-safe:** `CHG_EN` high = charger runs. `CHG_EN` low, MCU reset or BMS off = BLACK pulled to 5 V by the 10k = charger stops.
- **HV:** the charger is not isolated, so `+5V_REGBUS`, `GND_REGBUS` and `REGBUS_STOP` sit at mains + pack potential. Never tie `GND_REGBUS` to `GND`.
- **330R:** about 6 mA LED. The output needs 0.5 mA (5 V / 10k), PC817 CTR ≥ 50 %, so about 5× margin.
- **RJ12:** 1 `+5V_REGBUS`, 2 `REGBUS_STOP`, 4 `GND_REGBUS`. 3, 5, 6 unused.
- **Connector:** J3, CONNFLY DS1133-S60BPX (C77859), ordered online, see [J3](#j3-charger-reg-bus-ts-side).
- **Opto isolation (EV 1.2.1, max TS 403 V):** the PC817B is the TS/LV barrier. Test voltage 5000 Vrms > 1209 Vrms ✅, working voltage V_IORM 630 V peak > 403 V ✅, insulation 5×10¹⁰ Ω > 0.2 MΩ ✅. While charging the Reg Bus side also swings to the mains peak (230 V + 10 % ≈ 360 V peak), still < 630 V. A reinforced opto is not required.
- **PCB (EV 4.3.6, 300–600 V):** 3.0 mm clearance and 20 mm creepage, or 4.0 mm with conformal coating. No opto package gives 20 mm, so coat it or slot under it, like the transformer. Measured on the placed footprint: 7.1 mm copper to copper between the pad rows, so ≥ 4 mm passes.

This is the soft stop. The hard stop is the AMS opening the charging shutdown circuit (EV 7.2).

Sources: `Reference Docs/Master/Manzanita PFC-20 Charger/` (Owners Manual, Reg Bus Wiring), `Reference Docs/Master/Optocouplers/PC817 Datasheet.pdf`

## Power budget

Every part on every sheet, read from the schematics (all 9 sheets) and the
datasheets. **Worst case** = every load at its datasheet maximum at the same
time, every pull-up being pulled low. **Typical** = normal running (CAN about
half dominant, no faults).

### Power tree

![Power tree: LV 12 V, input protection, +12V, buck to ~6.9 V, 5 V LDO for +5V and 3.3 V LDO for +3V3, AMS_OK driver from +12V](docs/power/power-tree.svg)

The buck does the big drop efficiently; the two LDOs remove its ripple. That
matters most for the current sensor, whose output is ratiometric to its 5 V
supply. The buck output is **6.94 V**, not 5.3 V: the 5 V LDO (TLV761) has
its specs written for 1.5 V of headroom (VIN = VOUT + 1.5 V), and the buck
must stay above that with every tolerance at its worst, see
[Output voltage and tolerances](#output-voltage-and-tolerances).

Power-port names on every sheet: **`+12V`, `+5V`, `+3V3`** (`+5V_REGBUS` is the
charger's isolated 5 V and stays separate). `Power.SchDoc` must use these
exact names.

### +3V3 (LDO from the buck)

| Load | Sheet | Worst | Typical | Source |
|---|---|---|---|---|
| STM32G474 core, 170 MHz | MCU_STM32 | 34 mA | 30 mA | DS12288 Table 21, max at 85 °C, peripherals off |
| STM32 peripherals in use (2× FDCAN, SPI, ADC1/2, DMA, timers, GPIO) | MCU_STM32 | 11 mA | 9 mA | DS12288 Table 35 (µA/MHz × 170 MHz) |
| STM32 ADC analog | MCU_STM32 | 2 mA | 1 mA | estimate |
| CHG_EN opto LED (330R from a GPIO) | Charger | 6.5 mA | 6.5 mA | while charging is allowed |
| AMS_OK_MCU (1k + 100k) | AMS_SDC | 0.03 mA | 0.03 mA | 3.3 V / 101k |
| BQ79600 VIO | Stack_Interface | 0.5 mA | 0.2 mA | estimate, not in the datasheet |
| 2× TCAN1042 VIO | CAN | 0.6 mA | 0.2 mA | 300 µA max each |
| BQ79600 pull-ups: nCS, MOSI, MISO 10k, SCLK 10k pull-down, NFAULT and SPI_RDY 100k | Stack_Interface | 1.4 mA | 0.5 mA | 0.33 mA per 10k only while its line is low (SCLK: high) |
| CAN TXD/RXD pull-ups, 4× 10k | CAN | 1.3 mA | 0.7 mA | only while the line is low (dominant) |
| BAL_EN_N pull-up 10k | MCU_STM32 | 0.33 mA | 0 mA | only while the switch is on |
| NRST pull-up 10k, BOOT0 pull-down 10k | MCU_STM32 | 0.33 mA | 0 mA | NRST only during reset; BOOT0 sits low |
| Power LED LED4 (1.5k from +3V3) | Power | 0.97 mA | 0.97 mA | (3.3 V − 1.85 V) / 1.5k |
| **Total** | | **≈ 59 mA** | **≈ 49 mA** | |

LDO dissipation: (6.94 − 3.3) V × 58 mA ≈ **0.21 W** (0.23 W with the buck at
its 7.21 V maximum). Rate it **≥ 150 mA**.

### +5V (LDO from the buck)

| Load | Sheet | Worst | Typical | Source |
|---|---|---|---|---|
| 2× TCAN1042 VCC | CAN | 140 mA | 42 mA | 70 mA max each dominant at 60 Ω, 1.5 mA recessive; typical = half dominant (40 mA typ) |
| BQ79600 BAT/CVDD/INH | Stack_Interface | 14 mA | 4 mA | 4 mA ACTIVE + 10 mA while transmitting (BQ79600 datasheet) |
| LEM DHAB S/124 | Current_Sense | 20 mA | 15 mA | DHAB datasheet, both channels |
| Current-sense dividers (3× 12k + 18k) | Current_Sense | 0.5 mA | 0.4 mA | 5 V / 30k + 2 × 4.75 V / 30k |
| Power LED LED3 (3.3k from +5V) | Power | 0.95 mA | 0.95 mA | (5 V − 1.85 V) / 3.3k |
| **Total** | | **≈ 176 mA** | **≈ 62 mA** | |

LDO dissipation: (6.94 − 5) V × 175 mA ≈ **0.34 W** (0.39 W with the buck at
its 7.21 V maximum). Rate it **≥ 300 mA**, with
dropout ≤ 0.5 V at 175 mA. A CAN bus fault can push one transceiver to
110 mA; the TCAN1042's dominant time-out stops a stuck TXD from holding it
there.

### Buck (6.94 V out)

| | Worst | Typical |
|---|---|---|
| Output current: +5V LDO + +3V3 LDO + LED2 (1.1 mA) | 236 mA | 112 mA |
| Output power: 6.94 V × current | 1.64 W | 0.78 W |
| Input power at 85 % efficiency | 1.93 W | 0.91 W |

Rate the buck **≥ 0.5 A** output (2× margin), input range covering the LV
battery (12 V nominal, up to ~16 V while charging).

### +12V (LV input)

| Load | Sheet | Worst | Typical |
|---|---|---|---|
| Buck input: 1.93 W / 12 V (0.91 W typical) | Power | 161 mA | 76 mA |
| AMS_OK driver: Q1 gate divider 12 V / 20k | AMS_SDC | 0.6 mA | 0.6 mA |
| AMS_OK output into the SDC pull-down (12 V / 10k worst, 100k typical) | AMS_SDC | 1.2 mA | 0.12 mA |
| Power LED LED1 (10k from +12V) | Power | 1.0 mA | 1.0 mA |
| **Total from the LV supply** | | **≈ 164 mA, 2.0 W** | **≈ 78 mA, 0.9 W** |

At 11 V (low LV battery) the worst case rises to ≈ 178 mA.

**Not on our budget:** the 10k Reg Bus pull-up on `Charger.SchDoc` (0.5 mA)
is powered by the charger's own `+5V_REGBUS`, not by this board.

**Still to confirm on the bench:** buck efficiency at 6.94 V / 0.2 A, BQ79600
VIO current.

Sources: TCAN1042-Q1 datasheet (Supply Characteristics), BQ79600-Q1
datasheet (Supply currents), STM32G474 DS12288 Tables 21 and 35, LEM DHAB
S/124 datasheet v5 (Electrical data).

## LV input protection

Between the LV connector (`LV_IN`) and the protected `+12V` rail, on
`Power.SchDoc`. Everything after it (buck, bulk cap, AMS_OK driver on
`AMS_SDC.SchDoc`) is on `+12V`, so it's all behind the protection.

![LV input protection from Power.SchDoc: LV_IN, fuse 0452001.MRL, SS34 reverse-polarity diode, SMBJ16A TVS to GND, +12V](docs/power/input-protection.png)

### Parts

| Ref | Part | LCSC | Job | Key ratings |
|---|---|---|---|---|
| F1 | Littelfuse 0452001.MRL (Nano2 452, slow-blow) | C44669 | Opens on a short downstream | 1 A, 125 V DC, 50 A interrupt, 2410 SMD |
| D1 | SS34 Schottky (MDD) | C8678 | Reverse polarity: blocks if LV is connected backwards | 40 V, 3 A, 80 A surge, SMA |
| D2 | Littelfuse SMBJ16A TVS | C151254 | Clamps positive spikes (load dump, inductive kicks) | 16 V standoff, 17.8 V breakdown min, 26 V clamp at 23 A, 600 W, SMB |

### Why this order

`LV_IN → F1 → D1 → +12V`, with D2 from `+12V` to GND.

- **TVS after the diode, not before it.** A reversed battery would
  forward-bias a TVS placed before D1, short the input and blow the fuse.
  After D1, it's protected by the diode.
- **Fuse first:** it protects everything, including D1 and D2, from a short.
- **D2's cathode (band) is on `+12V`.** It's unidirectional, so orientation
  matters.

### Sizing

- **Fuse: slow-blow ~1 A.**
  - Worst-case load is 160 mA (see [+12V](#12v-lv-input)), so 1 A gives
    plenty of margin.
  - The hot-plug simulation shows 58.7 A of inrush for about 8 µs, which is
    roughly 58.7² × 8 µs / 3 ≈ 0.01 A²s.
  - A small fast fuse could nuisance-blow on that. A 1 A slow-blow needs far
    more to melt (LCSC lists 4.06 A²s melting I²t for the equivalent
    JDTfuse JFC2410-1100TS), so it only opens on a real fault.
  - DC rating (125 V) is well above our 16 V.
- **D1 SS34 instead of a P-MOSFET.**
  - At 160 mA it drops about 0.3–0.4 V and dissipates about 0.06 W.
  - Its 80 A surge rating covers the 58.7 A inrush.
  - A P-MOSFET would save the drop, but needs a gate zener and resistor;
    it's only worth it above an amp or two.
  - The drop moves the buck's turn-on from 8.0 V at `+12V` to about 8.4 V at
    the connector.
- **D2 SMBJ16A.**
  - 16 V standoff, so it doesn't conduct at 16 V while charging.
  - It clamps at 26 V, under the TPS62933F's 32 V absolute max.

### Simulation (hot-plug)

16 V switched onto about 1 m of harness (1 µH, 50 mΩ) in 1 µs. Files:
`sim/buck/buck_hotplug_tvs.cir`, `buck_hotplug_notvs.cir`,
`buck_hotplug_nobulk.cir`.

| Case | VIN peak | TVS current | Inrush peak |
|---|---|---|---|
| Our design (100 µF bulk + TVS) | **17.07 V** | 0 A (never reaches its 17.8 V breakdown) | 58.7 A |
| No TVS | 17.07 V | — | 58.7 A |
| **No bulk cap**, TVS fitted | **24.2 V** (clamped) | **17.0 A** | 48.3 A |

- **The 100 µF bulk cap does most of the damping:** its 0.3 Ω ESR damps the
  harness LC ringing, so VIN only overshoots by 1 V.
- **The TVS is the backstop** if the cap is missing or fails. It held VIN at
  24 V, under the buck's 32 V absolute max, and 17 A for a few µs is well
  within its 600 W rating.
- The TVS model is approximate, built from the datasheet's breakdown and
  clamp figures, not a vendor model.

### Power while charging

While the car is on the charger, the board is powered from **a separate
battery, just like the LV battery** (12 V nominal). It's the same voltage
range, so it goes into the same `LV_IN` input and through the same
protection. No change to the input stage.

Sources: Littelfuse 0452 series and SMBJ series ratings from LCSC listings
(C44669, C151254); SS34 ratings from LCSC C8678; SMBJ datasheet in
`Reference Docs/Master/Power/`. Simulation results from the files above.

## Buck converter: TPS62933F

12 V LV battery → **6.94 V**, feeding the `+5V` and `+3V3` LDOs (see
[Power tree](#power-tree)). Rated 1 A for a 233 mA worst-case load.

### Part

**TI TPS62933F** (`TPS62933FDRLR`, SOT-583, LCSC C5219272).

- 3.8–30 V input, 3 A synchronous buck.
- **FCCM:** forced continuous mode, which keeps switching at a fixed
  frequency even at light load. That keeps the ripple predictable for the LDOs.
- 500 kHz with the RT pin left open.
- 0.8 V reference.
- Not AEC-Q100. That's acceptable for v1.

Datasheet: `Reference Docs/Master/Power/` (SLUSEA4D).

### Why this buck

**Why a buck at all, and not just two LDOs from 12 V.** At the worst-case
load, two LDOs from 12 V would burn the whole voltage drop as heat:

| Supply | Calculation | Heat |
|---|---|---|
| `+5V` | (12 − 5) V × 175 mA | 1.2 W |
| `+3V3` | (12 − 3.3) V × 58 mA | 0.5 W |
| **Total at 12 V** | | **1.7 W** |
| **Total at 16 V** (charging) | | **2.7 W** |

That needs big packages and copper. With the buck to 6.94 V first, the LDOs
only drop 1.9–3.6 V, which is 0.55 W together, and the buck itself loses about
0.28 W at 85 % efficiency.

**The options.** The main alternative was the **TI LMR51430**, which is what
the LSU BMS motherboard uses (see `FSAE_LSU_BMS/MotherBoard`). We also
considered the other members of our part's family.

| | **TPS62933F** (chosen) | LMR51430XF (FPWM, 500 kHz) | TPS62932 / TPS62933 |
|---|---|---|---|
| Input range (abs max) | 3.8–30 V (32 V) | **4.5–36 V (38 V)** | 3.8–30 V (32 V) |
| Output current | 3 A | 3 A | 2 A / 3 A |
| Light-load mode | **FCCM, fixed frequency** | **FPWM, fixed frequency** | PFM: frequency drops at light load |
| Switching frequency | **200 kHz–2.2 MHz, set by RT** | 500 kHz fixed | 200 kHz–2.2 MHz |
| Soft start | **Set by C_SS** (33 nF ≈ 5 ms) | Fixed internal, 3.2–5.4 ms | Set by C_SS |
| MOSFETs (high / low side) | **76 / 32 mΩ** | 120 / 70 mΩ | 76 / 32 mΩ |
| FB reference | 0.8 V ±1.5 % (0–85 °C) | 0.6 V ±1.5 % | 0.8 V ±1.5 % |
| Package | SOT-583, 1.6 × 2.1 mm, 0.5 mm pitch | **SOT-23-6, easier to hand solder** | SOT-583 |
| Simulation model | TI PSpice model, run in LTspice ([Simulation](#simulation-ltspice)) | not checked | not checked |

**Why the TPS62933F.**

- **Fixed frequency at our load.** Our load is only 0.1–0.23 A. At that load
  the PFM parts (TPS62932/33) switch in bursts, at a frequency that moves with
  the load. FCCM keeps switching at a steady 500 kHz, which TI says "maintains
  lower output ripple during all load conditions", and the ripple stays at one
  known frequency.
  - The LMR51430's FPWM version does this too, so this rules out the PFM
    parts, not the LMR.
- **Adjustable soft start and frequency.** C_SS sets the start-up ramp, and RT
  can move the frequency later (for example away from a noise problem
  measured on the bench) without changing the part. The LMR51430 has neither.
- **Lower switch resistance.** 76 / 32 mΩ against 120 / 70 mΩ. At 0.23 A this
  is a small saving; it matters more if the buck rail ever carries more load.
- **We have a working design and a verified simulation.** WEBENCH generated the
  design, and the TI model runs in LTspice with results that match the
  datasheet.
- **Stock:** LCSC C5219272, 1131 pcs on 2026-10-21.

**What we gave up.**

- **Input headroom:** 30 V maximum operating (32 V absolute) against the
  LMR51430's 36 V (38 V). The SMBJ16A TVS clamps at 26 V, under 32 V, so the
  input stage must keep that TVS. The LMR51430 would have had about 12 V more
  margin.
- **Package:** SOT-583 has a 0.5 mm pitch, which needs care when hand
  soldering; SOT-23-6 is easier.
- **Not automotive:** not AEC-Q100. The LMR51430 isn't either.

Sources: TPS6293x datasheet SLUSEA4D (Features, Electrical Characteristics),
LMR51430 datasheet SLUSEF4A (Features, Device Comparison, Absolute Maximum
Ratings, Electrical Characteristics), both in `Reference Docs/Master/Power/`.
Load currents from [Power budget](#power-budget).

### Design

![Buck schematic from Power.SchDoc: +12V in, input caps, EN divider, TPS62933F, bootstrap, soft start, 8.2 uH inductor, feedback divider with Cff, output cap, +6V5 out](docs/power/buck-schematic.png)

`Power.SchDoc`. RT is left open (500 kHz). The LTspice copy of this circuit is
in [Simulation](#simulation-ltspice).

Made in TI WEBENCH for 9–16 V in → 6 V at 1 A, then raised to 6.94 V by changing R_FBT (see the BOM table). The design files are in
`Reference Docs/Master/Power/WEBENCH TPS62933F (9-16V to 6V 1A)/`. We kept the
WEBENCH values except where a part wasn't on LCSC or a better one was. The
final list is `LCSC BOM.csv` in that folder.

> **Note: the inductor and output capacitor values come from WEBENCH, not
> from my own analysis.** The design works (the simulations below pass), but
> I don't fully understand yet why those values were chosen. Following
> feedback, I need to read **chapters 2 and 3** of *Fundamentals of Power
> Electronics* (Robert W. Erickson and Dragan Maksimović, 2nd edition):
> steady-state converter analysis (inductor volt-second and capacitor
> charge balance, ripple), and steady-state equivalent circuits, losses and
> efficiency. Then check the L and C_out values against that analysis.

| Ref | Value | Part (LCSC) | Why |
|---|---|---|---|
| U1 | TPS62933F | TPS62933FDRLR (C5219272) | |
| C_bulk | 100 µF 35 V electrolytic | EEEFT1V101AP (C128464) | damps the ringing of the harness inductance with the ceramics at power-on (added) |
| C_in1, C_in2 | 10 µF 50 V X5R 1206 | CL31A106KBHNNNE (C13585) | input ripple current; 50 V because ceramics lose capacitance with DC voltage |
| C_inx | 100 nF 50 V 0402 | CL05B104KB54PNC (C307331) | high-frequency decoupling right at VIN |
| C_boot | 100 nF | CL05B104KO5NNNC (C1525) | bootstrap supply for the high-side gate drive |
| C_ss | 33 nF | FCC0402B333K500AT (C7419416) | soft start, ~4–5 ms ramp |
| L1 | 8.2 µH, 83 mΩ max, Isat 2.74 A | APV ANR5040T8R2M (C7427138) | WEBENCH's NIC part isn't on LCSC; ripple ≈ 0.8 A p-p, peak 1.46 A at 1 A load |
| C_out | 2× 47 µF 16 V X5R 1210 | CL32A476KOJNNNE (C2932477) | output ripple; the second one stops the loop oscillating at 9 V input (see [More simulations](#more-simulations-load-step-and-input-range)) |
| C_ff | 6.8 pF C0G | CL05C6R8CB5NNNC (C318598) | feed-forward across R_FBT: more phase margin, smaller dip on a load step |
| R_FBT / R_FBB | 76.8k / 10k, 1 % | C26987 (0402WGF7682TCE) / C25744 | Vout = 0.8 × (1 + 76.8k/10k) = **6.94 V**. History: 64.9k (5.99 V, WEBENCH) → 71.5k (6.52 V) → 76.8k, so the 5 V LDO keeps 1.5 V of headroom with all tolerances at their worst, see below |
| R_ENT / R_ENB | 511k / 86.6k | C64042 / C19709 | UVLO: on at 8.0 V, off at 7.0 V |


### Output voltage and tolerances

The 5 V LDO's specs (accuracy, PSRR, line regulation) are given at
**VIN = VOUT + 1.5 V** (TLV761 datasheet, Electrical Characteristics). The buck
has to stay above that even when every tolerance is at its worst.

**What the buck has to deliver:**

| | Value | Source |
|---|---|---|
| Highest 5 V LDO output | 5.0875 V (+1.75 % over temperature) | TLV761, Electrical Characteristics |
| Plus 1.5 V of headroom | **≥ 6.59 V at the LDO input** | |

**How low the buck can go:**

| Tolerance | Effect on Vout |
|---|---|
| FB reference 784–816 mV (T_J −40 to 150 °C; 788–812 mV at 0–85 °C) | ±2 % |
| R_FBT and R_FBB 1 %, worst direction (R_FBT −1 %, R_FBB +1 %) | −1.75 % / +1.78 % |
| **Together** | **0.963 to 1.038 × nominal** |

| R_FBT (R_FBB = 10k) | Nominal | Worst low | Worst high | Headroom at worst low |
|---|---|---|---|---|
| 71.5k (before) | 6.52 V | 6.28 V | 6.77 V | 1.19 V ❌ |
| 75.0k | 6.80 V | 6.55 V | 7.06 V | 1.46 V ❌ |
| **76.8k (chosen)** | **6.94 V** | **6.69 V** | **7.21 V** | **1.60 V ✅** |

- The output ripple (about 15 mV) and load steps at our ~0.2 A load stay
  inside the 0.1 V left over.
- With 0.1 % resistors, 75k (6.80 V) would also pass. 1 % parts and 76.8k
  are cheaper and do the same job.
- **Cost of the higher voltage:** 0.39 W in the 5 V LDO at the 7.21 V maximum
  (about +37 °C), 0.23 W in the 3.3 V LDO; +12 V worst case goes from 151 to
  160 mA.
- **Low input:** the buck needs more input to regulate. At 9 V it runs at
  77 % duty (was 72 %). With 98 % maximum duty and the 140 ns minimum
  off-time at 500 kHz it stops regulating at about 7.5 V input, which is a
  flat 12 V battery.
- The net is still named `+6V94` on `Power.SchDoc`.

**UVLO.** The buck only starts once the battery is above 8 V and stops below
7 V. This stops it running from a flat or sagging LV battery. WEBENCH's
1.18M / 169k gave about 8.8 V on and 6.9 V off.

**Ripple target ≤ 30 mV.** The LDO after the buck rejects about 40 dB (100×) at
500 kHz. Half an ADC LSB is about 0.4 mV, and 0.4 mV × 100 = 40 mV, so 30 mV
leaves margin.

### Simulation (LTspice)

Files are in [`sim/buck/`](sim/buck/):

| File | What |
|---|---|
| `buck_startup.asc` | the schematic, with the same values as the BOM table above |
| `TPS62933F_LTspice.lib` | TI's model, patched so it runs in LTspice |
| `TPS62933F.asy` | symbol for the model |
| `buck_startup.log` | results (`.meas` lines at the end) |
| `charts/` | plots of the run: `index.html` shows all of them, `make_charts.py` regenerates them |
| `buck_startup_schematic.svg` | the image below, drawn from `buck_startup.asc` by `asc2svg.py` (`python asc2svg.py buck_startup.asc buck_startup_schematic.svg`) |

![LTspice schematic: battery and harness (Lh, Rh), input caps, UVLO divider, TPS62933F, bootstrap, L1, output caps, feedback with Cff, 6 ohm load](sim/buck/buck_startup_schematic.svg)

**Model.** TI's `TPS62933F_TRANS` PSpice transient model (SLUM859,
`Reference Docs/Master/Power/TPS62933F PSpice Model (SLUM859)/`). It models soft
start, UVLO/EN, FCCM, current-mode control, the bootstrap, and over-current
and over/under-voltage protection. It does **not** model quiescent current or
temperature.

**Patches to run it in LTspice.** As shipped, the model stalls in LTspice: the
time step collapses to femtoseconds at the switching edges. Four numerical
changes fix it, and the circuit stays the same:

1. Clamp diodes inside the latches: emission coefficient N 0.01 → 1. LTspice's
   own troubleshooting guide lists near-vertical diodes as a convergence killer.
2. "Ideal" diodes: N 0.001 → 0.1.
3. 2 ps logic delays → 2 ns. One switching cycle is 2000 ns.
4. PSpice `VSWITCH` switches → LTspice `SW` switches, with the same on/off
   resistance and the same smooth on/off transition (`Vh` negative).

Solver settings: `.options reltol=0.005 trtol=7 method=gear`. A 9 ms run takes
about 6 minutes.

**What's simulated.**

- The battery ramps 0 → 12 V in 1 ms.
- A **harness model** between the battery and the board: `Lh` 1 µH + `Rh` 50 mΩ,
  about 1 m of wire. It is **not on the PCB**; it's there because the wire
  inductance can ring with the input caps at power-on.
- Ceramics at their capacitance under DC voltage (estimates):
  - C_in: 2 × 10 µF → 12 µF at 12 V.
  - C_out: 2 × 47 µF → 52 µF at 6.94 V (1.5 mΩ, two ESRs in parallel).
- 1 A load (6.94 Ω).
- L1 at its maximum DCR.

**Results: start-up at 12 V, 1 A load** (buck at 6.94 V with 2× 47 µF.
Earlier runs are kept in `sim/buck/results/`: `buck_startup_6V0.log`,
`buck_startup_6V5.log` and `buck_startup_6V94_1cout.log`.)

| Check | Target | Result |
|---|---|---|
| Turn-on voltage (UVLO) | 8.0 V | **8.06 V** |
| Rise to 90 % (6.25 V) after turn-on | smooth, ~5 ms | **3.86 ms**, no overshoot |
| Output peak | no overshoot | **6.954 V** (+0.14 %) |
| Output (steady state) | 6.94 V | **6.945 V** |
| Output ripple | ≤ 30 mV p-p | **6.3 mV p-p** (13.3 mV with one 47 µF) |
| Inductor ripple | ~0.71 A p-p (calculated) | **0.75 A p-p** |
| Inductor peak | < 2.74 A (Isat) | **2.17 A**, during start-up (21 % margin) |
| Efficiency | | 97.8 %, which is **too high**: see below |

![Start-up overview: VIN, VOUT, SS and EN over 9 ms](sim/buck/charts/01_startup_overview.svg)

![Output voltage: start-up ramp and steady-state ripple](sim/buck/charts/02_output_voltage.svg)

![Inductor current: start-up peak and steady-state ripple](sim/buck/charts/03_inductor_current.svg)

![Switch node at ~500 kHz with VOUT](sim/buck/charts/04_switch_node.svg)

![Input stage: VIN and input current through the harness](sim/buck/charts/06_input_stage.svg)

More charts (power and efficiency, control signals, a start-up close-up, and a
summary dashboard) are in [`sim/buck/charts/`](sim/buck/charts/).

**Limits of this result.**

- **Efficiency:** the model has no quiescent current and simplified switching
  losses. Use the datasheet curve (about 90 % at 1 A) for the power budget.
- **The model is patched.** The behaviour matches the datasheet (UVLO
  threshold, soft-start time, ripple), but it hasn't been checked against TI's
  original model in PSpice.
- **Estimated values:** the cap values under DC voltage and the harness values
  are estimates, not measured.
- **Load:** 1 A is four times our worst-case load (233 mA), so the real ripple
  and stress are lower.

### More simulations: load step and input range

All runs below use the board as built: **6.94 V output (R_FBT 76.8k) and
2× 47 µF** on the output (52 µF effective, 1.5 mΩ), 1 A load (6.94 Ω).
Netlists in `sim/buck/`: `buck_loadstep.cir`, `buck_vin9_2cout.cir`,
`buck_vin11.cir`, `buck_vin16.cir`, and `buck_vin9.cir` (one 47 µF, kept for
comparison). Each log has the measurements at the end. The 6.52 V results
are kept in `sim/buck/results/*_6V5.log`. Hot-plug results are in
[LV input protection](#lv-input-protection).

**Load step, 12 V in:** 0.1 A → 1 A at 6 ms, back to 0.1 A at 7 ms.

| Check | Result | |
|---|---|---|
| Dip when the load jumps to 1 A | 126 mV (1.8 %) | ✅ |
| Overshoot when it drops back | 106 mV (1.5 %) | ✅ |
| Settles to | 6.945 V | ✅ |

With one 47 µF at 6.52 V the dip was 176 mV and the overshoot 144 mV.

**Input range, 1 A load:**

| Input | Output C | Output | Output ripple | Inductor ripple (calc.) | Inductor peak | |
|---|---|---|---|---|---|---|
| 16 V | 2× 47 µF | 6.945 V | 7.3 mV | 1.00 A (0.96 A) | 2.09 A | ✅ |
| 11 V | 2× 47 µF | 6.945 V | 6.1 mV | 0.66 A (0.63 A) | 2.12 A | ✅ |
| **9 V** | **2× 47 µF** | 6.945 V | **4.9 mV** | **0.40 A** (0.39 A) | 2.22 A | ✅ |
| 9 V | 1× 47 µF | 6.945 V | **208 mV** | **1.92 A** (0.39 A) | 2.13 A | ❌ loop oscillates |

Calculated inductor ripple: ΔI = (V_in − V_out) · V_out / (V_in · L · f),
with L = 8.2 µH and f = 500 kHz. The inductor peak is the highest current
in the run, which is during start-up, while the output caps charge. The
highest is 2.22 A against the inductor's 2.74 A saturation current (19 %
margin).

**Why the second 47 µF.**
- With one 47 µF the control loop oscillates at 9 V input. The on-time swings
  between about 0.9 and 2.9 µs over roughly 10 switching cycles, instead of
  a steady value.
- It shows up only at low input, which means high duty cycle (77 % at 9 V and
  6.94 V). With one 47 µF (about 26 µF left after DC bias) the loop runs out
  of phase margin there. The original 6.0 V WEBENCH design did the same, so
  it isn't caused by raising the output.
- With 2× 47 µF the inductor ripple matches the hand calculation (steady
  switching) at every input.
- **The second 47 µF is on `Power.SchDoc`** (CL32A476KOJNNNE, C2932477). This
  comes from the patched TI model, not hardware, so confirm on the bench:
  drop the input to 9 V and watch SW and the output on a scope.

Also open: the UVLO lets the buck run down to 7 V input, but a 12 V LV
battery is flat long before that. Raising the UVLO to switch off around 10 V
is a two-resistor change if the bench shows trouble at low input.

## LDOs (+5V, +3V3)

Two LDOs take the buck's 6.94 V down to `+5V` and `+3V3` and clean off the buck's
ripple. **Chosen: TI TLV761.** We use the **5 V version, TI TLV76150DCYR**,
for `+5V` and the **3.3 V version, TI TLV76133DCYR**, for `+3V3`.

| Rail | Part | Output | Current rating | Our load | Package | LCSC |
|---|---|---|---|---|---|---|
| `+5V` | TLV76150DCYR | fixed 5.0 V | 1 A | 175 mA | SOT-223 | C5845194 |
| `+3V3` | TLV76133DCYR | fixed 3.3 V | 1 A | 58 mA | SOT-223 | C7527500 |

![LDOs from Power.SchDoc: TLV76133DCYR from +6V5 to +3V3 and TLV76150DCYR from +6V5 to +5V, each with 2.2 uF on IN and OUT; OUT pin 2 tied to the tab (pin 4)](docs/power/ldos.png)

On `Power.SchDoc`: each LDO takes `+6V5` on IN (pin 3) and has its OUT pin 2 tied to
the tab (pin 4). C_IN and C_OUT are both 2.2 µF 25 V X7R 0805 (CL21B225KAFNNNE, C19110),
per the datasheet's 2.2 µF nominal C_OUT and 1 µF nominal C_IN.

### Capacitor check (TLV761 datasheet, Recommended Operating Conditions and 7.1)

| Requirement | Datasheet | Ours |
|---|---|---|
| C_OUT | 1–220 µF, 2.2 µF nominal, ≥ 0.47 µF effective | 2.2 µF, ~1.1 µF effective at the 50 % DC-bias loss the datasheet assumes (7.1.1) |
| Total C on the rail (counts as C_OUT) | ≤ 220 µF | `+5V` ≈ 12 µF (2.2 µF + 2× CAN 4.7 µF + 100 nF + 47 nF); `+3V3` ≈ 10 µF (2.2 µF + MCU decoupling + CAN VIO) |
| C_OUT ESR | 2–500 mΩ, ceramic | X7R MLCC |
| C_IN | Not needed for stability; 1 µF nominal, ≥ 0.47 µF effective recommended, no maximum | 2.2 µF, plus the buck's 2× 47 µF on the same node |

The 1 µF C_IN in the datasheet's Figure 7-2 is the typical value, not a
limit. The input cap is outside the regulation loop, so a larger one can't
cause oscillation; it lowers the source impedance, which helps transients
and high-frequency PSRR (7.1.2). Using 2.2 µF on both sides keeps one part
number.

- **Layout (7.4):** caps at the pins, C_OUT ground straight to the LDO GND
  pin, input and output grounds joined at the GND pin.
- **Reverse current (7.1.3):** V_OUT must not exceed V_IN + 0.3 V. With
  ~98 µF on the input and ~12 µF on each output, the input falls slower at
  power-off. Don't back-feed `+3V3` or `+5V` from outside while the board
  is off (ST-LINK only senses VTref, so it's fine).

### Reading the output voltage from the part number

The datasheet never prints "TLV76133 = 3.3 V" in one line. The voltage is
coded into the part number, and the code is explained in a separate table.
Page numbers below are for the TLV761 datasheet, revision D (English
SBVS349D and Chinese ZHCSKS3D, both in `Reference Docs/Master/LDO/`):

- **Page 19, section 8.1.1, Table 8-1 "Available Options"** (device
  nomenclature). The format is `TLV761 abxxxy`: "ab is the nominal output
  voltage… use 33 for 3.3V". So `TLV761·33·DCY·R` breaks down as:

  | Field | Value | Meaning |
  |---|---|---|
  | `ab` | 33 | 3.3 V |
  | `xxx` | DCY | SOT-223 package |
  | `y` | R | reel |

  The same rule gives `50` = 5.0 V, so the 5 V part is **TLV76150DCYR**.
- **Page 21, Package Option Addendum:** `TLV76133DCYR`, SOT-223 (DCY),
  Active / Production, marking "76133C". `TLV76150DCYR` is listed on the same
  page, also active.
- **Page 16, design example:** "the 3.3-V, fixed-version TLV76133 is selected
  and is powered by a standard 12-V input". That's the datasheet naming it as
  3.3 V in words.

Page 1 only says "fixed output, 0.8 V to 13 V in 100 mV steps", because it
describes the whole family. That's why it's easy to miss.

### What we were looking for

| Requirement | Value | Why |
|---|---|---|
| Input max | **≥ 16 V** | 6.94 V in normally, but a buck with a shorted high-side switch puts 12–16 V on the LDO. It must survive and keep regulating so nothing downstream sees it. |
| Output | **fixed 5.0 V / 3.3 V** | No external divider, so no resistor tolerance added on top. |
| Accuracy | **±1–2 % over temperature** | The current sensor's output is ratiometric to 5 V. |
| Dropout | **< 0.5 V at 175 mA** (5 V rail) | The buck was 6 V when we searched (1 V of headroom); it's now 6.94 V. |
| Current | ≥ 800 mA rating | Worst-case loads are 175 mA (`+5V`) and 58 mA (`+3V3`). |
| PSRR at 500 kHz | **≥ 30 dB** | Knocks the buck's 13 mV ripple below half an ADC step (0.4 mV); see [PSRR](#psrr-how-much-buck-ripple-gets-through). |
| Package | **SOT-223 or similar leaded** | Hand soldered; no WSON/QFN. |

### Candidates

All datasheets are in `Reference Docs/Master/LDO/`.

| Part | Input (operating) | Fixed 5 V and 3.3 V | Current | Accuracy over temp | PSRR, highest frequency given | Package | Result |
|---|---|---|---|---|---|---|---|
| **TI TLV761** | 2.5–18 V | yes | 1 A | **±1.75 %** | **40 dB @ 1 MHz** | **SOT-223** | **chosen** |
| TI TLV767 / TLV767-Q1 | 2.5–16 V | yes | 1 A | ±1 % | 46 dB @ 1 MHz | WSON / HVSSOP | ✗ package not hand-solderable |
| ST LDL1117 | 2.6–18 V | yes | 1.2 A | ±3 % | ~44 dB @ 100 kHz (curve stops there, ~30 dB @ 500 kHz extrapolated) | SOT-223 | ✗ accuracy, no margin on PSRR |
| Microchip MIC39100 | 2.25–16 V | yes | 1 A | ±2 % | curves only, not readable at 500 kHz | SOT-223 | ✗ PSRR unknown, ~4× the price |
| MaxLinear SPX3819 | 2.5–16 V | yes | 500 mA | ±2 % | "70 dB", frequency not stated | SOT-23-5 | ✗ PSRR unknown, below 800 mA |
| TI LP38692 | 2.7–10 V | yes | 1 A | ±5 % | 50 dB @ 100 kHz | SOT-223 | ✗ accuracy |
| TI LM1117 | up to 15 V | yes | 800 mA | ±1–2 % | low | SOT-223 | ✗ dropout 1.2 V |
| Diodes ZLDO1117Q | 2.7–18 V | yes | 1 A | ±2 % | low | SOT-223 | ✗ dropout up to 1.2 V |
| Diodes AP7361C | 2.2–6.0 V | 3.3 V only | 1 A | ±1 % | dips to 20–25 dB near 300–500 kHz | SOT-223 | ✗ 6 V max, no fixed 5 V |
| Diodes AP2114 | up to 6.0 V | 3.3 V only | 1 A | ±1.5 % | 68 dB @ 1 kHz | SOT-223 | ✗ 6 V max |
| CJ CJ6109 | 1.6–6.0 V | up to 5 V | 1 A | ±2 % | 70 dB @ 10 kHz | SOT-223 | ✗ 6 V max |
| Ricoh RP131x | 1.6–6.5 V | — | 1 A | ±1 % | 70 dB @ 1 kHz | SOT-89-5, DFN | ✗ 6.5 V max |
| Runic RS3215 | 2.7–6.5 V | 3.3 V only | 500 mA | ±0.75 % | 75 dB @ 100 Hz | SOT-23-5 | ✗ 6.5 V max |
| TI LP5912-EP | 1.6–6.5 V | — | 500 mA | — | 75 dB @ 1 kHz | WSON | ✗ 6.5 V max, package |
| Richtek RTQ2539A | 1.1–6.5 V | — | 3 A | ±1 % | 40 dB @ 500 kHz | WQFN | ✗ 6.5 V max, package |
| TI TPS7A88 (dual) | 1.4–6.5 V | adjustable only | 2 × 1 A | ±1 % | 40 dB @ 1 MHz | WQFN | ✗ 6.5 V max, adjustable, package |

**The input limit eliminated most of them.** Any part rated for 6.0–6.5 V
would run over its limit from our 6.94 V and die if the buck fails. That alone
removes AP7361C, AP2114, CJ6109, RP131x, RS3215, LP5912, RTQ2539A and TPS7A88,
even the ones with good PSRR. The old x1117 regulators (LM1117, ZLDO1117Q)
take 15–18 V but need about 1.2 V of dropout, more than the 1 V we have.

### Why the TLV761

- **18 V input:** survives a shorted buck and keeps both rails regulated.
- **Fixed 5.0 V and 3.3 V:** no external resistors.
- **±1.75 % over temperature, line and load:** the best of the SOT-223 parts.
- **Dropout:** 0.9 V typical / 1.6 V max at 1 A. It's a CMOS pass transistor,
  so dropout scales with current: about 0.16 V typical / 0.28 V max at our
  175 mA. That's well inside 1 V.
- **PSRR:** 60 dB at 1 kHz and 40 dB at 1 MHz, so roughly 43–46 dB at
  500 kHz. That's about 13 dB above the 30 dB we need. It's the only
  hand-solderable part that publishes a high-frequency PSRR figure.
- **SOT-223** with the standard x1117 pinout: 1 GND, 2 OUT (and tab), 3 IN.
- **1 A, 95.4 °C/W:** 0.34 W (5 V rail) gives about +32 °C (+37 °C at the buck's 7.21 V maximum); 0.21 W (3.3 V rail) about +20 °C.
- **Stable with a 1 µF ceramic output capacitor** (1–220 µF allowed).

**Caveats:**
- **Headroom on the 5 V rail (resolved).** The datasheet's Electrical
  Characteristics are specified at **VIN = VOUT + 1.5 V**, which is 6.5 V for
  the 5 V part. With the buck at 6.0 V it would have had only 1.0 V.
  - It would still regulate (dropout is at most 0.28 V at 175 mA).
  - But accuracy, line regulation and PSRR are only characterised at 1.5 V
    of headroom, and PSRR drops as headroom shrinks (figure 5-18).
  - **So the buck was raised**, first to 6.52 V (R_FBT 64.9k → 71.5k), then to
    **6.94 V** (76.8k) once the buck's reference and resistor tolerances were
    counted: 6.52 V could drop to 6.28 V, only 1.19 V above the LDO's highest
    output. At 6.94 V the worst case is 6.69 V, 1.6 V of headroom (see
    [Output voltage and tolerances](#output-voltage-and-tolerances)). Every
    spec now applies as written, at a cost of 0.34 W in the 5 V LDO and 0.21 W in
    the 3.3 V LDO.
- **Foldback current limit.** With the output shorted, the TLV761 limits to
  150 mA min / 250 mA typ / 350 mA max, rising back towards 1.1 A as the
  output recovers.
  - A load drawing more than about 150 mA while the rail is still low at
    power-up could hold it down.
  - Ours doesn't: the 175 mA worst case needs both CAN buses active, which
    needs the MCU running.
  - Check the 5 V rail's power-up on the bench.
- **The PSRR curves in the datasheet are at 1.8 V out from 3.3 V in.**
- **Not AEC-Q100.** None of the SOT-223 candidates are.
- **Verify on the bench:** scope `+5V` and `+3V3`, AC coupled with the 20 MHz
  limit on; the ripple must be under 0.4 mV.

Sources: TLV761 datasheet SBVS349D (Recommended Operating Conditions,
Electrical Characteristics, Thermal Information, Pin Functions); the other
datasheets in `Reference Docs/Master/LDO/`; TPS7A88 figures from the
[TI product page](https://www.ti.com/product/TPS7A88). Stock from LCSC,
2026-10-23.

### PSRR: how much buck ripple gets through

PSRR (power supply rejection ratio) is how well the LDO stops ripple on its
input from reaching its output:

```
PSRR (dB) = 20 × log10( V_ripple,in / V_ripple,out )
V_ripple,out = V_ripple,in / 10^(PSRR / 20)
```

**Higher is better.** PSRR is the ratio of input to output ripple, so a bigger
ratio means less ripple out. Every 20 dB divides the ripple by 10 more.

| PSRR | Ripple divided by | Our 13 mV of buck ripple becomes |
|---|---|---|
| 20 dB | 10 | 1.3 mV |
| 40 dB | 100 | 130 µV |
| 48 dB | 251 | 52 µV |
| 60 dB | 1000 | 13 µV |

**What we need.** The 12-bit ADC at 3.3 V has a step of 0.8 mV, so half a
step is 0.4 mV. We need 13 mV / 0.4 mV ≈ 32×, which is 20 × log10(32) =
**30 dB minimum at 500 kHz**.

**Why PSRR depends on frequency.** An LDO is a feedback loop: it compares its
output with an internal reference and drives the pass transistor to cancel
any error. Ripple that leaks through the transistor is reduced by the loop
gain T:

```
V_out ≈ V_leak / (1 + T(f))        T(f) = T0 / (1 + f / f_p)
```

- **Low frequency:** T is large (around 70 dB), so the loop removes almost
  all the ripple.
- **Above the error amplifier's pole f_p:** T falls 20 dB per decade, and the
  PSRR falls with it.
- **Around the loop bandwidth** (about 1 MHz for small LDOs): T ≈ 1, and the
  loop barely helps.

At high frequency the **output capacitor** takes over. The pass transistor
looks like a high impedance, and C_out shunts the ripple to ground, so
Z_Cout = 1 / (2π·f·C_out) falls as frequency rises. For 1 µF:

| f | Z_Cout |
|---|---|
| 1 kHz | 159 Ω |
| 100 kHz | 1.6 Ω |
| 500 kHz | 0.32 Ω |

A real PSRR curve is the two added together: it falls as the loop gain drops,
then levels off as the capacitor takes over. The TLV767, for example, gives
70 dB at 1 kHz, 53 dB at 100 kHz and 46 dB at 1 MHz.

**How to read it on a datasheet.** Use the "PSRR vs Frequency" graph at
**500 kHz** (our buck's switching frequency), at a load and input-to-output
headroom close to ours. The headline number on page 1 is usually at 1 kHz
and overstates what we'll get. A bigger C_out generally improves
high-frequency PSRR; datasheets often show this as a "PSRR vs C_OUT" graph.

Video: [LDO basics: Power Supply Rejection Ratio (PSRR)](https://www.youtube.com/watch?v=-9mHFbweOb8) (Texas Instruments)

Sources: TLV767 datasheet SLVSE84D (PSRR figures). The loop-gain model is
the standard single-pole simplification, not taken from a specific
datasheet.

## Power indicator LEDs

Dashed box "Power indicators" on `Power.SchDoc`: one red LED per rail, each
with a series resistor to GND, set for about 1 mA.

| Rail | Resistor | LED | Current | Resistor part (LCSC) |
|---|---|---|---|---|
| +12V | R39 10k | LED1 | ~1.0 mA | FRC0402F1002TS (C2906861) |
| +6V94 | R40 4.7k | LED2 | ~1.1 mA | 0402WGF4701TCE (C25900) |
| +5V | R41 3.3k | LED3 | ~0.95 mA | 0402WGF3301TCE (C25890) |
| +3V3 | R42 1.5k | LED4 | ~0.97 mA | 0402WGF1501TCE (C25867) |

LED1 to LED4: Hubei KENTO KT-0603R, 0603, red 645 nm, LCSC C2286 (JLCPCB
basic part). Max 25 mA, so 1 mA is well inside the rating.

**Why red:** Vf is about 1.85 V at 1 mA (KT-0603R datasheet, Forward Current
vs Forward Voltage curve), so it still has headroom on `+3V3`. The 525 nm
green types have Vf of about 3.1 V, too close to 3.3 V to light reliably.

Current = (V_rail − 1.85 V) / R. The LED loads are included in the
[Power budget](#power-budget).

## Connectors

**One main LV connector (J1)** carries everything LV that leaves the board.
The only other LV connector is the **SWD debug header (J4)**. Two more are
forced by the rules:

- **EV 4.3.5:** "TS and LVS circuits must be physically segregated such that
  they are not running through the same conduit or connector, except for
  interlock circuit connections."
- So the **daisy chain to the modules (J2)** and the **charger Reg Bus (J3)**
  can't go in J1:
  - **Daisy chain:** it comes from the TS side of the isolation transformer
    and runs to modules at TS potential. That's the conservative reading;
    worth confirming with the ESA together with the transformer question.
  - **Reg Bus:** the charger's ground is pack negative.

J1–J3 are **right-angle**: the cable plugs in parallel to the PCB. J4 is only for debugging, so it's a normal vertical header.

| Ref | Connector | Pins | Side | Contents |
|---|---|---|---|---|
| J1 | Molex Micro-Fit 3.0, 2×8, right-angle | 16 (all used, 7 GND) | LV | LV power, CAN1, CAN2, AMS_OK, current sensor |
| J2 | Molex Micro-Fit 3.0, 2-pin, right-angle | 2 | TS | Daisy chain to the BMS-Modules (COMH) |
| J3 | CONNFLY DS1133-S60BPX RJ12 6P6C, right-angle | 6 (3 used) | TS | Charger Reg Bus |
| J4 | 2×5 1.27 mm boxed header, vertical | 10 | LV | SWD debug (ST-LINK) |

![Connectors.SchDoc: J1 (2x8), J2 (2-pin), J3 (RJ12) and J4 (SWD) with their ports](docs/sch/connectors.png)

### Why Molex Micro-Fit 3.0

| | **Micro-Fit 3.0** (chosen) | TE Deutsch DTM | Molex MX150 (sealed) | JST PH/XH-type |
|---|---|---|---|---|
| Right-angle 16-pin header | 430451600, LCSC C277731, $1.53 | DTM13-12PA-Rxxx, C17510017, $26, 4 in stock | not on LCSC | many |
| Pins per housing | 2–24 | **12 max**, so J1 would need two | up to 20 | many |
| Current per pin | 8.5 A | 7.5 A | about 8 A | 2–3 A |
| Sealed | no | yes | yes | no |
| Temperature | −40 to +105 °C | −55 to +125 °C | −40 to +125 °C | −25 to +85 °C |
| Latch | positive latch | very robust | very robust | weak, not for a car |

- **It's what comparable BMS hardware uses.**
  - **foxBMS** (Fraunhofer IISB's open-source BMS) uses Micro-Fit 3.0 as its
    main connector type.
  - **Molex** lists Micro-Fit (3.00 mm, 600 V, through-hole) for BMS
    controller boards.
  - Sealed families (MX150, DTM) show up on the **outside of battery boxes**,
    not on the PCB.
  - Commercial BMSs (Orion BMS 2, EMUS G1) ship pre-made harnesses and don't
    name the family in their public manuals.
- **One connector fits all of J1,** with far more current per pin than we
  need (0.15 A max).
- **Molex-made parts in stock on LCSC,** cheap, and crimpable with one tool for
  both J1 and J2.
- **Through-hole right-angle:** much stronger against cable pull than SMD.
- **Downside: not sealed.** That's fine inside a closed enclosure. If the
  board's enclosure needs a sealed connection to the car harness, put a
  sealed bulkhead connector (MX150 or DTM) on the enclosure wall and wire it
  inside to J1. Don't put a sealed connector on the PCB.

### J1: main LV connector

<img src="docs/connectors/microfit-2x8-right-angle-header-430451600.jpg" width="260" alt="Molex Micro-Fit 3.0 2x8 right-angle header 430451600">
<img src="docs/connectors/microfit-2x8-receptacle-430251600.jpg" width="260" alt="Molex Micro-Fit 3.0 2x8 receptacle 430251600">

Board header (left) and cable receptacle (right).

| Part | Molex | LCSC | Stock |
|---|---|---|---|
| Board header, 2×8 right-angle, through-hole | 430451600 | C277731 | 670 |
| Cable receptacle housing, 2×8 | 430251600 | C293527 | 5,035 |
| Crimp terminal, female, 20–24 AWG | 430300007 | C293530 | 59,665 |

| Pin | Net | Goes to | Notes |
|---|---|---|---|
| 1 | `LV_IN` | LV battery (or the charging battery) | 11–16 V, up to 160 mA, into the [input protection](#lv-input-protection) |
| 2 | GND | LV battery − | |
| 3 | `AMS_OK` | SDC board input | 12 V = OK, straight from Q1's drain (R36 removed) |
| 4 | GND | SDC ground | Return for `AMS_OK` |
| 5 | GND | spare ground | The pin to free up if another signal is needed |
| 6 | GND | CAN1 reference | |
| 7 | `CAN1_N` (CAN_L) | CAN1 (full telemetry) | Twisted pair with pin 15 |
| 8 | `CAN2_N` (CAN_L) | CAN2 (summary to ECU/dashboard) | Twisted pair with pin 16 |
| 9 | GND | spare ground | Between `LV_IN` and `+5V` |
| 10 | `+5V` | Current sensor supply | About 20 mA |
| 11 | GND | Current sensor ground | |
| 12 | `ISENSE_LO` | DHAB S/124 output | 0–5 V |
| 13 | `ISENSE_HI` | DHAB S/124 output | 0–5 V, ratiometric to pin 10 |
| 14 | GND | CAN2 reference | |
| 15 | `CAN1_P` (CAN_H) | CAN1 | |
| 16 | `CAN2_P` (CAN_H) | CAN2 | |

Pin numbers match the J1 symbol on `Connectors.SchDoc`: pins 1–8 are the row
nearest the board edge, 9–16 the inner row, with 9 behind 1. Which GND pin
serves which cable is our choice; they are all one net.

Pinout changed 2026-12-12, for routing and for a safer `AMS_OK`:

- **Order follows the board:** power and `AMS_OK` on the left, the sensor in the
  middle, CAN on the right. Straight lines from each signal pin to its first
  part have no crossings; before, both CAN1 lines crossed both `ISENSE` lines.
- **`AMS_OK` is not next to `LV_IN`:** 12 V on `AMS_OK` means OK, so a short to
  `LV_IN` would hide a BMS trip. Pins 2, 4 and 11 around it are GND. `+5V` also
  has only GND next to it (2, 9, 11).
- **CAN H/L sit on adjacent pins** (one above the other), so the twisted pairs
  stay twisted up to the connector.
- **Any cable made to the old pinout must be re-pinned.**

### J2: daisy chain (TS side)

<img src="docs/connectors/microfit-2pin-right-angle-header-430450200.jpg" width="220" alt="Molex Micro-Fit 3.0 2-pin right-angle header 430450200">

| Part | Molex | LCSC | Stock |
|---|---|---|---|
| Board header, 2-pin right-angle | 430450200 | C122431 | 15,162 |
| Cable receptacle, 2-pin | 430250200 | C293523 | |
| Crimp terminal | 430300007 | C293530 | 59,665 |

| Pin | Net | Notes |
|---|---|---|
| 1 | `ISO_COMH_P` | To the first BMS-Module, after the SM91502AL transformer |
| 2 | `ISO_COMH_N` | Twisted pair with pin 1 |

- **One connector per daisy-chain port.** This version only uses COMH (a
  line to the modules). Version 2 adds the **COML** port for a ring: the
  chain comes back from the last module on a second 2-pin connector, so
  one broken cable doesn't cut off any module. Two separate connectors
  also mean the two cables can't be swapped by mistake.
- Same family as J1, so one crimp tool. Place it on the TS side of the
  board, with the Table 5 spacing to anything LV.

### J3: charger Reg Bus (TS side)

<img src="docs/connectors/rj12-6p6c-right-angle-ds1133-s60bpx.jpg" width="220" alt="CONNFLY DS1133-S60BPX RJ12 6P6C right-angle jack">

CONNFLY DS1133-S60BPX, LCSC C77859: RJ12 **6P6C**, through-hole,
right-angle, unshielded.

| Spec | Value |
|---|---|
| Part number | DS1133-**S**(socket) **6**(6P6C) **0**(gold flash) **B**(black) **P**(PBT) **X**(no ear) |
| Rating | 1.5 A, 125 VAC |
| Dielectric withstand | 500 VAC for 1 min, between contacts |
| Temperature | −40 to +85 °C |
| Footprint | 6 × Ø0.9 mm holes at 1.02 mm pitch in two staggered rows (2.54 mm apart), 2 × Ø2.3 mm locating pegs 12 mm apart |

The 500 V rating is contact to contact only. TS/LV separation is done by
the PC817 and the board layout, not by the jack.

| Pin | Net | Notes |
|---|---|---|
| 1 | `+5V_REGBUS` | From the charger |
| 2 | `REGBUS_STOP` (BLACK) | Pulled by the PC817 to stop charging |
| 4 | `GND_REGBUS` | Charger ground = pack negative (TS) |
| 3, 5, 6 | NC | |

Pinout from `Reference Docs/Master/Manzanita PFC-20 Charger/` (Reg Bus wiring).
Datasheet: [C77859](https://www.lcsc.com/datasheet/C77859.pdf).

### J4: SWD debug header

<img src="docs/connectors/swd-2x5-1.27mm-vertical-box-header.jpg" width="220" alt="2x5 1.27 mm vertical boxed header">

hanxia HX JN1.27-2x5P ZZ H4.9, vertical, through-hole, LCSC C42372547 (58,255 in stock).
It only needs to be reached during debugging, so it doesn't need to be right-angle. It's the
standard ARM Cortex 10-pin layout, so an ST-LINK V2/V3 plugs straight in, and
the box keys the cable.

| Pin | Net | STM32G474 |
|---|---|---|
| 1 | `+3V3` (VTref) | — |
| 2 | SWDIO | PA13 |
| 3, 5, 9 | GND | — |
| 4 | SWCLK | PA14 |
| 6 | SWO | PB3 |
| 7 | KEY (no pin) | — |
| 8 | NC | — |
| 10 | nRESET | NRST |

Keep PA13, PA14, PB3 and NRST free when assigning GPIOs.

### J5: UART debug header

BOOMELE 2.54-1*3P, 1×3 2.54 mm pin header, through-hole, LCSC C49257 (336,440 in stock,
2026-12-12). On `MCU_STM32.SchDoc`, wired with net labels. Optional: J4 already gives SWD and SWO.

| Pin | Net | STM32G474 |
|---|---|---|
| 1 | GND | — |
| 2 | `UART_RX` | PA10, pin 44 (USART1_RX, DS12288) |
| 3 | `UART_TX` | PA9, pin 43 (USART1_TX, DS12288) |

3.3 V logic. No supply pin, so a USB-serial adapter can't feed `+3V3`. Cross the wires:
J5 TX to the adapter's RX, J5 RX to its TX.

### Layout notes

- **Board edge:** right-angle connectors (J1–J3) sit on the board edge, mating
  face just past the outline. Plan the outline around them. J4 can sit
  anywhere reachable with the board out of its enclosure.
- **TS vs LV:** J2 and J3 go on the TS side and J1 and J4 on the LV side,
  with the FSUK Table 5 spacing and TS / LV silkscreen markings (EV 4.3.6).
- **Mechanical:** use the mounting pegs or tabs for strength against cable
  pull.

Sources:
[foxBMS connectors](https://iisb-foxbms.iisb.fraunhofer.de/foxbms/docs/latest/hardware/connectors.html),
[Molex BESS controller connectors](https://www.molex.com/en-us/industries-applications/battery-energy-storage-systems-bess/bess-controller-connectors),
[Molex MX150](https://www.molex.com/en-us/products/automotive-connectivity/automotive-pcb-wire-connectors/mx150-connectors),
[EVWest MX150 BMS pinout](https://www.evwest.com/support/M_150_Pin_Out.pdf),
[Orion BMS 2 wiring manual](https://www.orionbms.com/manuals/pdf/orionbms2_wiring_manual.pdf),
FSUK rules EV 4.3.5 (`Reference Docs/Shared/FSUK Rules/`). Part numbers and stock
from LCSC, 2026-10-23. Images: LCSC product photos.

## PCB renders

![Isometric, top](docs/pcb/iso.png)

| Top | Bottom |
|---|---|
| ![Top](docs/pcb/top.png) | ![Bottom](docs/pcb/bottom.png) |

![Isometric, bottom](docs/pcb/iso-bottom.png)

| Power | MCU and CAN |
|---|---|
| ![Power](docs/pcb/closeup-power.png) | ![MCU and CAN](docs/pcb/closeup-mcu-can.png) |

KiCad 10.0.6 ray-traced renders of `BMS-Master-PCB.PcbDoc` (2026-12-15),
imported with `kicad-cli pcb import`. Mask colour `#00704CD8` (set by hand,
not the real mask), lights as in the KiCad 3D viewer, rendered at 2× and
scaled down.

## PCB layout status

Placement review of the per-sheet blocks (2026-11-18), measured from pad
positions in `BMS-Master-PCB.PcbDoc`:

- **Copper clearance:** no two pads on different nets are closer than 0.2 mm
  (U1, 0.3 mm pads on 0.5 mm pitch; the clearance rule allows 0.15 mm SMD pad to SMD pad). Altium's placement check flagged 45 close or overlapping
  pairs; most look like silkscreen, but this was not confirmed by a DRC.
- **MCU decoupling (DS12288 §5.1.6 Figure 16):** one 100 nF per VDD pin within
  1.6–2.1 mm: C5 → pin 1 (VBAT), C6 → 16, C3 → 32, C2 → 48, C4 → 64. VDDA/VREF+
  (pins 29/28): C10 100 nF at 1.9 mm, C8 3.1 mm, C9 4.6 mm, C7 6.4 mm,
  smallest first. On this footprint pin 1 is on the bottom edge.
- **Buck:** matches SLUSEA4D Figure 12-2: input caps on the VIN/GND side
  (C19 1.5 mm from VIN), L1 below SW, output caps after L1, FB divider and
  C20 at FB on the far side from L1, BST and SS caps at their pins.
- **Stack:** one straight line U7 → R22/R28 + caps → R21/R30 → D4 → T1 → J2,
  COMH pins facing T1. T1 pad rows 6.5 mm apart (copper).
- **CAN2:** U5 → split termination → C31/C33 → TVS U6 → test points, in that
  order; VCC/VIO caps at the transceiver (C28 1.7 mm from pin 5; C29/C30 further from
  pin 3).
- **ISENSE, SDC, CHG:** compact, but not every link is short: D3 5.5–6.5 mm,
  R34 to Q1 3.8 mm, R32 to J3 4.0 mm (R36 since removed). U8 pad rows 7.1 mm
  apart (copper).

Open items are in [To do → PCB](#to-do).

## PCB trace widths

Set 2026-12-11/12 and read back from `BMS-Master-PCB.PcbDoc`. Two kinds of
width: by current (power nets) and by impedance (differential pairs).
Everything else uses the default.

### Stackup used

JLCPCB 4-layer, 1.6 mm (their standard 7628 build), as stored in the PCB
(read in mils): outer copper 35 µm, inner 15.2 µm, prepreg 0.210 mm
(εr 4.4), core 1.065 mm (εr 4.6). Int1 and Int2 are both GND (BQ79600 DS
§10.1.1).

### Width by current

1. **Current per net** from the [Power budget](#power-budget) worst case.
   The input path is sized for the fuse instead (F1, 1 A slow-blow), so the
   fuse opens before a trace overheats (our reasoning, not a standard).
2. **Heating width** from the IPC-2221 §6.2 formula
   I = k·ΔT^0.44·A^0.725 (A in mil², k = 0.048 outer, 0.024 inner), ΔT = 10 °C:

   | Current | Outer (35 µm) | Inner (15.2 µm) |
   |---|---|---|
   | 0.07 A (one TCAN1042) | 0.01 mm | 0.05 mm |
   | 0.18 A (+12V load) | 0.03 mm | 0.17 mm |
   | 0.24 A (+6V94) | 0.04 mm | 0.25 mm |
   | 1.0 A (F1) | 0.30 mm | 1.80 mm |

3. **Margin for manufacturing**, multiplied together:

   | Source of error | Value | Source | Width factor |
   |---|---|---|---|
   | Track width | ±20 % | JLCPCB rigid capabilities, "Track width tolerance" | 1/0.8 = 1.25 |
   | Outer copper | 35 µm nominal, 33.4 µm min | IPC-6012E Table 3-15, Class 2 (via Würth design rules) | 1.05 |
   | Inner copper | 15.2 µm nominal, 11.4 µm min | IPC-6012E Table 3-14 (via Würth design rules) | 1.33 |
   | Current derating | 10 % (15 % only for boards ≤ 0.8 mm) | IPC-2221, as quoted by Altium | 1.1^(1/0.725) = 1.14 |

   Total: **×1.49 outer, ×1.90 inner**. Without the derating, ×1.31 and ×1.67.
   The 33.4 µm outer minimum assumes JLCPCB builds "1 oz finished" from
   1/2 oz foil plus plating (not confirmed). IPC-2221 is the conservative
   method (Altium: IPC-2152 gives narrower widths); IPC-2152 itself was not read.

4. **Result:** 1 A needs 0.45 mm outer, 3.4 mm inner, so the input path stays
   on the outer layers. The rails need 0.06 mm outer, 0.48 mm inner; the
   0.3 mm minimum below is set for decoupling inductance, not heat (our
   choice, no source).

### Width rules

| Rule | Nets | Min / Preferred / Max | Layers | Priority |
|---|---|---|---|---|
| `W_NECK` | class `RAILS` and `GND` inside rooms `NECK_U1`, `NECK_U7` | 0.2 / 0.3 / 2 mm | all | 1 |
| `W_GND` | `GND` outside those rooms (0.2 min: the track between the CAN caps C31–C33 stays 0.25 mm) | 0.2 / 0.4 / 2 mm | all | 2 |
| `W_RAILS` | class `RAILS`: `+3V3`, `+5V`, `+6V94` | 0.3 / 0.4 / 2 mm | all | 3 |
| `W_PWR_IN` | class `PWR_IN`: `LV_IN`, `LV_FUSED`, `+12V` | 0.5 / 0.6 / 2 mm | Top, Bottom (rule `PWR_IN`) | 4 |
| `W_AMS_OK` | `AMS_OK` (1.2 mA normally; a short to GND is limited only by F1) | 0.5 / 0.6 / 2 mm | all | 5 |
| `Width` | all other nets (< 10 mA each) | 0.2 / 0.25 / 1 mm | all | 6 |

`W_NECK` narrows the rails and GND at the U1 (0.3 mm) and U7 (0.364 mm) pads. The rooms
reach 0.5 mm past the parts, except the left side of `NECK_U7`, which stops at x = 82.70 mm and leaves out the +5V pins (our choice; the nearest cap pad is 0.67 mm from U1).
Method: Altium KB "Automatic Trace Width Reduction in Connector Escape Areas".

`BUCK_SW` (U2.5, C15.2, L1.1) is a copper pour, as in TPS62933F datasheet
SLUSEA4D Figure 12-2, not a width rule. Interactive routing uses the
preferred width when Preferences → PCB Editor → Interactive Routing →
Track Width Mode = Rule Preferred (from Altium docs).

### Differential pairs

Width and gap come from Altium's impedance profiles (Layer Stack Manager →
Impedance, field solver with solder mask), Top and Bottom only.

| Profile | Pairs | Target | Width | Gap | Result |
|---|---|---|---|---|---|
| D120 | `CAN1`, `CAN2` (class `CAN_DP`) | 120 Ω | 0.164 mm | 0.30 mm | 119.95 Ω |
| D100 | `COMH`, `COMH_T`, `ISO_COMH` (class `COM_DP`) | 100 Ω | 0.241 mm | 0.25 mm | 100.04 Ω |

- **120 Ω for CAN** matches the ISO 11898 cable (TCAN1042 DS). Common
  practice; TI gives no board target.
- **100 Ω for COM** is our choice. TI gives no impedance, width, gap or
  length (BQ79600 DS §10.1.4, SLUAA16A §2.4, SLVAEP4 §9). Its circuit
  (51 Ω series, 1 kΩ termination, 100 pF per line, ~1 Mbps) has no Z0
  termination, so "matching impedance" is read as P and N equal (our reading).
- **Gap** was chosen first; the solver then set the width. 0.25–0.3 mm keeps
  the narrowest finished CAN trace at 0.131 mm (−20 %), above JLCPCB's 0.09 mm.
- **GND pour beside the pairs (calculated 2026-12-15):** 2D field calculation on this stackup. Without the pour it gives
  100.3 Ω (COM) and 120.3 Ω (CAN), against Altium's 100.04 and 119.95. Solder mask assumed 25 µm, εr 3.5,
  picked to fit Altium's values. GND on both sides on Top:

  | Gap to GND | COM | CAN |
  |---|---|---|
  | 0.20 mm | 97.0 Ω | 115.9 Ω |
  | 0.25 mm | 98.3 Ω | 117.6 Ω |
  | 0.30 mm | 99.0 Ω | 118.6 Ω |
  | **0.40 mm** (chosen) | **99.8 Ω** | **119.6 Ω** |
  | 0.60 mm | 100.1 Ω | 120.1 Ω |

  0.40 mm costs under 1 %, 0.25 mm 2 %. A ±20 % trace width alone moves COM from 89 to 113 Ω (same calculation).
- **Rules** `DP_CAN` and `DP_COM` (impedance-driven). Min/max are a band
  around the profile value (our choice): CAN width 0.12–0.20 mm, gap
  0.25–0.30 mm; COM width 0.20–0.28 mm, gap 0.20–0.30 mm. Max uncoupled
  length: CAN 30 mm (our choice), COM 12.7 mm (Altium default).
- Without JLCPCB impedance control, the ±10 % impedance tolerance does not
  apply; the spread follows the ±20 % width tolerance (not calculated).

### Not checked

- JLCPCB's own impedance calculator (no width shown without sign-in).
- JLCPCB's actual copper thickness against IPC-6012 Class 2.
- Voltage drop along traces; Altium Power Analyzer (separate licence) was not used.
- Currents on the TS-side nets (`+5V_REGBUS`, `GND_REGBUS`, `REGBUS_STOP`); they use the default width.

Sources: [JLCPCB rigid PCB capabilities](https://jlcpcb.com/capabilities/pcb-capabilities),
[Würth Elektronik basic design rules](https://www.we-online.com/files/pdf1/basic-design-rules-0423-cbt-en.pdf)
(IPC-6012E Tables 3-14/3-15),
[Altium: IPC-2221 calculator](https://resources.altium.com/p/ipc-2221-calculator-pcb-trace-current-and-heating),
[Altium: IPC-2221 vs 2152](https://resources.altium.com/p/ipc-2221-vs-2152-truth-about-pcb-trace-current-ratings),
BQ79600 DS, SLUAA16A, SLVAEP4, TCAN1042 DS, SLUSEA4D.

## Test points

13 surface-mount test points (Keystone 5015, LCSC C2906768) are placed across
the board for bring-up and probing. Each is a single-pin SMD loop, tied to its
net by a net label.

| Sheet | Designators | Nets |
|---|---|---|
| Power | TP1–TP5 | `+12V`, `+6V94`, `+5V`, `+3V3`, `GND` |
| MCU_STM32 | TP12, TP13, TP15 | `MCU_NRST`, `BAL_EN_N`, `GND` |
| Current_Sense | TP16, TP17 | `ISENSE_HI`, `ISENSE_LO` |
| AMS_SDC | TP18 | `AMS_OK` |
| CAN (→ CAN1, CAN2) | TP19, TP20 | `CAN_P`, `CAN_N` |

Removed 2026-12-12 (schematic and PCB): TP6–TP11 and TP14 (`BQ_SCLK`, `BQ_MOSI`, `BQ_MISO`, `BQ_nCS`, `BQ_NFAULT`, `BQ_SPI_RDY`, `CHG_EN`).
Deliberately left without test points: the crystal nets (a probe loads the
oscillator), the daisy chain / `ISO_COMH` (TS side, reachable at J2), the
charger Reg Bus (mains potential) and SWD (already on J4). The 5015 footprint
is a single 3.43 × 1.78 mm SMD pad (`TEST-SMD_L2.7-W1.0` from the EasyEDA
library).

## Progress

### Done

- [x] MCU selected: STM32G474, LQFP64 (see [MCU selection](#mcu-selection-stm32g474))
- [x] CAN transceiver selected: TCAN1042V-Q1 for v1 (see [CAN transceiver selection](#can-transceiver-selection))
- [x] Daisy-chain transformer selected: Bourns SM91502ALE (see [transformer selection](#daisy-chain-isolation-transformer-selection))
- [x] Current sensor selected: LEM DHAB S/124 (see [current sensor selection](#current-sensor-selection))
- [x] `MCU_STM32.SchDoc`: power and config pins
- [x] `CAN.SchDoc`: one TCAN1042 channel, used twice on `Top.SchDoc` (`CAN1`, `CAN2`), see [Schematic structure](#schematic-structure)
- [x] `Stack_Interface.SchDoc`: BQ79600-Q1 and isolation transformer, harness
- [x] `Current_Sense.SchDoc`: DHAB S/124 dividers and supply monitor, harness
- [x] `Top.SchDoc`: every sheet symbol named (`MCU`, `CONN`, `PWR`, `CAN1`, `CAN2`, `STACK`, `ISENSE`, `CHG`, `SDC`) and all sheets wired, including the connectors and the MCU
- [x] `Charger.SchDoc`: isolated charger STOP signal (opto), see [Charger interface](#charger-interface)
- [x] `AMS_SDC.SchDoc`: `AMS_OK` 12 V output to the SDC board, see [AMS_OK signal](#ams_ok-signal-to-the-sdc)
- [x] `Top.SchDoc`: `AMS_SDC` sheet symbol synced, `AMS_OK_MCU` and `CHG_EN` wired to `MCU_STM32.SchDoc`
- [x] Charger opto PC817B checked against EV 1.2.1: passes, kept (see [Charger interface](#charger-interface))
- [x] Transformer marked "same part on both ends" on the schematic
- [x] Balancing master switch on `MCU_STM32.SchDoc`, see [Balancing switch](#balancing-switch)
- [x] Power budget, see [Power budget](#power-budget)
- [x] Buck selected and designed: TPS62933F, 6.94 V 1 A, LCSC BOM; start-up simulated in LTspice, see [Buck converter](#buck-converter-tps62933f)
- [x] LDOs selected: TI TLV76150DCYR (`+5V`) and TI TLV76133DCYR (`+3V3`), SOT-223, see [LDOs](#ldos-5v-3v3)
- [x] LV input protection on `Power.SchDoc`: 1 A slow-blow fuse, SS34 reverse-polarity diode, SMBJ16A TVS, see [LV input protection](#lv-input-protection)
- [x] Power while charging decided: the board runs from a separate battery like the LV battery, through the same `LV_IN` input, see [LV input protection](#lv-input-protection)
- [x] Connectors chosen: Molex Micro-Fit 3.0 right-angle for J1 (LV, 2×8) and J2 (daisy chain, 2-pin), CONNFLY DS1133-S60BPX RJ12 for J3, vertical 2×5 1.27 mm SWD for J4, see [Connectors](#connectors)
- [x] `Power.SchDoc`: TPS62933F buck drawn and wired (6.94 V, R_FBT 76.8k, raised from 6.52 V for tolerances), see [Buck converter](#buck-converter-tps62933f)
- [x] `Power.SchDoc`: TLV76150DCYR and TLV76133DCYR wired with 2.2 µF in/out caps; `+5V` and `+3V3` reach every sheet, see [LDOs](#ldos-5v-3v3)
- [x] `Power.SchDoc`: second 47 µF on the buck output (stops the 9 V loop oscillation in simulation)
- [x] Buck simulations: start-up, load step, 9 / 11 / 16 V input, hot-plug with and without the bulk cap (rerun at 6.94 V with 2× 47 µF), see [Simulation](#simulation-ltspice) and [More simulations](#more-simulations-load-step-and-input-range)
- [x] `Connectors.SchDoc`: J1–J4 placed and wired to ports (SWD as a harness), see [Connectors](#connectors)
- [x] `MCU_STM32.SchDoc`: ports and harnesses for every link on `Top.SchDoc`
- [x] `MCU_STM32.SchDoc`: NRST capacitor 2.2 µF → 100 nF (Samsung CL05B104KO5NNNC, LCSC C1525). DS12288 Figure 27 recommends 0.1 µF; with 2.2 µF internal resets may not pull NRST below V_IL
- [x] STM32 pins selected and CubeMX project set up in [`Firmware/BMS-Master`](../Firmware/README.md) (170 MHz, FDCAN1/2, SPI1, ADC1, GPIOs; builds clean)
- [x] `MCU_STM32.SchDoc`: A3, every used pin wired to its net label (19 pins), unused pins no-ERC, inputs left and outputs/buses right; compile checked
- [x] `CAN.SchDoc` checked against the TCAN1042-Q1 datasheet: split cap 20 pF → 4.7 nF, termination 60R 0603 → 60.4 Ω 1206, PESD2CAN24T-QR TVS added, see [CAN transceiver selection](#can-transceiver-selection)
- [x] `Current_Sense.SchDoc`: PESD5V0L2BT ESD diode on `ISENSE_HI`/`ISENSE_LO`
- [x] LDO capacitors checked against the TLV761 datasheet, see [LDOs](#ldos-5v-3v3)
- [x] `MCU_STM32.SchDoc`: dashed section boxes with short titles
- [x] Old notes on `CAN.SchDoc` and `Current_Sense.SchDoc` updated
- [x] CAN termination per channel decided
- [x] `MCU_STM32.SchDoc`: reset pushbutton on NRST (XKB TS-1187A-B-A-B, LCSC C318884)
- [x] `Connectors.SchDoc` notes: J1 contents, CAN pairs on adjacent pins, J2/J3 on the TS side (EV 4.3.5, Table 5 spacing, never tie `GND_REGBUS` to GND), RJ12 pins 3/5/6 unused, J4 debug only
- [x] Notes in the boxes on `MCU_STM32.SchDoc` (pin map, inputs, outputs, SPI/SWD, balancing switch) and `Power.SchDoc` (input protection, buck output range and caps, LDO caps)
- [x] Differential pairs: nets renamed to `_P`/`_N` (`CAN_P/N`, `CAN1_P/N`, `CAN2_P/N`, `COMH_P/N`, `ISO_COMH_P/N`) and directives placed; compile shows 4 pairs
- [x] `Top.SchDoc`: net labels `CAN1_P`, `CAN1_N`, `CAN2_P`, `CAN2_N` on the CAN wires; pairs are now named `CAN1`, `CAN2`, `COMH`, `ISO_COMH`
- [x] Sheets tidied: boxes, titles and notes on `CAN.SchDoc` (from MCU, transceiver, bus), `Current_Sense.SchDoc` (sensor input, dividers, to MCU, sensor supply) and `Stack_Interface.SchDoc` (BQ79600-Q1 bridge, COMH filter/ESD/isolation); `Charger.SchDoc` and `AMS_SDC.SchDoc` are small and keep their notes without boxes
- [x] `Top.SchDoc`: "Harnesses" note explaining the rule and each harness (`CAN_MCU`, `BQ97600_SPI`, `ISENSE_ADC`, `SWD`)
- [x] Project annotated: one sequence per prefix, sheet by sheet (MCU, Power, CAN, Current_Sense, Stack_Interface, Charger, AMS_SDC), top to bottom then left to right; J1–J4 kept. C1–C46, R1–R38 (R29 removed; R36 removed later, 2026-12), U1–U8, D1–D4, Q1–Q2, SW1–SW2, F1, L1, T1, X1. CAN parts compile as `U5_CAN1`/`U5_CAN2` etc.; 127 physical parts, no duplicates
- [x] CAN, ADC and memory checked in CubeMX and DS12288: STM32G474RET6 (512 KB flash; changed to the RBT6, 128 KB, on 2026-12-16), FDCAN1 + FDCAN2 at 500 kbit/s, ADC1 IN7/IN9/IN2 (PC1/PC3/PA1, pins 9/11/13 since 2026-12-11) with 247.5-cycle sampling, see [`Firmware/README.md`](../Firmware/README.md#settings)
- [x] 42 Celestial-library passives re-imported as EasyEDA/LCSC parts (LCSC BOM codes on every R and C)
- [x] `MCU_STM32.SchDoc`: crystal X1 swapped to the 5032 SMD SCTF SX5A20.000F2010F30G (C5830635) with 12 pF C0G load caps C13/C14, see [Crystal](#crystal)
- [x] Test points added (TP1–TP20, Keystone 5015), see [Test points](#test-points)
- [x] `Power.SchDoc`: power indicator LEDs on +12V, +6V94, +5V, +3V3 (KT-0603R red, ~1 mA each), see [Power indicator LEDs](#power-indicator-leds)
- [x] PCB document `BMS-Master-PCB.PcbDoc` created; design imported by ECO (152 footprints, 71 nets, diff pairs `CAN1`, `CAN2`, `COMH`, `ISO_COMH`)
- [x] PCB: 4-layer stackup and design rules set. Read back 2026-12-02: 1.586 mm, outer copper 35 µm, inner 15.2 µm, prepreg 0.210 mm (εr 4.4), core 1.065 mm (εr 4.6); clearance matrix (track–track 0.127, SMD–SMD 0.15, TH pad 0.2, via–via 0.127, polygon 0.25, hole 0.25 mm), track 0.2/0.3/1.0 mm, via 0.45/0.6/1.0 mm with 0.2/0.3/0.5 mm hole, polygon relief connect, mask expansion 0.05 mm. Changes needed to match JLCPCB's capability page are in To do → PCB
- [x] PCB: per-sheet placement blocks for MCU, PWR, STACK, CAN2, ISENSE, SDC and CHG (CAN1 still to do), see [PCB layout status](#pcb-layout-status)

### To do

Schematic:

- [ ] Order the J3 RJ12 (CONNFLY DS1133-S60BPX, C77859) online: not available locally
- [ ] Version 2: second 2-pin daisy-chain connector for COML (ring)

Power, understanding and bench checks:

- [ ] Read Erickson & Maksimović, *Fundamentals of Power Electronics* (2nd ed.), chapters 2 and 3, then check the buck's L and C_out against my own calculation (see the note in [Design](#design))
- [ ] Bench: ripple on `+5V` and `+3V3` under 0.4 mV p-p (scope AC-coupled, 20 MHz limit)
- [ ] Bench: drop the input to 9 V and check the buck switches steadily (SW and output on a scope); raise the UVLO to ~10 V if not
- [ ] Bench: `+5V` powers up cleanly into the real board (TLV761 foldback current limit)
- [ ] Bench: hot-plug the LV supply a few times; the fuse must not blow on inrush

SDC team (ask before freezing the schematic):

- [ ] Send the [`AMS_OK` interface values](#interface-to-the-sdc-board) (12 V = OK, 10k–100k pull-down, ~6 V threshold, 16 V tolerant)
- [ ] `AMS_OK` is used with the charger too: make sure it reaches the charging SDC through the connector used while charging

Next PCB version (v2):

- External watchdog: TI TPS3431SDRBR (LCSC C702145), 200 ms timeout, WDO to NRST and AND-gated with `AMS_OK`. Datasheet in `Reference Docs/Master/Watchdog/`. v1 uses the STM32 IWDG only.
- SDC readback input (BMS sees whether the SDC is closed)
- Heartbeat `AMS_OK` (toggling signal, so a stuck pin can't hold the SDC closed)

PCB:

- [x] Place `CAN1` (copy the `CAN2` block, e.g. with Room copy formats)
- [x] `R37` (1k, Q2 gate resistor, AMS_SDC) is now 0402: UNI-ROYAL 0402WGF1001TCE, LCSC C11702 (1k ±1 %, 62.5 mW, 50 V), replacing 0805W8F1001T5E (C17513), 2026-12-11. It sees 2.9 mA peak, ~8 mW. Same nets (`AMS_OK_MCU` to U1.39, `NetQ2_1`); schematic UniqueId kept so Import Changes swaps the footprint in place
- [x] MCU block: move `C12` (NRST cap) next to U1 pin 7; was 12.7 mm, now 0.94 mm (C12.2 to U1.7, 2026-12-12) (DS12288 Figure 27 note 3: "as close as possible")
- [ ] MCU block: X1 is 7.47/7.64 mm (pad edges; 9.38/9.60 centres, 2026-12-12) from OSC_IN/OSC_OUT (pins 5/6); DS12288 HSE section says "as close as possible", no number
- [ ] MCU block: GND via right at `C5`'s GND pad (pin 1 VBAT has no VSS pin next to it)
- [x] Buck pours on Top, after SLUSEA4D §12.1 and Figure 12-2 (2026-12-12, measured on the poured copper): `BUCK_VIN` (+12V, D1 to U2.3), `BUCK_GND` (C16–C19, C22/C23, U2.4), `BUCK_SWN` (BUCK_SW, 18.9 mm²), `BUCK_VOUT` (+6V94, L1 to C22/C23, C26, U4.3, C24, U3.3), `BUCK_GND_FB` (C21, R7; extended 2026-12-14, see the LDO pours)
  - Rule `BuckSolid`: no thermal relief on U2, L1, C15–C19, C22, C23, C26, D1, D2, U4, U3, C24, C25, C27. `ViaSolid`: none on vias. Everything else keeps the 0.254 mm relief
  - Narrowest copper: about 0.2 mm where `BUCK_VIN` leaves U2.3 (0.5 mm pin pitch)
- [x] LDO pours on Top, after TLV761 SBVS349D §7.5 and Figure 7-9 (2026-12-14, measured on the poured copper): `LDO50_OUT` (+5V, 67 mm²) and `LDO33_OUT` (+3V3, 62 mm²) join the tab, pin 2, the output cap and the test pad; `LDO50_GND` (96 mm²) joins U4.1, C27 and C24; `BUCK_GND_FB` (152 mm²) joins U3.1, C25, D2 and the buck feedback ground; `LDO50_GND_IN` is C26's ground.
  - §7.5.1 also wants the input and output grounds joined only at the GND pin. Not followed: all GND pours have vias to the solid GND planes, and U4's output ground and U3's input ground share a pour (our choice: the planes stay unsplit)
- [x] GND vias on the power pours redone in rows and grids lined up with the pads (2026-12-14, read back): 71, 0.6/0.3 mm, Top to Bottom, all touch both GND planes
  - At the pads: at least 2 at each capacitor, regulator and TVS ground (C25/U3, C27/U4 and C19/U2 share a grid). "Several small vias right next to the IC ground", several in parallel (TI SNVA054C); multiple vias at bypass capacitors (TI SLVA959B §5.3.1)
  - None in or under a pad: at least 0.4 mm from pad edge to via edge (our number; C21 is 0.24 mm, no room; SNVA054C: close to, never under a pad, because of solder wicking)
  - Pitch at least 1 mm (SNVA054C and ROHM 60AN066E: 1 to 1.2 mm)
  - Elsewhere: no point of a GND pour is more than 4 mm from a via, about λ/20 at 1 GHz (7.1 mm at εr 4.4, our calculation). 1 GHz is our assumption; [JLCPCB](https://jlcpcb.com/blog/via-stitching-in-pcb-design) gives λ/20 as the cautious limit
- [x] Room `NECK_U7`: check switched off (2026-12-14), U7 sticks out of it on the left; `W_NECK` still applies inside it (read back)
- [x] Rooms `CAN1`/`CAN2`: check switched off (2026-12-14). Altium made them from the CAN sheet; the ESD diodes, termination and test points sit outside them on purpose, near J1
- [x] `DP_CAN` max uncoupled length raised from 12.7 mm (Altium default) to 30 mm (2026-12-14, read back). The pairs measure 24.2 and 22.7 mm; TCAN1042 edges are 45 ns typical, so we expect no effect (our judgement)
- [x] `W_GND` added (2026-12-14, read back and saved); GND tracks widened from 0.25 to 0.4 mm, 0.3 mm at the U1 pins; `BUCK_VIN` repoured, 0.259 mm from the R6 GND track
- [x] `+12V`, `+6V94` and `+5V` fully routed, 0 unrouted (checked 2026-12-14). `+5V` routed by script: 0.4 mm, long runs on Bottom, two 0.6/0.3 mm vias at U4, CAN1 and CAN2, one elsewhere. U7 is fed from under its body, so nothing crosses the COMH pair.
- [x] `+3V3` routed by script (2026-12-15, read back): 0.4 mm, 14 vias (0.6/0.3 mm), 0 unrouted on the board. From the `LDO33_OUT` pour: one branch to U7 VIO (C42) and the analog pins (R23, C7–C10), one under U1 on Top to C6, C2, C3, with C5/C4 and R1 over Bottom, then J4, R2 and the CAN pull-ups and VIO; LED4 on its own Bottom track. VREF+/VDDA join the digital VDD only at the pour (our choice). Calculated drop to CAN2 about 6 mV at 59 mA. Full DRC not run
- [x] COMH pair: 58 GND vias (0.6/0.3 mm, 1.0 mm apart, 0.6 mm from the pair) along both sides, from R22/R28 to U7, made with Altium's Via Shielding (one group, `VSH`), no shielding copper (2026-12-15, read back), after the TI EVM (SLUAA16A Figure 2-1, BQ79600 DS Figures 10-1 and 10-2). TI gives no spacing; the numbers are our choice. Two vias next to the U7 pins removed (0.26 and 0.34 mm from pads); they come back if the group is regenerated
- [x] Left side moved 5 mm left, away from the power section (2026-12-15, read back): J2, T1, D4, R21/R30, C43–C46, R22/R28 with their tracks and vias, `MH1`/`MH3`, keep-outs, GND plane edges and the board edge. T1 to the nearest power copper is now 10.0 mm; GND planes still 4.56 mm from the ISO_COMH copper; J2/T1 nets and GND each one piece
- [x] GND vias around the whole COM area (2026-12-15, read back): 49 free vias, 0.6/0.3 mm, up to 1.8 mm apart, up both sides to the top edge, as on TI's EVM. TS copper to GND 4.56 mm (rule 4 mm); T1 pads 1–3 to the inner planes 3.51 mm (was 1.6)
- TI EVM spacing, measured on BQ79600 DS Figures 10-1 and 10-2 (our measurement, scaled on the 2.54 mm headers, about ±0.06 mm; TI gives no numbers): pair 0.30 mm wide, 0.21 mm gap; GND copper 0.2 mm from the pair; pair vias 0.46 mm centre to trace edge, 2.0 mm apart (ours 0.91 and 1.0); vias around the area 1.7–2.0 mm apart, 0.5–0.6 mm from the copper edge; inner planes end 3.45 mm from the transformer pads
- [x] GND pour on Top (2026-12-15): polygon `GND_TOP`, rule `PAIR_TO_GND_POUR` 0.40 mm from the COM and CAN pairs (user's choice, see [Differential pairs](#differential-pairs)), the normal 0.25 mm elsewhere. Measured on the poured copper: 0.40 mm to the pairs, 0.25 mm or more to other nets, 4.03 mm to the nearest TS copper (`REGBUS_STOP` track). 0 unrouted, 0 stored violations. Full DRC not run
- [x] GND vias over the whole board (2026-12-15): 233 free vias placed, 0.6/0.3 mm (42 removed later for silkscreen text, 191 left): 92 along the board edge, 2.5 mm apart (our choice), and 141 inside on a 5 mm grid, finer where a spot was over 4 mm from a via. 0.4 mm or more from pads. No edge row at J2/T1, J3/U8, the mounting holes and x 105–139 mm on the bottom edge (CAN2 traces). 8.1 % of the Top pour is over 4 mm from a via (worst 8.3 mm, at x 147, y 111); it was 0.9 % before the 42 were removed
- [x] `+6V94` sense track to R5 moved to Bottom (2026-12-14): it ran on Top 0.28 mm from the `BUCK_SW` pour; TI says keep the feedback loop away from the switching trace (SLUSEA4D §12.1). Now from a via 0.4 mm from C23.2 to a via below R5, both GND planes in between
- [x] GND: every GND pad connects to the planes, 411 GND vias, 0 unrouted GND connections (checked 2026-12-15)
- [ ] Buck: route EN, BST, SS and FB (over 10 mil wide for BST, SS and FB, SLUSEA4D §12.1), FB and the +6V94 sense track away from BUCK_SW, then repour
- [x] ISENSE ADC nets moved to U1 pins 9/11/13 (PC1/PC3/PA1) on the schematic and PCB, matching the firmware (checked 2026-12-11: compiled nets and PCB pads; pins 8, 10, 12 unconnected)
- [x] `BQ_SPI_RDY` moved from U1 pin 25 (PB1) to pin 17 (PA3) in firmware, `MCU_STM32` and the PCB (2026-12-11; PCB net read back: U1.17, U7.8, R24.1; U1.25 unconnected)
- [ ] Floorplan the blocks around U1 by pin side (edges as in the 2026-11-18 placement; U1 has been rotated since): top edge (pins 34–46: CAN, `AMS_OK_MCU`, `BAL_EN_N`) → CAN, SDC; right edge (18–25: BQ SPI) → STACK; bottom edge (5–13: crystal, NRST, ISENSE ADC on 9/11/13) → ISENSE; left edge (49–58: SWD, `CHG_EN` on pin 58) → J4, CHG. CAN2 now sits below U1 but its MCU pins are on the top edge
- [x] J1 pinout changed on `Connectors.SchDoc` 2026-12-12 (all 16 pins read back from the saved sheet), see [J1](#j1-main-lv-connector). The J1 symbol's pins 9 and 16 were swapped on the sheet against the library; put back
- [x] Mounting holes added 2026-12-12 (read back): four M3, 3.2 mm, non-plated, no net, free pads `MH1`–`MH4`, centres 4 mm in from each corner, 113.50 × 49.58 mm apart since 2026-12-15 (`MH1`/`MH3` move with the left edge)
  - `MH4` (bottom right) is 3.28 mm from `R9_CAN2`'s body: a 7 mm washer (3.5 mm radius) overlaps it, so move the CAN2 block at least 1 mm left
- [x] New J1 pinout imported into the PCB and all 16 pads read back 2026-12-12; no other pad net changed, rules, net classes and diff pairs still there
- [x] Bus-side parts at the connectors (read back 2026-12-12: U6 3.9–8.2 mm, D3 3.8–3.9 mm, F1 5.3 mm from their J1 pins, pad edges; CAN caps and termination now follow U6): CAN TVS + termination at J1 pins 7/15 (CAN1) and 8/16 (CAN2), D3 at J1 pins 12/13, TP18 (`AMS_OK`) near Q1, F1/D1/D2 at J1 pin 1 (`LV_IN`)
- [x] Board outline: 121.5 × 57.6 mm (left edge out 9 mm in two steps on 2026-12-15, back to the size before 2026-12-12), corners rounded to 4 mm radius, centred on the mounting holes (2026-12-12); only J3 and SW1 extend past it (SW1 0.75 mm over the right edge, intended). Was the 152.4 × 101.6 mm default; PWR, ISENSE, SDC, CHG, CAN1, J1, J3, J4 and all test points except the two on CAN2 were outside it on 2026-11-18
- [x] Confirm the inner-layer use (2026-12-12: Int1 and Int2 both named GND; poured the same day, see GND planes): BQ79600 EVM uses both inner layers as GND (BQ79600 DS §10.1.1, SLUAA16A §2.1); L3 is currently named `PWR`
- [x] Diff-pair rules: one rule (0.381 mm width, 0.254 mm gap) covers all four pairs now. `CAN1`/`CAN2`: 120 Ω matches the ISO 11898 cable (TCAN1042 DS); this is common practice, TI does not state a board target. `COMH`/`ISO_COMH`: TI gives no impedance, width, gap or length figure (checked 2026-12-11: BQ79600 DS §10.1.4, SLUAA16A §2.4, BQ79616 DS layout, SLVAE87B §13, SLVAEP4 §9 "minimally short, symmetrical, matching impedance"). The circuit is 51 Ω series + 1 kΩ termination + 100 pF to GND per line, about 1 Mbps (tPW_DC 250 ns half bit). The COMH pair continues from R21/R30 to T1 as `COMH_T_P`/`COMH_T_N`. Size widths with the JLCPCB impedance calculator (JLC tolerance ±10%)
  - 2026-12-12 read back: Int2 renamed GND. Altium impedance profiles D120 (CAN) and D100 (COM). Diff-pair classes `CAN_DP` (CAN1, CAN2) and `COM_DP` (COMH, COMH_T, ISO_COMH); rules `DP_CAN` (D120) and `DP_COM` (D100) scope them (checked with Scope1Includes). Outer-layer geometry: D120 0.124 mm width / 0.203 mm gap, D100 0.215 / 0.203 mm. Both profiles still have Int1/Int2 rows ticked, so the rules allow 0.057 mm (CAN) and 0.11 mm width / 0.127 mm gap (COM) on inner layers; untick them. JLCPCB calculator cross-check not done (no width shown without sign-in)
  - 2026-12-12 final profiles (Top/Bottom only, inner rows off): D120 0.164 mm width / 0.30 mm gap = 119.95 Ω; D100 0.241 mm / 0.25 mm = 100.04 Ω (Altium field solver, solder mask included). Read back: `DP_CAN`/`DP_COM` impedance-driven with those profiles, preferred values match; min/max fixed and read back: `DP_CAN` width 0.12/0.164/0.20 mm, gap 0.25/0.30/0.30 mm; `DP_COM` width 0.20/0.241/0.28 mm, gap 0.20/0.25/0.30 mm (min/max are a judgement band around the profile value, all above JLC 0.09 mm). Max uncoupled length 12.7 mm (default)
- [x] COMH length: U7 stays where it is (2026-12-11). U7.13 to R21 is 32.4 mm and U7.12 to R30 30.0 mm (pad edges); BQ79600 DS §10.1.4 asks for short, straight, same-layer pairs. Accepted with an impedance-matched pair on one layer. 2026-12-12: J2, T1 and the nine parts below them moved 8 mm right; U7.13 to R21 is now 26.0 mm and U7.12 to R30 23.5 mm (pad edges, were 34.0 and 31.5 just before the move). 2026-12-15: 5 mm longer again after the move left, 31.0 and 28.5 mm (26.0 and 23.5 plus 5)
- [x] Net labels added 2026-12-11 so width rules can name them: `LV_FUSED` (F1.2 to D1.2, Power), `BUCK_SW` (U2.5, C15.2, L1.1, Power), `COMH_T_P`/`COMH_T_N` (R21.2/R30.2, D4, T1, Stack_Interface). Then the other 17 unnamed nets: `BUCK_BST`, `BUCK_FB`, `BUCK_SS`, `BUCK_EN`, `LED1_A`–`LED4_A` (labels on pin ends, no wire), `CAN_SPLIT` (both channels), `COMH_TERM_MID`, `COMH_T_CT`, `Q1_GATE`, `Q2_GATE`, `Q2_DRAIN`, `CHG_OPTO_A`, `MCU_BOOT0`. PCB imported and read back 2026-12-11: 70 nets, none unnamed; pads on the expected nets (CAN split nets are `CAN_SPLIT_CAN1`/`CAN_SPLIT_CAN2`)
- [x] Net class `TS` recreated (read back 2026-12-11: `TS_to_LV` scope matches `ISO_COMH_P/N`, `+5V_REGBUS`, `REGBUS_STOP`, `GND_REGBUS`). It had been removed by Import Changes. Comparator "Extra Net Classes", "Extra Differential Pairs" and "Extra Differential Pair Classes" set to Ignore Differences (saved `.PrjPcb` read back: `Type6`, `Type32`, `Type63` = 0), so Import Changes keeps PCB-only classes and pairs
- [x] `W_NECK` and rooms `NECK_U1`/`NECK_U7` (2026-12-14): priority 1, the rules below moved down one
- [x] Width rules (read back 2026-12-11): `W_RAILS` (`+3V3`, `+5V`, `+6V94`) 0.3/0.4/2 mm pri 1, `W_PWR_IN` (`LV_IN`, `LV_FUSED`, `+12V`) 0.5/0.6/2 mm pri 2, `W_AMS_OK` 0.5/0.6/2 mm pri 3, `Width` (All) 0.2/0.25/1 mm pri 4. Basis: IPC-2221 at 10 °C rise, ×1.5 outer / ×1.9 inner for JLC ±20 % width, IPC-6012 Class 2 minimum copper and 10 % derating. Diff pair `COMH_T` added
- [x] Routing Layers rule for `PWR_IN` (Top/Bottom only; inner copper is 15.2 µm). Read back 2026-12-12: `PWR_IN` pri 1, `RoutingLayers` All pri 2
- [x] Keep-outs added 2026-12-12 (read back). TI gives no size (SLUAA16A §2.4, Figure 2-1; BQ79600 DS §10.1.4, Figures 10-1 to 10-4), so the sizes are our choice:
  - J2/T1 (reshaped like TI's 2026-12-15): x 43.3–58, y 83.1 mm to the top edge, 2 mm 45° corners at the bottom, all layers. GND on both sides. No copper, tracks or vias on Int1, Int2 and Bottom; no copper pours on Top (the pair runs there)
  - D4, R21/R30, C43–C46, R22/R28: no copper pours on Top only. x 45.3–56, y 71–83.1 mm, bottom right corner cut out (x over 53.1, y under 72.4) so the straight part of the COMH pair and its vias are outside it (2026-12-15). The inner GND planes stay under them, as on TI's EVM (Figures 10-2, 10-3)
  - J3/U8 TS side: top right corner from x 130.5, y 88.5 mm, no copper pours on any layer. Tracks are not blocked
  - Mounting holes: 7 mm circles on Top and Bottom, no copper, tracks or vias
- [x] GND planes: solid polygons `GND_INT1` and `GND_INT2` on net GND, poured 2026-12-12. Measured on the poured copper, both layers: 0.5 mm from the board edge, 4.56 mm to the nearest TS pad (T1.4, R32), 0.3 mm from the `MH3`/`MH4` hole edge, all 10 through-hole GND pads touch. Repour after routing
- [x] `TS_to_LV` and `TS_to_LV_Creepage` scopes fixed 2026-12-12: the unnetted pads of J2, J3 and T1 counted as LV and blocked the ISO_COMH tracks. LV side is now `Not InNetClass('TS') And Not InComponent('J2') And Not InComponent('J3') And Not (Name = 'T1-5')` (read back with Scope2Includes: only the TS-side pads are left out, both GND planes still count as LV)
- [x] Silkscreen (2026-12-15, read back): 128 labels after the user's edits, 69 top and 59 bottom, 1.0 mm / 0.15 mm or larger (JLCPCB's minimum). Top: block names and frames, power rails, LEDs, test points, CAN, SW1 and the TS / LV areas. Bottom: pin names for J1–J5 and what the board does. No label on a pad or via. Idea from the LSU boards: name functions, hide the part designators. All component designators are hidden (J5 was the last one shown)
- [x] Full DRC (2026-12-15, Altium batch DRC on a copy, no 500 limit; creepage, differential pairs, component clearance, routing layers and via size switched on): 0 for clearance, TS to LV 4 mm clearance and creepage, shorts, unrouted, widths, differential pairs, holes, component clearance. 1115 others, after the moves below: 1069 silk to solder mask (1066 from part outlines), 28 solder mask slivers between U1 pads (0.0999 mm against 0.1 mm), 5 labels 0.20–0.25 mm from other silk (rule 0.254), 13 part outlines at the board edge (J2, J3, SW1)
- [x] No via tenting (user's choice). 10 vias moved 0.07–0.25 mm so the solder mask between pad and via is at least 0.1 mm (C1, C4, C6, C11, C13, C14, C28_CAN1, Q1, R12_CAN1, SW2); one free GND via and 13 labels moved so no label crosses a via (2026-12-15, read back, DRC run again)
- [ ] SW1 ON / OFF text is from the ALPS SSSS811101 datasheet drawing: check it with a multimeter on the real part
- [x] JLCPCB rules set by script 2026-12-02: hole size 0.15–6.3 mm, hole to hole 0.45 mm, new board outline clearance 0.2 mm, new minimum annular ring 0.15 mm (pads only; J4 is 0.175 mm)
- [x] Clearance matrix set in the dialog 2026-12-02: TH pad–track and TH pad–SMD 0.28 mm (JLC "PTH to Track" 0.28), hole row 0.3 mm (JLC inner-layer PTH hole to copper 0.3); board outline clearance confirmed 0.2 mm in every cell
- [x] Clearance matrix: TH pad–TH pad back to 0.2 mm (J4 pads are 0.22 mm apart at 1.27 mm pitch; the JLC page has no TH pad-to-pad limit)
- [x] Solder mask green: mask sliver rule stays 0.1 mm (JLC soldermask bridge, 1 oz, green: 0.10 mm). U1 bridge = 0.2 mm gap − 2 × 0.05 mm expansion = 0.1 mm, exactly the minimum
- [x] TS rules 2026-12-02 (read back): net class `TS` (`ISO_COMH_P/N`, `+5V_REGBUS`, `REGBUS_STOP`, `GND_REGBUS`); `TS_to_LV` clearance 4 mm, priority 1; `TS_to_LV_Creepage` 4 mm (Electrical → Creepage Distance, internal layers ignored). 4 mm = FSG Table 5, 300–600 V, creepage coated. Closest TS to LV pad: 6.50 mm (T1.4/T1.6 to T1.3/T1.1). Unnetted TS pads (T1.5, J3.3/5/6) are outside the rules; nearest LV pad 6.50 mm / ≥ 10.3 mm
- [x] TS/LV spacing: conformal coating chosen (2026-12-11), so FSG Table 5 300–600 V coated row applies: 3.0 mm clearance, 4.0 mm creepage (rules set to 4 mm). Closest TS–LV pad pair 7.88 mm (R32.1 to TP18.1)
- [ ] Pick the conformal coating and note how it is applied/masked (connectors, test points); EV4.3.6: solder resist is not a coating
  - **2026-12-12: both slots are no longer on the PCB** (present in the 00:32 read, gone at 01:15). Coated, the 4 mm rule still passes without them (closest TS–LV pads 6.5 mm, T1); removed on purpose (confirmed 2026-12-12), so the conformal coating is required
  - Slots added 2026-12-02 (free non-plated slot pads, 2 mm wide): T1 23.3 mm, U8 21.3 mm. Computed creepage around them (shapely shortest path, pad copper outlines): T1 19.1 mm, U8 19.0 mm, both just under 20 mm. Board-wide, 303 TS–LV pad pairs are under 20 mm, most by a direct path that no slot crosses (closest R32.1 to TP18.1, 7.88 mm). Coated (4 mm) every pair passes
- [x] TS and LV areas marked and outlined on the silkscreen, both sides (EV 4.3.6, 2026-12-15)
- [x] J5 (UART) placed and wired on `MCU_STM32` 2026-12-12 (compiled, 0 errors)
- [x] J5 imported and placed 2026-12-12 (pads read back: 1 GND, 2 `UART_RX`, 3 `UART_TX`; both GND planes clear its pads)
- [ ] Set USART1 on PA9/PA10 in CubeMX
- [ ] Check LCSC stock for SOIC-8 `TCAN1462VDRQ1` before v2

Current sensor (see [Open items](#open-items)):

- [ ] Read the TS cable type from its jacket printing
- [ ] Get FSUK's written confirmation of the cable-insulation argument (before freezing the layout)
- [ ] Megger and hipot the cable-through-sensor assembly
- [ ] Bench calibration, both channels, both directions
- [ ] Fault-injection test for every row of the fault table, SDC opens in under 500 ms

Isolation transformer:

- [ ] Ask the ESA whether a Functional-insulation barrier (SM91502AL) is accepted, or switch to HMU1228NL

Firmware:

- [ ] BQ79600-Q1 SPI driver and stack readout
- [ ] Limit checks, fault latch, `AMS_OK_MCU` and `CHG_EN` control (both default low until checks pass)
- [ ] IWDG in hardware mode (option byte `IWDG_SW = 0`), ~100–200 ms timeout, kicked only from the main loop
- [ ] Current sensor startup zero check and per-sample fault checks
- [ ] SoC estimation
- [ ] Balancing control (only while `BAL_EN_N` reads low, debounced, and the conditions in [Balancing switch](#balancing-switch) pass)
- [ ] CAN1 telemetry and CAN2 summary messages
