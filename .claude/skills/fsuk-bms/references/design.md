# BMS-Master design facts (sources: BMS-Master/README.md)

## Schematic structure
- `Top.SchDoc` holds sheet symbols only. Sheets: MCU_STM32, Power, CAN (one file placed twice: CAN1, CAN2), Stack_Interface, Current_Sense, Connectors, Charger, AMS_SDC.
- Net scope Hierarchical, Higher Level Names Take Priority, designators `$Component_$RoomName` (`U5_CAN1`).
- Harnesses only for grouped logic signals between two sheets: `CAN_MCU` (TXD, RXD), `BQ97600_SPI`, `ISENSE_ADC`, `SWD`. Pairs and single signals use ports. Power: global ports `+12V`, `+6V94`, `+5V`, `+3V3`, `GND`, `+5V_REGBUS`, `GND_REGBUS`.
- Diff pairs end `_P`/`_N` with directives: `CAN_P/N`, `COMH_P/N`, `ISO_COMH_P/N`; Top labels `CAN1_P/N`, `CAN2_P/N`. Compiled pairs: CAN1, CAN2, COMH, ISO_COMH.
- Style: dashed box per block, short title (FontID 5), short notes; inputs left, outputs right; every used MCU pin has a stub + CubeMX-name net label; unused pins no-ERC. Every R/C has an LCSC code.
- Test points TP1-20 (Keystone 5015, C2906768): Power TP1-5 (+12V, +6V94, +5V, +3V3, GND), MCU TP6-15 (BQ SPI, NFAULT, SPI_RDY, MCU_NRST, BAL_EN_N, CHG_EN, GND), Current_Sense TP16-17 (ISENSE_HI/LO), AMS_SDC TP18 (AMS_OK), CAN TP19-20. None on crystal nets, TS side, Reg Bus or SWD.
- Compile: no errors; expected warnings are multiple net names (hierarchy) and no driving source on crystal nets.

## Parts and decisions
- MCU STM32G474RBT6 LQFP64 (128 KB flash; was RET6 until 2026-12-16, out of stock at JLC), LCSC C529413, 170 MHz. Symbol name still STM32G474RET6. X1 SCTF SX5A20.000F2010F30G (C5830635), 5032, 20 MHz, CL 10 pF, ESR 40 ohm; load caps 12 pF C0G CL05C120JB5NNNC (C26406). gmcrit 0.57 mA/V vs HSE Gm 1.5 mA/V (AN2867, DS12288 Table 41). NRST 10k pull-up + 100 nF (DS12288 Fig. 27); reset button XKB TS-1187A-B-A-B (C318884). BOOT0 10k pull-down. Balancing switch SSSS811101 on BAL_EN_N (10k pull-up, 100 nF).
- Pins: PA12/PA11 CAN1 TX/RX, PB13/PB12 CAN2 TX/RX, PA13/PA14/PB3 SWD, PA4 BQ_nCS, PA5/6/7 SPI1, PB0 BQ_NFAULT (EXTI0), PA3 (pin 17) BQ_SPI_RDY (was PB1, moved 2026-12-11), PC1/PC3/PA1 (pins 9/11/13) ISENSE HI/LO/SUPPLY (ADC1 IN7/IN9/IN2, moved 2026-12-11), PB5 CHG_EN (pin 58), PC7 AMS_OK_MCU, PC8 BAL_EN_N. FDCAN 500 kbit/s; SPI1 mode 0, 5.3 MHz.
- Power: LV_IN 11-16 V -> 1 A slow fuse 0452001.MRL -> SS34 -> SMBJ16A TVS -> buck TPS62933F 6.94 V (R_FBT 76.8k, worst case 6.69-7.21 V, 2x 47 uF; one cap oscillated at 9 V in sim) -> TLV76150 (+5V, 175 mA) and TLV76133 (+3V3, 58 mA), 2.2 uF in/out (TLV761: C_OUT 1-220 uF, C_IN >= 0.47 uF effective). Power LEDs KT-0603R (C2286) via R39 10k / R40 4.7k / R41 3.3k / R42 1.5k, ~1 mA each.
- CAN: TCAN1042V-Q1 SOIC-8 (v2: TCAN1462V-Q1 if stock), VCC +5V 4.7 uF + 100 nF, VIO +3V3 100 nF, STB 0R to GND. Split termination 2x 60.4R 1206 (C57572) + 4.7 nF (C84705), fit only at a bus end; 20 pF bus caps; TVS PESD2CAN24T-QR (C28933048) at J1.
- Current sensor LEM DHAB S/124 (ch1 +-75 A, ch2 +-500 A, ratiometric 5 V). 12k/18k dividers (x0.6), 22 nF input, 100 nF at the ADC pin, supply on a third channel. ESD PESD5V0L2BT (C46956345). Fault checks in README (T 11.9, EV 5.8.x).
- Stack: BQ79600-Q1 over SPI, COMH filter + ESD, SM91502ALE transformer (same part on BMS-Module). COMLP/COMLN unconnected (R29 removed, SLUAA16A 1.5). T1 pin 5 floating on purpose (tying it to LV GND bridges TS/LV, EV 1.2.1 / 4.3.1). Isolation acceptance: ask the ESA.
- Charger: CHG_EN -> 330R -> PC817 pulls REGBUS_STOP (low = charger stops).
- AMS_SDC: AMS_OK_MCU -> Q2 AO3400A level shift -> Q1 AO3401A high side -> 12 V AMS_OK; low opens the SDC. Q1 drain goes straight to J1 pin 3: R36 (2K2) removed 2026-12 after the SDC team discussion.
- Connectors: J1 Micro-Fit 3.0 2x8 RA (changed 2026-12-12: 1 LV_IN, 3 AMS_OK, 7/15 CAN1 N/P, 8/16 CAN2 N/P, 10 +5V, 12 ISENSE_LO, 13 ISENSE_HI, GND on 2, 4, 5, 6, 9, 11, 14; no spares); J2 Micro-Fit 2-pin (daisy chain, TS); J3 RJ12 DS1133-S60BPX (Reg Bus, TS; pins 3/5/6 unused); J4 2x5 1.27 mm SWD. TS/LV spacing: EV 4.3.5-4.3.6, Table 5.

## PCB (BMS-Master-PCB.PcbDoc)
- 4 layers, 1.586 mm: outer 35 um, inner 15.2 um, prepreg 0.210 mm (er 4.4), core 1.065 mm (er 4.6). Int2 is named PWR. Rules and JLCPCB comparison: README To do -> PCB; clearance matrix in altium.md. TS rules (2026-12-02): net class TS = ISO_COMH_P/N, +5V_REGBUS, REGBUS_STOP, GND_REGBUS; TS_to_LV clearance 4 mm (pri 1) and TS_to_LV_Creepage 4 mm (Electrical -> Creepage Distance, ignore internal layers), FSG Table 5 300-600 V coated row. Conformal coating chosen 2026-12-11. Unnetted TS pads (T1.5, J3.3/5/6) not covered.
- Rooms CAN1/CAN2 (CAN1 copied from CAN2 with Copy Room Formats).

## Open items (README Progress has the live list)
- TCAN1042VDQ1 (C1544495) low stock. Confirm Keystone 5015 land pattern. Order J3 RJ12 (C77859).
- v2: COML ring connector, external watchdog TPS3431, SDC readback, heartbeat AMS_OK.
- Bench tests (ripple < 0.4 mV, buck at 9 V, hot-plug), PCB layout and routing, SDC-team and ESA questions, firmware (BQ79600 driver, fault latch, IWDG, ISENSE checks, SoC, balancing, CAN).
- Notes on Stack_Interface are the user's reminders, not tasks.
