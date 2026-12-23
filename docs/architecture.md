# System Architecture

## 1. Vision & Scalability

**SpatialLink PoE** is an open-hardware distributed audio platform built around a single unified active node: **SpatialLink PoE Core**. Instead of running dedicated speaker wire and mains power to every enclosure, each node receives both **networked audio / timing** and **48 V DC power** over a single pure-copper Cat6 cable in a daisy-chain topology.

The architecture is designed to scale seamlessly without changing the node hardware:

- **2-channel stereo** — A pair of active nodes fed from a standard Ethernet switch.
- **Multiroom / whole-home distributed audio** — Independent rooms or zones sharing a unified LAN backbone with synchronized playback.
- **Multi-channel spatial audio** — Home cinema and immersive audio layouts including **7.1.2, 7.1.4, 9.1.4, 9.1.6**, and **32+ channel** installations.

---

## 2. One-Wire Daisy-Chain Principle

Every **SpatialLink PoE Core** node integrates a 3-port 10/100 Ethernet switch with **IEEE 1588v2 hardware Transparent Clock (E2E/P2P)** support and passive 48 V DC pass-through switches (`SW1` / `SW2`):

- **Port 1 (Internal):** Connects to the local `ESP32-P4NRW32X` EMAC via RMII (`50 MHz`) plus a dedicated `PTP_1PPS` timing pulse.
- **Port A (`J2`):** Downstream Ethernet + selectable Passive PoE OUT.
- **Port B (`J1`):** Upstream Ethernet + selectable Passive PoE IN.

Because hardware timestamping compensates for residence time inside each switch hop, nodes can be chained across a room with minimal timing drift while keeping cable runs minimal.

---

## 3. Unified Node Operating Modes

A single Rev 1.0 hardware board serves every role in the system with no physical jumpers or audio switches — the digital audio stream feeds both the Class-D amplifier and the galvanically isolated DAC in parallel:

| Mode | Active Output | Typical Role |
| :--- | :--- | :--- |
| **1. Satellite / Center** | `J6` PBTL Class-D speaker output (`PCM5102A` muted) | Full-range / compact passive cabinet (`4–8 Ω`) |
| **2. Subwoofer Only** | `J7` isolated line-out (`TAS5825M` powered down) | Active mains-powered subwoofer (eliminates ground loops) |
| **3. Dual (Center + Sub)** | `J6` (I2S `L`) + `J7` (I2S `R`, isolated) | Combined center speaker and active subwoofer feed on one node |

---

## 4. Audio Master Concept (High-Level)

At the system level, SpatialLink PoE nodes operate as networked audio endpoints synchronized to an external **IEEE 1588v2 PTP Grandmaster** over a standard Gigabit/Fast Ethernet LAN:

- **Option A — Dedicated AoIP Host / Bridge:** A network host or audio processor feeding multi-channel streams over Ethernet with hardware PTP timing.
- **Option B — Linux Host + DSP Pipeline:** An embedded SBC or PC running a multi-channel DSP engine and a PTP Grandmaster (`linuxptp`) to route stereo, multiroom, or multi-channel cinema sources to each node.

> **Publication Scope:** Detailed firmware architecture, clock-tracking algorithms, calibration workflows, and node control protocols will be published following Rev 1.0 hardware fabrication and bench validation.
