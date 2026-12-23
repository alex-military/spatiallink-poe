<p align="center">
  <img src="assets/spatiallink_poe_logo.png" alt="SpatialLink PoE Logo" width="120" />
</p>

<h1 align="center">SpatialLink PoE</h1>

<p align="center">
  <strong>One-Wire 48V Passive PoE &amp; IEEE 1588v2 PTP Spatial Audio System — Core Node Rev 1.0</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Hardware_License-CERN--OHL--S--2.0-blue.svg" alt="CERN-OHL-S v2" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/Docs%20%26%20FW_License-MIT-green.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/PCB-4--Layer%20100x100mm%20ENIG-0b5394.svg" alt="4-Layer 100x100mm ENIG" />
  <img src="https://img.shields.io/badge/Status-Rev%201.0%20Audit%20Complete-orange.svg" alt="Status: Rev 1.0 Audit Complete" />
  <a href="https://github.com/sponsors/alex-military"><img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" /></a>
  <a href="https://ko-fi.com/Z8L52A8URQ"><img src="https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white" alt="Support on Ko-fi" /></a>
</p>

---

> [!WARNING]
> **Rev 1.0 Hardware Design Complete — Prototyping & Bench Validation Pending (Do Not Order Yet)**
>
> This hardware design has completed full schematic and 4-layer PCB audits (`0` physical DRC errors, `0` ratlines, `100%` schematic↔PCB netlist parity), but physical prototypes have **not yet been fabricated or bench-tested**. Please wait for Rev 1.0 bench validation results before ordering boards.

---

## 3D Preview — Core Node Rev 1.0

| Top View (100% Single-Sided SMT) | Bottom View (Legend & Switch Matrix) |
| :---: | :---: |
| ![SpatialLink PoE Core Rev 1.0 Top 3D Render](hardware/images/pcb_3d_top.png) | ![SpatialLink PoE Core Rev 1.0 Bottom 3D Render](hardware/images/pcb_3d_bottom.png) |

---

## System Overview

**SpatialLink PoE** is an open-hardware, unified **active loudspeaker / subwoofer node** designed to scale seamlessly from a simple **2-channel stereo** setup all the way up to **32+ channels** — originally conceived for both **multiroom / whole-home distributed audio** and scalable multi-channel spatial audio installations (7.1.2, 7.1.4, 9.1.4, 9.1.6, and 32+ channels).

A single **Cat6 cable** carries both **10/100 Ethernet audio/PTP synchronization** and **48 V DC Passive PoE** (Mode B) in a daisy-chain topology — up to **5 recommended (6 max) satellites per branch**, or larger runs via the auxiliary 48 V Euroblock bus. Every node is built around the unified **SpatialLink PoE Core** board (`100 × 100 mm`, Rev 1.0) and can operate as a satellite/center speaker, an isolated subwoofer DAC interface, or both simultaneously via software configuration.

```text
+---------------------------------------------------------------------------------+
| SpatialLink PoE — Unified Core Node Rev 1.0 (100 x 100 mm, 4-Layer)             |
|                                                                                 |
|  [J1 / J2 RJ45] --> [T1/T2 H1102NLT] --> [U1 LAN9354I/ML] (IEEE 1588v2 TC)      |
|        |              + 4x USBLC6-2SC6         | RMII (50 MHz) + SMI + 1PPS     |
|        | (Passive PoE 48V IN/OUT)              v                                |
|        v                                 [U2 ESP32-P4NRW32X] --> [J8 USB-C]     |
|  [48V Bus: J3 / J4 / J5]                       | I2S (33R) + I2C (0x4C)         |
|        |                                       +--> [U3 TAS5825MRHBR] --> [J6]  |
|        v                                       |     (PBTL @ 21.2V, 3.81 mm)    |
|  [3x Ideal Diodes: U7, U8, U12]                +--> [U9 ISO7740F] (2mm moat)    |
|        |                                                 |                      |
|        v (+48V_LOCAL, F1 3A)                        [U10 B0305XT-1WR3]          |
|  [U4 TPS54560] -> PVDD (21.2V) -> [U5 TPS54202] -> 3V3   | -> [U11 TPS7A2033]   |
|                                                     [U6 PCM5102APW] --> [J7]    |
+---------------------------------------------------------------------------------+
```

---

## Hardware Specifications (Rev 1.0)

| Subsystem | Specification |
| :--- | :--- |
| **Form Factor & Stackup** | `100 × 100 mm`, 4-layer `JLC04161H-3313` (`1 oz` outer / `0.5 oz` inner, **ENIG**, `0.30 mm` min via drill, 100% single-sided Top SMT) |
| **MCU (`U2`)** | **ESP32-P4NRW32X** (QFN-104, 32 MB PSRAM, **no Wi-Fi/BT radio** for simpler RED/EMC compliance), external 16 MB QSPI Flash (`W25Q128JVSIQ`), `40 MHz` crystal, dedicated core buck (`U13` `TLV62569`), hardware PTP EMAC timestamping, native USB-C `J8` (`VBUS = NC` anti-backfeed) |
| **Ethernet Switch (`U1`)** | **LAN9354I/ML** (QFN-56) 3-port 10/100 switch with **IEEE 1588v2 hardware E2E/P2P Transparent Clock**, `PTP_1PPS` output → `GPIO3`, SMI management (`MDC`/`MDIO`), `25 MHz` active oscillator (`Y1`), `H1102NLT` magnetics + `4 × USBLC6-2SC6` data-line ESD, all 4× Ethernet diff pairs calibrated to `0.0000 mm` skew |
| **Class-D Amplifier (`U3`)** | **TAS5825MRHBR**, I2S digital input, I2C `0x4C`, post-filter **PBTL mono** (`4 × 10 µH` inductors), `PVDD = 21.2 V` (`~1950 µF` bulk + MLCC), `40 W` continuous / `~50 W @ 1% THD` into `4 Ω`, keyed `3.81 mm` vertical Euroblock `J6` (`J6.1 = SPK_OUT_P`, `J6.2 = SPK_OUT_N`) |
| **Isolated Sub Line-Out** | **ISO7740FDBQR** (`U9`) + **B0305XT-1WR3** (`U10`) + **TPS7A2033PDBVR** (`U11`) + **PCM5102APW** (`U6`) → `J7` (`LINE_OUT_L / GND_DAC_ISO / LINE_OUT_R`), `2.1 Vrms`, `~1 kV` functional galvanic isolation across a continuous **`2.00 mm` 4-layer keepout moat** |
| **Power & Protection** | `48–50 V DC` nominal (recommended `≤ 50.0 V` below `SMBJ51CA` `V_RWM = 51 V`), Passive PoE Mode B (`3 A` max, `F2`/`F3` + `SW1`/`SW2` isolate switches), auxiliary `5.08 mm` Euroblock bus (`J3`/`J4`/`J5`, `10 A max` rated), **3× `LM5050MKX-1` + `BSC050N10NS5`** ideal diodes (`U7`, `U8`, `U12`) with Schottky kickback clamps (`D11..D13`), bidirectional `SMBJ51CA` TVS (`D1`, `D3`, `D4`, `D8`), `V_IN_SENSE` ADC telemetry on `GPIO18` |
| **Local Buck Regulators** | **`U4` TPS54560DDAR** (`48 V → 21.23 V PVDD`, UVLO `~28.6 / 26.0–26.8 V`, `f_sw ≈ 295 kHz`) → **`U5` TPS54202DDCR** (`21.2 V → 3.305 V`) → **`U13` TLV62569DBVR** (`3.3 V → VDD_HP`) |

> **Important Note on Passive PoE:** Passive 48 V DC PoE (Mode B) is **not** IEEE 802.3af/at/bt compliant. Always keep `SW1`/`SW2` set to **OFF** when connecting standard Ethernet equipment without PoE.

---

## Three Unified Software Operating Modes

No hardware jumpers or switches are needed to select a node's role — `I2S_DOUT` drives `U3` (`TAS5825M`) and `U9` (`ISO7740F`) in parallel:

| Mode | `GPIO6` (`AMP_PDN`) | `GPIO8` (`DAC_XSMT`) | Behavior |
| :--- | :---: | :---: | :--- |
| **1. Satellite / Center** | `HIGH` | `LOW` | Amplified PBTL mono speaker output on `J6` (`PCM5102A` muted) |
| **2. Subwoofer Only** | `LOW` | `HIGH` | `TAS5825M` powered down (`~0 W`), isolated `2.1 Vrms` line-out on `J7` (or `4.2 Vrms` differential) |
| **3. Dual (Center + Sub)** | `HIGH` | `HIGH` | I2S `L` slot amplified on `J6` (Center), I2S `R` slot decoded on `J7` (`LINE_OUT_R` / `GND_DAC_ISO`) to active Sub LFE |

---

## Hardware Files

| File | Description |
| :--- | :--- |
| [`hardware/SpatialLink_PoE_Core_Rev1.0_Schematic.pdf`](hardware/SpatialLink_PoE_Core_Rev1.0_Schematic.pdf) | Complete Rev 1.0 schematic (PDF) |
| [`hardware/SpatialLink_PoE_Core_Rev1.0.epro2`](hardware/SpatialLink_PoE_Core_Rev1.0.epro2) | Full EasyEDA Pro project archive (schematic + 4-layer PCB) |
| [`hardware/SpatialLink_PoE_Core_Rev1.0_BOM.csv`](hardware/SpatialLink_PoE_Core_Rev1.0_BOM.csv) | Bill of Materials (85 unique LCSC parts, 271 SMT/THT components) |

### PCB Fabrication Notes (Recommended)

- **Stackup:** `JLC04161H-3313` (4-layer, `1.6 mm` thickness)
- **Copper weight:** **`1 oz` outer / `0.5 oz` inner** (Ethernet `100 Ω` diff pairs at `0.127 mm` width are tuned for `1 oz` outer copper)
- **Surface finish:** **`ENIG`** (flat pads for `ESP32-P4NRW32X` QFN-104 `0.35 mm` pitch)
- **Min via drill:** `0.30 mm` (`494/494` vias `≥ 0.300 mm`)
- **Assembly:** 100% single-sided Top SMT (`271` BOM components across `85` unique part values + `16` test points).
- **Note on flashing:** `J8` USB-C `VBUS` is intentionally left **NC** to prevent back-feeding. Supply `48 V` to the board during USB flashing/debugging.

---

## Documentation

- [`docs/architecture.md`](docs/architecture.md) — System architecture, scaling (stereo to 32+ channels), and unified node modes
- [`docs/hardware-overview.md`](docs/hardware-overview.md) — Hardware subsystem design, power tree, isolation moat, and PCB stackup
- [`docs/power-and-network.md`](docs/power-and-network.md) — Daisy-chain topology, Passive PoE Mode B pinout, switch matrix & safety guidelines
- [`docs/bench-validation-plan.md`](docs/bench-validation-plan.md) — Staged Rev 1.0 bench bring-up & validation checklist

> *Detailed firmware, clock-tracking, and calibration software documentation will be published following Rev 1.0 hardware validation.*

---

## Roadmap

- [x] Rev 1.0 schematic design & full datasheet/netlist audit
- [x] 4-layer PCB layout (`100 × 100 mm`, `0` physical DRC errors, `0` ratlines, `2.0 mm` DAC isolation moat)
- [x] BOM & 4-layer DFM optimization for single-sided SMT manufacturing
- [ ] Fabricate & assemble first Rev 1.0 prototypes
- [ ] Bench validation: `U4` soft-start/inrush (`TP1`/`TP2`), thermals, DAC isolation hipot, `LAN9354` SMI + `PTP_1PPS` lock
- [ ] ESP-IDF firmware: `LAN9354` driver, EMAC PTP hardware timestamping, I2S PLL tracking, DSP PEQ/delay profiles
- [ ] Multi-node daisy-chain latency, jitter & acoustic validation
- [ ] Publish validated Rev 1.0 production release (verified Gerbers, BOM & CPL) and firmware/DSP documentation

---

## Support the Project

If you find **SpatialLink PoE** interesting and want to support hardware prototyping, bench testing, and ongoing open-hardware development:

<p>
  <a href="https://github.com/sponsors/alex-military" target="_blank">
    <img src="https://img.shields.io/badge/Sponsor-GitHub-30363D?style=for-the-badge&logo=GitHub-Sponsors&logoColor=EA4AAA" alt="Sponsor on GitHub" height="36" />
  </a>
  &nbsp;
  <a href="https://ko-fi.com/Z8L52A8URQ" target="_blank">
    <img src="https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" height="36" />
  </a>
</p>

---

## Open-Source Licensing

- **Hardware** (schematics, PCB layout, BOM, `.epro2`, renders): [**CERN Open Hardware Licence Version 2 — Strongly Reciprocal (`CERN-OHL-S-2.0`)**](LICENSE)
- **Software, Firmware & Documentation**: [**MIT License**](LICENSE-MIT)
