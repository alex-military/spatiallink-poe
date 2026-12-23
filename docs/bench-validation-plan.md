# Rev 1.0 Bench Bring-Up & Validation Plan

This checklist defines the staged, current-limited bring-up procedure for the first fabricated **SpatialLink PoE Core (Rev 1.0)** prototypes. Use the on-board test points (`TP1..TP16`) and verify each stage before moving to the next.

> **Safety Note:** Keep `SW1` and `SW2` in the **`OFF`** position during initial bring-up. When probing the isolated DAC domain (`TP6`, `TP7`, `TP8`), connect the oscilloscope ground clip **only** to `GND_DAC_ISO` (`TP8`) — never bridge `GND` and `GND_DAC_ISO` with test equipment.

---

## Stage 0 — Pre-Power Inspection & Isolation Check

- [ ] Visual microscope inspection of fine-pitch packages (`U2` QFN-104, `U1` QFN-56, `U3` VQFN-32, `U9` SSOP-16) and polarized parts (`C29`, `C57/58/71/72`, `D2/5/7/9/11..13`, `LED1/2`).
- [ ] Verify continuity/throw direction of `SW1` and `SW2` against the bottom silkscreen legend.
- [ ] Check rail-to-`GND` resistance (no shorts) on: `+48V_EXT_BUS` (`TP12`), `+48V_PWR_BUS` (`TP13`), `+48V_LOCAL` (`TP1`), `PVDD` (`TP2`), `3V3` (`TP3`), `VDD_HP` (`TP4`), `VDD12_SW` (`TP14`).
- [ ] **Galvanic isolation check (unpowered):**
  - Resistance `GND` (`TP5`/`TP16`) ↔ `GND_DAC_ISO` (`TP8`) **`> 10 MΩ`**.
  - Resistance `3V3` (`TP3`) ↔ `3V3_DAC_ISO` (`TP7`) open circuit.

---

## Stage 1 — Current-Limited `48 V` Power-Up

Feed `48.0 V DC` into `J3` from a bench supply with current limit set initially to **`200 mA`**:

- [ ] Confirm idle draw is stable and no component heats abnormally.
- [ ] Measure `+48V_EXT_BUS` (`TP12`), `+48V_PWR_BUS` (`TP13`), and `+48V_LOCAL` (`TP1`) ≈ `48.0 V`.
- [ ] Capture **`U4` (`TPS54560`) soft-start / inrush waveform** on `TP1` and `TP2` (charging `~1950 µF` `PVDD` bank); verify monotonic rise to **`21.2 V ± 2%`** and no fuse stress on `F1`.
- [ ] Verify **`3V3` (`TP3`) = `3.30 V ± 2%`**.
- [ ] Verify **`VDD_HP` (`TP4`)** core rail and **`VDD12_SW` (`TP14`) ≈ `1.20 V`**.
- [ ] Verify isolated rails (referencing probe ground to `TP8`): **`+5V_DAC_ISO` (`TP6`) ≈ `5.0–5.2 V`** and **`3V3_DAC_ISO` (`TP7`) ≈ `3.30 V`**.
- [ ] Verify **`V_IN_SENSE` (`TP15`) ≈ `2.15 V`** at `48.0 V` input.
- [ ] Verify `SW1`/`SW2` behavior and reverse-polarity diode action (`U7`, `U8`, `U12`) on bench power supply.

---

## Stage 2 — Digital, USB-C & Ethernet Bring-Up

- [ ] Connect USB-C (`J8`) while powered from `48 V` (`VBUS` is intentionally NC); enter Joint Download Boot (`SW4` held + `SW3` reset) and confirm USB-Serial/JTAG enumeration.
- [ ] Flash minimal bring-up firmware; verify `I2C` response from `TAS5825M` (`0x4C`) and `SMI` discovery of `LAN9354I/ML`.
- [ ] Test `100BASE-TX` link establishment and packet transfer on both `J1` and `J2`.
- [ ] Verify **`PTP_1PPS`** pulse activity on **`TP9`** after connecting a PTP Grandmaster.

---

## Stage 3 — Audio Output & Thermal Validation

- [ ] Connect a `4 Ω` dummy load to `J6`; verify PBTL mono output, noise floor, and THD at progressive power steps up to `40 W` continuous.
- [ ] Perform thermal imaging / thermocouple logging on `U3` (`TAS5825M`), `U4` (`TPS54560`), `L1`, `L3..L6`, and `R60` inside an enclosed test volume.
- [ ] Test `AMP_FAULT` reporting and safe shutdown on short/over-temperature conditions.
- [ ] Test isolated DAC line-out (`J7`) connected to a mains-grounded amplifier or active subwoofer — confirm **zero audible hum / ground loop** and verify `2.1 Vrms` full-scale output.

---

## Stage 4 — Multi-Node Daisy-Chain Validation

- [ ] Assemble a minimum **2-node** (then **5-node**) chain over pure-copper Cat6 23 AWG (`SW1 = ON`, `SW2 = ON` on intermediate nodes; `SW2 = OFF` on the end node).
- [ ] Log voltage drop at the last node under idle and dynamic load.
- [ ] Measure inter-node `PTP_1PPS` skew (`TP9` across nodes) to confirm hardware Transparent Clock performance.
