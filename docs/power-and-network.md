# Power Distribution, Daisy-Chain Topology & Safety

## 1. Branch Scaling Limits

Choose the power distribution strategy according to the number of nodes on each branch:

| Distribution Mode | Recommended Limit | Notes |
| :--- | :--- | :--- |
| **Passive PoE (Cat6 23 AWG pure copper)** | **5 nodes rec. (6 max) / branch** | Limited by RJ45 contact rating (`~3.0 A` max per pair) |
| **Auxiliary 48 V Euroblock Bus (`J3`/`J4`/`J5`)** | **Up to 12 nodes / branch** | `10 A max` PCB bus rating; use external branch fusing near PSU |
| **LAN-Only Daisy-Chain (local PSU per node)** | **32+ nodes (PTP)** | Hardware Transparent Clock minimizes per-hop timing drift |

For larger multi-channel rooms (e.g., `7.1.2`, `7.1.4`, `9.1.4`, `9.1.6`), split the room into **2 or 3 parallel PoE branches** fed from a single central Ethernet switch and fused 48 V DC power supply distribution block.

---

## 2. Passive PoE Mode B Pinout

`J1` (**ETH1 / PoE IN**) and `J2` (**ETH2 / PoE OUT**) carry Passive 48 V DC on the spare twisted pairs:

| RJ45 Pins | Function |
| :--- | :--- |
| `1, 2` | Ethernet data pair A (`TX/RX`) — Auto-MDIX |
| `3, 6` | Ethernet data pair B (`RX/TX`) — Auto-MDIX |
| `4, 5` | **`+48 V DC`** (fused at `3 A` via `F2` / `F3`) |
| `7, 8` | **`GND`** (DC return) |

> **Warning — Non-Standard Passive PoE:** This board uses **Passive 48 V DC PoE (Mode B)**, which is **not** IEEE 802.3af/at/bt compliant. Never enable `SW1` or `SW2` when connected to standard non-PoE Ethernet equipment. Always ship and store nodes with `SW1` and `SW2` in the **OFF** position.

---

## 3. PoE Switch Matrix (`SW1` / `SW2`)

| `SW1` (`PoE IN`) | `SW2` (`PoE OUT`) | Operating Mode |
| :---: | :---: | :--- |
| `OFF` | `OFF` | **48 V Bus Only (No PoE):** Data only on `J1`/`J2`; node powered via `J3` or `J5` |
| `ON` | `OFF` | **PoE In — End Node:** Last node of a PoE branch (no power sent downstream) |
| `OFF` | `ON` | **48 V Bus → PoE Out:** Head node injecting local `48 V` from `J3`/`J5` into `J2` |
| `ON` | `ON` | **PoE Pass-Through:** Intermediate node powered by `J1` and forwarding PoE to `J2` |

*(Always confirm physical switch throw direction with a multimeter during initial prototype bring-up before connecting standard Ethernet gear.)*

---

## 4. Power Supply & Safety Guidelines

- **Recommended PSU Voltage:** Use a certified, regulated **`48–50 V DC`** power supply. **Do not exceed `50.0 V DC`** to keep continuous operating voltage strictly below the `SMBJ51CA` TVS stand-off rating (`V_RWM = 51.0 V`) and preserve headroom below the `TPS54560` `60 V` maximum input rating.
- **External Branch Protection:** Local fuses (`F1`, `F2`, `F3`, `3 A` time-lag) protect the node electronics and PoE pairs. When using a high-power central 48 V supply (`> 200 W`), protect **each outgoing branch** with a dedicated external fuse or eFuse at the distribution block.
- **Single-Point Grounding (PE):** If using a Class-I DC power supply, bond `V-` to Protective Earth (PE) at **one point only** (at the PSU) to avoid ground loops across the installation.
- **Keyed Connectors:** Power connectors (`J3`, `J4`, `J5`) use **`5.08 mm`** Euroblocks, while the speaker output (`J6`) uses a **`3.81 mm`** Euroblock — physically preventing accidental cross-plugging.
- **Polarity & Hot-Plug:** Although `U7`, `U8`, and `U12` provide ideal-diode reverse-polarity protection, avoid reverse-polarity hot-plugging onto an already energized `48 V` bus.
- **Isolated Mounting Hole:** The bottom-left mounting hole near the DAC corner (`Ø 3.2 mm` NPTH) sits inside the isolated `DAC_ISO` zone. When mounting inside a metallic enclosure, use **nylon standoffs / screws** on that corner to preserve galvanic separation.
- **Functional Isolation Only:** The `PCM5102A` DAC isolation barrier (`~1 kV` functional rating) is intended strictly to eliminate audio ground loops — it is **not** reinforced mains safety isolation.
