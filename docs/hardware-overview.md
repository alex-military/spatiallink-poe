# Hardware Architecture — SpatialLink PoE Core (Rev 1.0)

This document summarizes the electrical and PCB design of the unified **SpatialLink PoE Core (Rev 1.0)** node (`100 × 100 mm`, 4-layer).

---

## 1. Power Entry, Ideal-Diode OR-ing & Telemetry

The power stage supports three `5.08 mm` keyed Euroblock connections (`J3`, `J4`, `J5`) alongside Passive PoE Mode B injection/extraction on `J1` and `J2`:

- **Bus Split & OR-ing:**
  - `+48V_EXT_IN` (`J3`) feeds **`+48V_EXT_BUS`** through ideal diode **`U7` (`LM5050MKX-1`) + `Q1` (`BSC050N10NS5`)**.
  - `J4` (bus out) and `J5` (auxiliary vertical power header) share `+48V_EXT_BUS` bidirectionally (`10 A max` rated).
  - **`U12` + `Q3`** separates `+48V_EXT_BUS` from **`+48V_PWR_BUS`**, preventing external power lines from drawing current back out of the `PoE IN` port.
  - `PoE IN` (`J1` → `F2` `3 A` → `SW1`) feeds `+48V_PWR_BUS` through **`U8` + `Q2`**.
  - `PoE OUT` (`J2`) is sourced from `+48V_PWR_BUS` via `SW2` → `F3` (`3 A`).
- **Protection & Monitoring:**
  - All three ideal-diode controllers include negative-kickback Schottky clamps (`D11..D13`, `S-LMBR1100FT1G`) and local ground isolation diodes (`D2`, `D5`, `D9`, `BAV21W`).
  - Bidirectional TVS diodes (**`SMBJ51CA`**, `D1`, `D3`, `D4`, `D8`) protect the 48 V rails against surges and transients.
  - Local power is fused by **`F1` (`3 A` time-lag)** into `+48V_LOCAL`.
  - A high-voltage divider with diode clamping (`D10`, `BAV99`) routes **`V_IN_SENSE`** to `U2` (`GPIO18`, `ADC1_CH2`) for bus-voltage telemetry.

---

## 2. Local Buck Power Tree

| Stage | Device | Input → Output | Key Design Parameters |
| :--- | :--- | :--- | :--- |
| **Amplifier Rail** | `U4` (`TPS54560DDAR`) | `+48V_LOCAL` → `PVDD` (`21.23 V`) | `f_sw ≈ 295 kHz`, UVLO `~28.6 V` start / `~26.0–26.8 V` stop, `~1950 µF` bulk + MLCC output bank |
| **Logic Rail** | `U5` (`TPS54202DDCR`) | `PVDD` (`21.23 V`) → `3V3` (`3.305 V`) | Feeds MCU I/O, Ethernet switch, amplifier DVDD, and isolated DAC primary side |
| **MCU Core Rail** | `U13` (`TLV62569DBVR`) | `3V3` → `VDD_HP` | Dedicated core buck controlled directly by `U2` (`EN_DCDC` / `FB_DCDC`) |

---

## 3. Networking & Hardware PTP (`U1`)

- **Switch:** Microchip **`LAN9354I/ML`** (QFN-56), 3-port 10/100 Ethernet switch with integrated **IEEE 1588v2 E2E/P2P hardware Transparent Clock**.
- **Clocking:** Dedicated `25 MHz` active CMOS oscillator (`Y1`, `SG-210STF`) enabled by the MCU; `U1` supplies the `50 MHz` `RMII_REF_CLK` to the MCU.
- **Timing & Control:** Management via **SMI (`ETH_MDC` / `ETH_MDIO`)** and hardware **`PTP_1PPS`** pulse routed directly to `U2` (`GPIO3`).
- **Magnetics & ESD:** Dual **`H1102NLT`** 1:1 isolation transformers (`T1`, `T2`) placed `15.7 mm` from the shielded RJ45 jacks (`J1`, `J2`), Bob Smith terminations (`75 Ω + 1 nF / 2 kV`), chassis RC coupling, and **`4 × USBLC6-2SC6`** data-line ESD arrays (`U16..U19`) with floating local bypass caps to preserve TX swing.

---

## 4. Microcontroller Subsystem (`U2`)

- **MCU:** **`ESP32-P4NRW32X`** (QFN-104, `32 MB` integrated PSRAM, **no Wi-Fi/BT radio** to simplify EMC/RED compliance).
- **Storage & Clock:** External `16 MB` QSPI Flash (`U14`, `W25Q128JVSIQ`) and `40 MHz ±10 ppm` crystal (`Y2`).
- **USB-C Programming / Debug (`J8`):** Native USB Full-Speed interface via `22 Ω` series resistors and ESD array `U15` (`USBLC6-2SC6`). **`VBUS` is intentionally left unconnected (NC)** to eliminate back-feeding; power the board from `48 V` during flashing and debugging.
- **Control & Audio I/O:** Dedicated `I2S` bus with `33 Ω` source series resistors driving `U3` and `U9` in parallel; dedicated `I2C` bus for `U3` (`0x4C`); hardware `AMP_PDN`, `AMP_FAULT`, and `DAC_XSMT` control lines with safe boot-time pull resistors.

---

## 5. Class-D Audio Amplifier (`U3`)

- **Device:** TI **`TAS5825MRHBR`**, configured in **post-filter PBTL mono** mode (`OUT_A+/B+` and `OUT_A-/B-` paralleled after `4 × 10 µH` shielded power inductors, `SWPA8040S100MT`).
- **Power Delivery:** `PVDD = 21.2 V` with `4 × 470 µF / 35 V` electrolytic + low-ESR MLCC bank (`~1950 µF` total). Rated for **`40 W` continuous / `~50 W @ 1% THD`** into `4 Ω` (`~25 W @ 1% THD` into `8 Ω`).
- **Speaker Output (`J6`):** Vertical keyed **`3.81 mm`** Euroblock (`J6.1 = SPK_OUT_P`, `J6.2 = SPK_OUT_N`) — mechanically incompatible with the `5.08 mm` `48 V` power connectors.

---

## 6. Galvanically Isolated Subwoofer Line-Out

To prevent ground loops when connecting to mains-powered active subwoofers, the entire line-out stage sits in an isolated domain (`~1 kV` **functional** isolation, not mains safety isolation):

- **Data Barrier:** Quad-channel digital isolator **`U9` (`ISO7740FDBQR`)** with default-low fail-safe outputs.
- **Power Barrier:** Ferrite-filtered `3V3` → **`U10` (`B0305XT-1WR3`)** isolated DC-DC converter → preload resistor (`270 Ω`) & bulk filter → ultra-low-noise LDO **`U11` (`TPS7A2033PDBVR`)** → `3V3_DAC_ISO`.
- **DAC & Output Filter:** **`U6` (`PCM5102APW`)** → passive RC reconstruction filter (`470 Ω` / `2.2 nF` C0G/NP0 / `100 kΩ`) → `J7` (`LINE_OUT_L / GND_DAC_ISO / LINE_OUT_R`, `2.1 Vrms` ground-centered).

---

## 7. PCB Stackup & Signal Integrity Highlights

- **Dimensions & Finish:** `100.0 × 100.0 mm`, 4-layer **`JLC04161H-3313`**, **`1 oz` outer / `0.5 oz` inner copper**, **`ENIG`** finish (flat pads for `0.35 mm` pitch QFN-104), `0.30 mm` minimum via drill (`494` total vias), **100% single-sided Top SMT** (`287` parts: `271` BOM + `16` test points).
- **Planes & Isolation Moat:** Unbroken internal `GND` plane (`L2`) beneath all high-speed signals (`0` signal traces on `L2`). A continuous **`2.00 mm` 4-layer keepout moat** isolates `GND_DAC_ISO` / `3V3_DAC_ISO` from the primary domain — only `U9` and `U10` span the barrier.
- **High-Speed Routing:** All four PHY-side Ethernet differential pairs are impedance-controlled (`0.127 mm` @ `1 oz` outer) and length-matched to **`0.0000 mm` skew**; USB Full-Speed pairs matched to `≤ 0.0004 mm`; switching nodes (`SW`, `BOOT`, `FB`) stay strictly on Top Layer with `0` vias.
- **Thermal Paths:** Dedicated thermal via arrays under the exposed pads of `U1` (`9` vias), `U2` (`16` vias), `U3` (`9` vias), and `U4` (`4` vias).
