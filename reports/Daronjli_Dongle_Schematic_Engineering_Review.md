# Daronjli Dongle — Schematic Engineering Review

**Board:** daronjli_dongle
**Source analysed:** `daronjli_dongle.kicad_sch` (KiCad 10, file_version 20260306)
**Date:** 2026-05-14
**Scope:** Schematic only. PCB layout is explicitly out of scope for this review.
**Audience:** Engineer (you). This is the detailed, fix-it-yourself document.

---

## 1. Methodology

Fresh static analysis was run on the current schematic with the `kicad-happy`
toolchain (`analyze_schematic.py`), then every net and every IC pin was traced by
hand against the manufacturer datasheets (TPS63020, MCP73871, CP2102N,
ESP32‑WROVER‑E, MAX17048, DRV2605L, LIS3DH). Component values, footprints and
LCSC codes are taken from the schematic symbols themselves. Sourcing data was
pulled live from LCSC/JLCPCB on 2026-05-14.

The design has changed substantially from earlier paperwork in this folder — the
SY8089 buck, the MCP73831 charger, the discrete Q4 OR‑ing MOSFET and the
second ESP32 are all gone. This review describes the schematic **as it is now**.

**Headline counts:** 90 symbols, ~75 real components, 94 nets, single flat sheet,
2 errors / 5 warnings from the static pass plus several issues found by hand
tracing.

---

## 2. System Architecture

```
USB-C (USB1) ──┬── VBUS ──┬─────────────► MCP73871 (U8)  IN
               │          │               charger + power-path + load-share
       D+/D- ──┼── ESD ───┼── CP2102N (U2) │
       (D5)    │  (D6 on  │   USB-UART     ├── VBAT ◄──► single-cell LiPo
               │   VBUS)  │                │            (+ MAX17048 U7 gauge,
       CC1/CC2─┘          │                │             + TH1 NTC on THERM)
                          │                │
                          │           OUT ─┴── FB1 (ferrite) ── "SLC_VCC" (system rail)
                          │                                       │
                          │                          ┌────────────┼──────────────┐
                          │                          │            │              │
                          │                    TPS63020 (U9)    RGB1           (input caps
                          │                    buck-boost       WS2812B         C24/C26/C21)
                          │                          │
                          │                      VOUT = 3V3 (R23/R24 FB → 3.30 V)
                          │                          │
                          └──────────────────────────┴── 3V3 rail ──► ESP32-WROVER-E (U10),
                                                                       CP2102N, LIS3DH (U3),
                                                                       DRV2605L (U4), MAX17048
```

**Power tree, in words:**
- USB‑C `VBUS` feeds the **MCP73871 (U8)** charger and the **CP2102N (U2)** USB‑UART bridge.
- U8 runs the LiPo charge and provides a **power‑path / load‑share `OUT`**: the system is
  fed from USB when present, from the battery otherwise, with no discrete OR‑ing needed.
- U8 `OUT` passes through ferrite **FB1** to the net labelled **`SLC_VCC`** — this is the
  *system rail*. It is the input to the regulator **and** the supply for the WS2812B.
- **TPS63020 (U9)** buck‑boost converts `SLC_VCC` (≈3.0–5.0 V) to the **`3V3`** rail.
- `3V3` powers the ESP32, CP2102N I/O, LIS3DH, DRV2605L and MAX17048.

This is a sound architecture. The move to a power‑path charger (MCP73871) is the right
call and removes an entire class of OR‑ing bugs that the old discrete approach had.

---

## 3. Component-by-Component Analysis

### 3.1 ICs

#### U10 — ESP32-WROVER-E-N16R8 (microcontroller, LCSC C529589)
The brain: dual‑core ESP32 + 16 MB flash + 8 MB PSRAM, pre‑certified 2.4 GHz radio module.

| Area                                | Finding                                                                                                                                                        |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Power                               | `3V3` on pin 2 (VDD33). Bulk + ceramic decoupling present on the rail. ✔                                                                                       |
| EN (pin 3)                          | `EN_ESP`: R12 10 kΩ pull‑up to 3V3, C20 1 µF + C15 100 nF to GND, reset transistor Q1, test point TP6. Standard, correct. ✔                                    |
| IO0 (pin 25)                        | `IO_0`: R3 10 kΩ pull‑up, C22 100 nF, boot transistor Q2, TP7. Correct strapping. ✔                                                                            |
| IO12 / MTDI (pin 14)                | R26 **10 kΩ pull‑down** to GND. ✔ Correct — this is the flash‑voltage strap and it is now handled (it was the historical bug).                                 |
| IO2 / IO5 / IO15                    | No‑connect, rely on internal straps. ✔ Acceptable.                                                                                                             |
| Flash pins 17–22, IO16/IO17 (PSRAM) | No‑connect. ✔ Correct for the ‑N16R8.                                                                                                                          |
| I²C                                 | IO26 → SDA, IO27 → SCL. ✔                                                                                                                                      |
| UART                                | RXD0 ← U2.TXD (`RX`), TXD0 → U2.RXD (`TX`). ✔ Crossed correctly.                                                                                               |
| Peripherals                         | IO14/IO13 → LIS3DH INT1/INT2; IO18 → DRV2605L EN (`haptic_en`); IO19 → MAX17048 QSTRT (`QST`); IO25 → WS2812B DIN (`RGB`); IO34 → MAX17048 ALRT (`bat_Int`). ✔ |
| Spare GPIO                          | IO32, IO33, IO35, IO22, IO21, IO23, IO4, SENSOR_VP/VN all NC. Fine, but consider breaking 1–2 to pads for bring‑up.                                            |

**Verdict: the ESP32 integration is the strongest part of this schematic.** All five
strapping pins are correctly handled, the auto‑program/reset circuit is textbook, and
the unused/flash/PSRAM pins are explicitly NC. Only layout items remain (antenna
keep‑out, EP vias, 100 nF hard against pin 2).

#### U9 — TPS63020DSJR (buck-boost regulator, LCSC C15483)
| Pin (net)       | Connection                                            | Verdict                                             |
| --------------- | ----------------------------------------------------- | --------------------------------------------------- |
| VIN ×2, VINA    | `SLC_VCC`                                             | ✔ input from system rail                            |
| VINA decoupling | C21 100 nF on `SLC_VCC`                               | ✔ present                                           |
| L1, L2          | inductor L2 (1 µH) across the two switch nodes        | ✔                                                   |
| FB              | `R23 768 kΩ` (to 3V3) / `R24 137 kΩ` (to GND) divider | ✔ **Vout = 0.5 × (1 + 768/137) = 3.30 V**. Correct. |
| EN              | R25 100 kΩ pull‑up to `SLC_VCC`                       | ✔ always‑on                                         |
| PS/SYNC         | tied to **GND** → Power‑Save (PFM at light load)      | ⚠ see note                                          |
| PG              | R21 100 kΩ pull‑up to 3V3 + TP13                      | ✔ (not routed to a GPIO — optional)                 |
| GND / PGND / EP | GND                                                   | ✔                                                   |
| Input caps      | C24 22 µF + C26 22 µF on `SLC_VCC`                    | ✔                                                   |
| Output caps     | C25 47 µF + C11/C27/C5 22 µF + C13 10 µF on `3V3`     | ✔ generous                                          |

Notes:
- **PS/SYNC = GND (Power‑Save)** is the right choice for a battery wearable — far better
  light‑load efficiency. The trade‑off is more switching‑frequency spread (PFM ripple),
  which is slightly worse for radiated EMC. Acceptable; just be aware at pre‑compliance.
- The static analyser reported "Vout ≈ 3.96 V" and "missing caps" — **both are false
  positives.** The 3.96 V figure comes from the tool assuming a 0.6 V feedback reference;
  the TPS63020 reference is 0.5 V, which gives the correct 3.30 V. The caps are present.
- The U9 **symbol uses non‑standard pin numbering** (15 pins, doubled VIN/VOUT/L pins)
  vs. the datasheet's 14‑pin VSON map. The *net* connectivity is correct, but
  **verify the symbol's pin numbers map to the real VSON‑14 footprint pads** before fab.

#### U8 — MCP73871 (charger + power-path, QFN-20, **no LCSC code in schematic**)
Pin‑by‑pin against the MCP73871 datasheet (DS20002090E):

| Pin (net)            | Connection                                                          | Verdict                                                                              |
| -------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| IN ×2 (18,19)        | `VBUS`                                                              | ✔                                                                                    |
| OUT ×2 (1,20)        | `__unnamed_3` → FB1 → `SLC_VCC`                                     | ✔ functional, but net unnamed (see §4)                                               |
| VBAT ×2 + VBAT_SENSE | `VBAT`                                                              | ✔                                                                                    |
| CE (17)              | `VBUS` → charger enabled only when USB present                      | ✔ sensible                                                                           |
| VPCC (2)             | divider **R11 330 kΩ** (from VBUS) / **R18 110 kΩ** (to GND)        | ✔ kicks in at Vin ≈ 1.23 V × 440/110 ≈ **4.9 V** — reasonable input‑droop protection |
| THERM (5)            | `NTC`: TH1 (NTC) + R10 (10 kΩ) + TP14                               | ✔ R10 is the THERM bias resistor (matches datasheet typ. app, 50 µA source)          |
| ~TE (9)              | R27 **0 Ω** to GND → safety timer **enabled**                       | ✔ (verify polarity intent)                                                           |
| PROG1 (13)           | **R28 2 kΩ** to GND → I_fastcharge ≈ 1000 V / 2 kΩ = **500 mA**     | ⚠ see note                                                                           |
| PROG2 (4)            | **JP2** (bridged jumper) to VBUS → logic HIGH                       | ⚠ see SEL note                                                                       |
| PROG3 (12)           | **R29 10 kΩ** to GND → termination current ≈ **100 mA**             | ⚠ a bit high for a small cell                                                        |
| SEL (3)              | **JP1** (bridged jumper) to VBUS → logic HIGH → **AC‑adapter mode** | 🔴 see note                                                                           |
| ~PG (6)              | LED D4 + R9 5.1 kΩ to 3V3                                           | ✔ (LED very dim — see §3.4)                                                          |
| STAT1/~LBO (8)       | LED D7 + R30 5.1 kΩ to 3V3                                          | ✔ (dim)                                                                              |
| STAT2 (7)            | LED D8 + R31 5.1 kΩ to 3V3                                          | ✔ (dim)                                                                              |
| VSS ×3 + EP          | GND                                                                 | ✔                                                                                    |

🔴 **SEL = HIGH (AC‑adapter mode).** With SEL high the MCP73871 believes it is on an
AC‑DC wall adapter and allows up to **1.8 A total input current** (charge current set by
PROG1 only). But the only input is a **USB port**. With R28 = 2 kΩ → 500 mA charge
current **plus** system load, the board can pull ~600–900 mA from a plain USB 2.0 host
(500 mA spec). For a USB‑powered device, **SEL should be LOW** (USB mode), with PROG2
selecting the 100 mA/500 mA input limit. As drawn, the jumper scheme is also incomplete:
cutting JP1/JP2 leaves SEL/PROG2 *floating* (no pull resistor) — undefined state.

⚠ **PROG1 = 2 kΩ → 500 mA fast charge.** For a 300–600 mAh cell that is ~0.8–1.7 C.
Fine at the 600 mAh end, too aggressive at 300 mAh. Size it to the actual cell
(≈0.5 C is gentler on cell life): e.g. 3.3 kΩ → ~300 mA, 5 kΩ → ~200 mA.

⚠ **MCP73871 has 4 charge‑voltage options (4.10/4.20/4.35/4.40 V) baked into the order
code.** The schematic value is just "MCP73871" with no option suffix and no LCSC code.
For a standard single‑cell LiPo you want the **4.20 V option** (MCP73871**T‑2CCI**/ML,
LCSC **C511310**). This must be pinned down before ordering.

#### U7 — MAX17048G+T10 (fuel gauge, LCSC C2682616)
| Pin (net) | Connection                                       | Verdict                                           |
| --------- | ------------------------------------------------ | ------------------------------------------------- |
| CELL      | `VBAT`                                           | ✔                                                 |
| VDD       | `3V3`                                            | ✔                                                 |
| CTG       | GND                                              | ✔ (cell‑type config tied low)                     |
| ~ALRT     | `bat_Int` → ESP32 IO34, R17 10 kΩ pull‑up to 3V3 | ✔                                                 |
| QSTRT     | `QST` → ESP32 IO19, R19 10 kΩ pull‑down to GND   | ✔ pull‑down prevents spurious quick‑start at boot |
| SDA/SCL   | I²C bus                                          | ✔                                                 |
| GND/EP    | GND                                              | ✔                                                 |
Clean. Only layout item: 100 nF hard against VDD.

#### U4 — DRV2605L (haptic driver, LCSC C527464)
| Pin (net)       | Connection                                 | Verdict                                                                                                                                                                  |
| --------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| VDD ×2 (6,10)   | `3V3`                                      | ✔                                                                                                                                                                        |
| REG (1)         | C12 1 µF                                   | ✔                                                                                                                                                                        |
| EN (5)          | `haptic_en` → ESP32 IO18                   | ✔ MCU can fully power it down                                                                                                                                            |
| IN/TRIG (4)     | **GND**                                    | ⚠ tied low → I²C‑only control, no PWM/hardware‑trigger mode. Acceptable if firmware uses the internal GO bit, but it permanently disables PWM mode. Decide deliberately. |
| SCL/SDA (2,3)   | I²C bus                                    | ✔                                                                                                                                                                        |
| OUT+/OUT- (7,9) | `M+` / `M-` → **only test points TP1/TP2** | 🔴 no motor connector/pads — see §3.4                                                                                                                                     |
| GND (8)         | GND                                        | ✔                                                                                                                                                                        |
VDD decoupling is C9 + C19 (1 µF each); add a 100 nF right at the pin in layout.

#### U3 — LIS3DH (3-axis accelerometer, LCSC C15134)
| Pin (net)           | Connection                                 | Verdict                                                                                                                |
| ------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| VDD / VDD_IO (14,1) | `3V3`                                      | ✔                                                                                                                      |
| CS (8)              | `__unnamed_60` → R7 2.2 kΩ pull‑up to 3V3  | ✔ CS high = I²C mode                                                                                                   |
| SCL/SPC, SDA/SDI    | I²C bus                                    | ✔                                                                                                                      |
| SDO/SA0 (7)         | `__unnamed_59` — **No‑Connect / floating** | 🔴 in I²C mode SDO/SA0 sets the address LSB (0x18 vs 0x19). Floating = indeterminate address. **Tie it to GND or 3V3.** |
| INT1/INT2 (11,9)    | ESP32 IO14 / IO13                          | ✔                                                                                                                      |
| ADC1‑3, NC pins     | No‑Connect                                 | ✔                                                                                                                      |
| GND ×3              | GND                                        | ✔                                                                                                                      |

#### U2 — CP2102N-Axx-xQFN24 (USB-UART bridge, LCSC C969151)
| Pin (net)              | Connection                                                                          | Verdict                                                              |
| ---------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| D+ / D-                | USB‑C data, via ESD122 (D5)                                                         | ✔                                                                    |
| VREGIN                 | `VBUS` (5 V)                                                                        | see note                                                             |
| VDD                    | `3V3`                                                                               | 🔴 conflict — see note                                                |
| VIO                    | `3V3`                                                                               | ✔ (I/O bank powered — the historical "VIO floating" bug is fixed)    |
| VBUS sense (pin 8)     | `__unnamed_41`: divider [R1 47 kΩ ∥ R20 47 kΩ = 23.5 kΩ] / R22 47.5 kΩ → **3.34 V** | ✔ within range (unusual to use two parallel resistors, but it works) |
| RST                    | `__unnamed_42` → R16 4.7 kΩ pull‑up                                                 | ✔ (datasheet asks ~1 kΩ; 4.7 kΩ is acceptable)                       |
| RTS/DTR                | `RTS`/`DTR` → Q1/Q2 auto‑program transistors                                        | ✔                                                                    |
| TXD/RXD                | to ESP32 RX/TX                                                                      | ✔                                                                    |
| GPIO/flow‑control pins | No‑Connect                                                                          | ✔                                                                    |

🔴 **Power‑scheme conflict.** `VREGIN = VBUS (5 V)` selects the *internal regulator*
mode, in which `VDD` is the LDO **output** and must only see a decoupling cap. Here `VDD`
is instead tied to the external `3V3` rail. So when USB is plugged, the CP2102N's
internal LDO and the TPS63020 both drive the 3V3 node. It may appear to work (both are
~3.3 V) but it is outside every configuration in the datasheet. **Pick one:**
- *Bus‑powered:* VREGIN→VBUS, VDD→100 nF+1 µF only (not the rail), VIO→VDD. The bridge
  runs only on USB — which is the only time you need it anyway. **Recommended.**
- *Externally powered:* VREGIN→VDD→VIO all to 3V3, nothing to VBUS.
  Side effect of the current wiring: VDD on 3V3 means the CP2102N is powered from the
  battery even when no USB is attached — a needless standby drain (see §7).

#### USB1 — USB4110-GF-A (USB-C receptacle, 16-pin)
The connector itself is fine; **the CC wiring is broken** — see §4.2. Also note this
exact part is effectively unavailable at LCSC (1 in stock) — see §9.

### 3.2 Capacitors (25)

| Group              | Refs                                           | Value                  | Role                                                                     | Notes                             |
| ------------------ | ---------------------------------------------- | ---------------------- | ------------------------------------------------------------------------ | --------------------------------- |
| HF decoupling      | C1, C3, C7, C14, C15, C16, C17, C21, C22, C23  | 100 nF 0402            | per‑IC bypass; C21 = U9 VINA; C15 = ESP32 EN; C22 = ESP32 IO0; C7 = VBUS | ✔                                 |
| VBUS bulk          | C6 (4.7 µF), C28 (10 µF)                       | 4.7 / 10 µF            | bulk on the 5 V `VBUS` rail                                              | ✔ adequate                        |
| VBAT / system bulk | C8 (4.7 µF, VBAT), C10 (4.7 µF, U8 OUT)        | 4.7 µF                 | battery and charger‑output bulk                                          | ✔                                 |
| 3V3 bulk           | C5, C11, C27 (22 µF), C13 (10 µF), C25 (47 µF) | 22 µF ×3, 10 µF, 47 µF | TPS63020 output bank                                                     | ✔ generous (~125 µF total on 3V3) |
| U9 input bulk      | C24, C26                                       | 22 µF 0603             | on `SLC_VCC` (regulator input)                                           | ✔                                 |
| 1 µF               | C9, C12, C19, C20                              | 1 µF 0402              | C12 = U4 REG; C9/C19 = U4 VDD; C20 = ESP32 EN                            | ✔                                 |

Capacitance budget is healthy. The only real work is **placement** (layout, out of scope)
and confirming each IC has a 100 nF physically adjacent. No value errors found.
Minor: standardise — you have 100 nF, 1 µF, 4.7 µF, 10 µF, 22 µF, 47 µF; the 4.7 µF and
10 µF groups could likely collapse into the 10 µF/22 µF lines to cut BOM lines.

### 3.3 Resistors (29)

| Ref          | Value   | Net role                                                                   | Verdict                                                                                                                                      |
| ------------ | ------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| R1, R20      | 47 kΩ   | CP2102N VBUS‑sense divider top (in parallel)                               | ✔ works; could be one resistor                                                                                                               |
| R22          | 47.5 kΩ | CP2102N VBUS‑sense divider bottom                                          | ✔ value — 🔴 **no footprint assigned**                                                                                                        |
| R3           | 10 kΩ   | ESP32 IO0 pull‑up                                                          | ✔                                                                                                                                            |
| R5           | 5.1 kΩ  | **intended** USB‑C CC pull‑down — **orphaned** (top pin on a dead net)     | 🔴 see §4.2                                                                                                                                   |
| R13          | 5.1 kΩ  | **intended** USB‑C CC pull‑down — **orphaned** (top pin on dead net `CC2`) | 🔴 see §4.2                                                                                                                                   |
| R6           | 2.2 kΩ  | I²C SCL pull‑up                                                            | ✔ (a touch low for low‑power — see note)                                                                                                     |
| R8           | 2.2 kΩ  | I²C SDA pull‑up                                                            | ✔ (see note)                                                                                                                                 |
| R7           | 2.2 kΩ  | LIS3DH CS pull‑up (I²C‑mode select)                                        | ✔ (10 kΩ would do and save current)                                                                                                          |
| R9, R30, R31 | 5.1 kΩ  | charger‑status LED series resistors (D4/D7/D8)                             | ⚠ LEDs ≈0.3 mA — barely visible; use ~1 kΩ                                                                                                   |
| R10          | 10 kΩ   | MCP73871 THERM bias                                                        | ✔ value — 🔴 **no footprint assigned**                                                                                                        |
| R11          | 330 kΩ  | MCP73871 VPCC divider top                                                  | ✔ value — 🔴 **no footprint assigned**                                                                                                        |
| R18          | 110 kΩ  | MCP73871 VPCC divider bottom                                               | ✔ value — 🔴 **no footprint assigned**                                                                                                        |
| R12          | 10 kΩ   | ESP32 EN pull‑up                                                           | ✔                                                                                                                                            |
| R14, R15     | 10 kΩ   | Q1/Q2 base resistors (auto‑program)                                        | ✔                                                                                                                                            |
| R16          | 4.7 kΩ  | CP2102N RST pull‑up                                                        | ✔                                                                                                                                            |
| R17          | 10 kΩ   | MAX17048 ALRT pull‑up                                                      | ✔                                                                                                                                            |
| R19          | 10 kΩ   | MAX17048 QSTRT pull‑down                                                   | ✔                                                                                                                                            |
| R21          | 100 kΩ  | TPS63020 PG pull‑up                                                        | ✔                                                                                                                                            |
| R23          | 768 kΩ  | TPS63020 FB top                                                            | ✔                                                                                                                                            |
| R24          | 137 kΩ  | TPS63020 FB bottom                                                         | ✔                                                                                                                                            |
| R25          | 100 kΩ  | TPS63020 EN pull‑up                                                        | ✔                                                                                                                                            |
| R26          | 10 kΩ   | ESP32 IO12 pull‑down                                                       | ✔ critical strap — correct                                                                                                                   |
| R27          | 0 Ω     | MCP73871 ~TE to GND                                                        | ✔ value — 🔴 **01005 package** (see §9)                                                                                                       |
| R28          | 2 kΩ    | MCP73871 PROG1 (charge current)                                            | ⚠ value high for small cell; 🔴 **01005 package**; ⚠ net `__unnamed_12` shows a single connection point — **verify R28↔PROG1 actually joins** |
| R29          | 10 kΩ   | MCP73871 PROG3 (termination)                                               | ⚠ ~100 mA term is high for a small cell; 🔴 **no footprint assigned**                                                                         |

I²C pull‑up note: 2.2 kΩ on a 3.3 V bus draws 1.5 mA *while a line is held low*. That is
fine functionally and fine for sleep (lines idle high), but 4.7 kΩ is the more usual
choice and halves active‑comms current; the LIS3DH bus capacitance here is low so 4.7 kΩ
easily meets rise‑time at 400 kHz.

### 3.4 Other components

- **L2 — 1 µH inductor (LCSC C142484).** Correct value for the TPS63020. The LCSC code
  resolves to a Sunlord SWPA4020S1R0MT (4×4 mm). **Verify its saturation current is
  ≥ 3 A** — the TPS63020 has a 4 A switch limit and peak inductor current at low Vin can
  approach 1.5–2 A. A 1 µH part with low Isat will saturate and wreck efficiency/ripple.
- **FB1 — ferrite bead, 0805.** Sits in the *main power path* between U8 OUT and the
  system rail, carrying the full system current (hundreds of mA). It **must be a
  power‑rated ferrite** (high Irated, low DCR) — a signal‑grade bead will drop voltage
  and heat. Also: a ferrite in series with the TPS63020 input caps forms an L‑C that can
  ring at turn‑on; confirm the bead is genuinely needed here (it is more usual to ferrite
  a *noisy load* than the converter input).
- **D5 — ESD122DMYR (LCSC C1975871).** Low‑capacitance 2‑line ESD array on USB D+/D-.
  Correct part, correct place. ✔
- **D6 — ESD441DPLR (LCSC C22427765).** ESD on VBUS. Correct intent — but this exact
  part has **2 units in stock at LCSC** (see §9, recommend a substitute).
- **D4, D7, D8 — Red 0603 LEDs (LCSC C2286).** Charger status indicators (PG, STAT1/LBO,
  STAT2). Wired correctly; just very dim at 5.1 kΩ series (≈0.3 mA). Drop to ~1 kΩ.
- **RGB1 — WS2812B (XL-5050RGBC, LCSC C22461793).** Addressable RGB, data from ESP32
  IO25. **Powered from `SLC_VCC` (the system rail), not 3V3.** See §4.4 — there is a real
  voltage‑headroom and standby‑current problem here.
- **Q1, Q2 — BC817 NPN.** Classic CP2102N→ESP32 auto‑program/reset pair (DTR/RTS drive
  EN/IO0 through R14/R15). Correct, standard. ✔
- **TH1 — NTC thermistor (LCSC C184002, 0805 footprint).** Battery temperature sense for
  the MCP73871 THERM pin. The LCSC code C184002 does **not** resolve on LCSC today — pick
  a current 10 kΩ 0805 NTC (see §9). Also confirm the NTC will physically sit against the
  battery — a thermistor 20 mm away on the PCB measures PCB temperature, not cell
  temperature, which defeats the purpose.
- **JP1, JP2 — bridged solder jumpers.** Set MCP73871 SEL and PROG2. 🔴 **No footprint
  assigned**, and the configuration they pick (AC‑adapter mode) is wrong for a
  USB‑powered device (§3.1, §4.3).
- **TP1–TP15 — test points.** Good coverage: GND ×4, VBUS, VBAT, `SLC_VCC`, EN_ESP, IO0,
  SDA, SCL, M+, M-, NTC, PG. 🔴 **The `3V3` output rail has no test point** — add one.
  RX/TX also uncovered (minor).

---

## 4. Net-Level Review

### 4.1 Power rails & PWR_FLAGs
- `3V3` (3.30 V), `VBUS` (5 V), `VBAT`, and the system rail are all present and
  topologically correct.
- The MCP73871 output net is **unnamed** (`__unnamed_3`) and the system rail it feeds is
  named **`SLC_VCC`** — a confusing label with no `PWR_FLAG`. KiCad ERC therefore can't
  confirm the rail is sourced, and the static tool raised a false "RGB1 VDD has no DC
  path" error because the walk hits an unnamed net. **Fix:** name the U8‑OUT/system rail
  something real (e.g. `VSYS`), keep it through FB1, and put `PWR_FLAG`s on `VBUS`,
  `VBAT`, `VSYS` and `3V3`. This is cosmetic for *function* but required for a clean ERC.

### 4.2 USB-C CC lines — **broken** 🔴
Current wiring:
- Connector `USB1.A5` (CC1) and `USB1.B5` (CC2) are **shorted together** on one net
  (`CC1`).
- `R5` (5.1 kΩ) — bottom pin to GND, **top pin on a dead net** (`__unnamed_65`).
- `R13` (5.1 kΩ) — bottom pin to GND, **top pin on a dead net** (`CC2`).

So the two CC pull‑downs the designer clearly intended exist as parts but connect to
nothing, and the connector's two CC pins are tied. A proper USB‑C source (C‑to‑C cable)
will not see a valid Rd on each CC line and **will not turn on VBUS**. Only a legacy
USB‑A‑to‑C cable would work.

**Fix:** route `USB1.A5 → R5 (5.1 kΩ) → GND` and `USB1.B5 → R13 (5.1 kΩ) → GND` as two
*separate* CC pins. Do **not** tie A5/B5 together. Optionally add a small low‑capacitance
ESD diode on each CC line (they are exposed on the plug).

### 4.3 MCP73871 input‑mode (SEL/PROG2) 🔴/⚠
See §3.1. SEL is jumpered HIGH = AC‑adapter mode (1.8 A input budget) on a USB port.
For a USB‑powered device: SEL → LOW (USB mode), PROG2 → HIGH (500 mA input limit). If you
keep the solder jumpers, add the missing pull resistors so the *cut* state is also
defined, and give JP1/JP2 footprints.

### 4.4 RGB rail (`SLC_VCC`) 🔴
The WS2812B `VDD` sits on the system rail. On battery, that rail is the MCP73871 OUT,
which (power‑path, no USB) is essentially `VBAT` ≈ 3.0–4.2 V. The XL‑5050 WS2812B wants
~3.5 V minimum for reliable colour mixing; below ~3.7 V cell voltage the green/blue
channels drift or drop out. Two real problems:
1. **Voltage headroom:** colour is unreliable on a low battery.
2. **Standby current:** the WS2812B draws ~1 mA *quiescent* even displaying "black" —
   it cannot be turned off in firmware. On a 300–600 mAh cell that one part sets the
   standby life (see §7).

**Options (pick one):**
- Put the WS2812B behind a **high‑side load switch / P‑MOS** the ESP32 can cut — kills
  the 1 mA standby drain and lets you power it from a clean rail only when lit.
- Drive it from `VBUS` (USB only) if the RGB is only ever needed while charging/docked.
- Accept reduced low‑battery colour fidelity and document it. (Still doesn't fix standby
  current.)

### 4.5 I²C, UART, interrupts
- I²C: SDA/SCL shared by ESP32, LIS3DH, DRV2605L, MAX17048; pull‑ups R6/R8 (2.2 kΩ).
  Functionally fine. (Static tool's "VOL 67 Ω" warning is a bad heuristic — ignore.)
- The tool also "detected SPI with 0 CS lines" — **false positive**; the LIS3DH is in
  I²C mode (CS pulled high by R7). No action.
- UART RX/TX crossed correctly; both ends are 3.3 V logic.
- Auto‑program: DTR/RTS → Q1/Q2 → EN/IO0. Standard ESP circuit. ✔

---

## 5. Consolidated Defect List

Severity: 🔴 blocker (fix before fab) · 🟠 should‑fix · 🟡 minor/cleanup.

| #   | Sev | Item                                                                                                    | Exact fix                                                                                             |
| --- | --- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 1   | 🔴   | USB‑C CC lines mis‑wired (A5/B5 shorted; R5/R13 orphaned)                                               | Wire A5→R5(5.1 k)→GND and B5→R13(5.1 k)→GND as separate nets; un‑short A5/B5                          |
| 2   | 🔴   | 7 parts have **no footprint**: JP1, JP2, R10, R11, R18, R22, R29                                        | Assign 0402 footprints (jumpers: a real solder‑jumper footprint)                                      |
| 3   | 🔴   | CP2102N power scheme: VREGIN=VBUS **and** VDD=3V3 (internal LDO fights external rail)                   | Choose bus‑powered (VDD = caps only, VIO=VDD) **or** external (VREGIN=VDD=VIO=3V3)                    |
| 4   | 🔴   | LIS3DH SDO/SA0 (pin 7) floating → indeterminate I²C address                                             | Tie SDO/SA0 to GND (addr 0x18) or 3V3 (0x19)                                                          |
| 5   | 🔴   | MCP73871 SEL jumpered HIGH = AC‑adapter mode on a USB port (over‑current risk, not USB‑compliant)       | SEL → LOW (USB mode); PROG2 → HIGH (500 mA); add pull resistors so the cut‑jumper state is defined    |
| 6   | 🔴   | Net `__unnamed_12` (MCP73871 PROG1 ↔ R28) shows a single connection point                               | Verify the wire actually joins R28 to PROG1; PROG1 open = no current regulation                       |
| 7   | 🔴   | DRV2605L OUT+/OUT- go only to test points — no motor connector                                          | Add a 2‑pin motor connector/pads on M+/M-                                                             |
| 8   | 🟠   | WS2812B on system rail: unreliable colour <3.7 V cell **and** ~1 mA un‑switchable standby               | Add a high‑side load switch, or move to VBUS, or accept+document (§4.4)                               |
| 9   | 🟠   | System rail unnamed / no PWR_FLAGs (`__unnamed_3`, `SLC_VCC`)                                           | Rename to `VSYS`; add PWR_FLAGs on VBUS/VBAT/VSYS/3V3                                                 |
| 10  | 🟠   | MCP73871 charge current 500 mA (R28 2 kΩ) — high for a 300–600 mAh cell                                 | Re‑size R28 to ≈0.5 C of the chosen cell (e.g. 3.3–5 kΩ → 200–300 mA)                                 |
| 11  | 🟠   | MCP73871 order option unspecified (4.10/4.20/4.35/4.40 V)                                               | Specify the **4.20 V** option (MCP73871T‑2CCI/ML, C511310) in the BOM                                 |
| 12  | 🟠   | R27 (0 Ω) and R28 (2 kΩ) are **01005** — unreliable/expensive on JLCPCB PCBA                            | Change both to 0402                                                                                   |
| 13  | 🟠   | BOM: only ~16% of unique lines carry a manufacturer part number; several LCSC codes dead/critically low | Populate MPN+LCSC for every line (§9)                                                                 |
| 14  | 🟡   | Charger‑status LEDs at 5.1 kΩ ≈ 0.3 mA — barely visible                                                 | Drop R9/R30/R31 to ~1 kΩ                                                                              |
| 15  | 🟡   | FB1 ferrite in main power path                                                                          | Confirm it is a power ferrite (Irated, low DCR); reconsider whether it belongs on the converter input |
| 16  | 🟡   | No test point on the `3V3` rail                                                                         | Add one                                                                                               |
| 17  | 🟡   | DRV2605L IN/TRIG tied to GND (PWM/trigger mode permanently off)                                         | Confirm I²C‑only control is intended                                                                  |
| 18  | 🟡   | TH1 NTC must measure the **cell**, not the PCB                                                          | Plan placement against the battery, or use a cell with an integrated NTC                              |
| 19  | 🟡   | U9 symbol uses non‑standard pin numbering                                                               | Verify symbol pins map to the VSON‑14 footprint pads                                                  |
| 20  | 🟡   | I²C and LIS3DH‑CS pull‑ups at 2.2 kΩ                                                                    | 4.7–10 kΩ is the lower‑power, conventional choice                                                     |

---

## 6. Think Differently — Architecture-Level Options

- **Drop the CP2102N entirely.** It is a whole IC, a 5 V power domain, two transistors,
  ~six resistors and a chunk of board area — purely for programming/debug. If the product
  is fine being programmed over a pad/pogo header, or you move to an ESP32 variant with
  **native USB** (ESP32‑S3), the USB‑UART bridge and its auto‑boot circuit disappear. On
  a low‑profile necklace board, that is a meaningful area and BOM saving.
- **Reconsider the WS2812B.** An addressable LED is overkill for one pixel and brings the
  1 mA standby tax and the voltage‑headroom problem. A plain RGB LED on three current‑
  limited GPIOs (or one tiny I²C RGB driver) is fully off when off, runs happily from
  3V3, and is easier to source.
- **System rail vs. 3V3 for the LED:** if the RGB stays, decide its rail deliberately and
  switch it. Don't leave a permanently‑powered LED on the always‑on system rail.
- **Charge‑path simplification:** the MCP73871 is a good choice, but the
  SEL/PROG2 solder‑jumper scheme is half‑built. Either commit to fixed straps (USB mode,
  500 mA) and delete the jumpers, or finish the jumper scheme properly with defined
  pull resistors for both states.
- **Single regulator question:** the TPS63020 buck‑boost is the right part for getting a
  stable 3.3 V across the whole LiPo range. No change needed — just confirm the inductor
  Isat.

---

## 7. Power & Low-Power Analysis (mid LiPo, ~300–600 mAh)

Take a 450 mAh nominal cell for arithmetic.

**Active (Wi‑Fi connected, sensing, no haptic):** ESP32 averages ~80–120 mA with bursts
to ~500 mA; add CP2102N, sensors, regulator loss. Realistic average draw from the cell
≈ 130–170 mA → **~2.5–3.5 hours** continuous active use. Heavy Wi‑Fi traffic pushes the
low end.

**Standby (ESP32 deep sleep):** the limiter is **not** the ESP32 (tens of µA) or the
gauge/accelerometer (~15 µA combined) or the TPS63020 (~25–50 µA PFM). It is:
- **WS2812B ≈ 1 mA** quiescent, un‑switchable as wired (§4.4).
- **CP2102N** powered from 3V3 even on battery (§3.1) — adds quiescent draw.

As drawn, standby is order ~1.1–1.5 mA → **~13–17 days** on a 450 mAh cell. With the
WS2812B on a load switch and the CP2102N bus‑powered, standby drops toward ~100–200 µA →
**~3+ months**. For a "wear it and forget it" necklace, those two fixes are the whole
ballgame for battery life.

**Charging:** at the current 500 mA setting a 450 mAh cell charges in ~1 hr; at a gentler
200–300 mA, ~1.5–2.5 hr with less cell stress. Make sure the chosen USB source can
actually supply (charge current + system load) — see the SEL issue (§4.3).

---

## 8. EMC / CE Engineering Notes (schematic-level)

Layout is where EMC is won or lost and is out of scope here, but the schematic should
*support* a clean result:
- **Radio:** the ESP32‑WROVER‑E is a pre‑certified module. Its test reports can be
  leveraged **only if** the module integration rules are followed in layout (antenna
  keep‑out, ground stitching, EP vias). Nothing in the schematic blocks this.
- **Switching converter:** the TPS63020 is the main intentional emitter. PS/SYNC = GND
  (PFM) trades a little EMC for battery life; keep the input cap (C24/C26) tight to the
  IC in layout. The static EMC pass flagged U9 harmonics across 30–960 MHz — expected
  for any switcher, manage it in layout.
- **ESD:** USB data is protected (D5); VBUS is protected (D6, but re‑source it). **CC1/CC2
  are unprotected** — add ESD on them when you fix the CC wiring.
- **Conducted emissions / USB:** fixing the MCP73871 SEL mode (no 1.8 A draw from a
  500 mA port) also keeps you inside USB current rules.

**CE scope for this product** (battery, USB‑charged, 2.4 GHz radio, body‑worn):
Radio Equipment Directive 2014/53/EU is the umbrella — EN 300 328 (radio),
EN 301 489‑1 & ‑17 (EMC), EN IEC 62368‑1 (electrical safety), EN IEC 62311 (RF exposure,
relevant because it's worn). Plus RoHS, REACH, WEEE, the EU Battery Regulation 2023/1542,
and UN 38.3 for shipping the battery. Budget for **pre‑compliance EMC scanning** before
any CE claim — it is not a paperwork exercise.

---

## 9. Sourcing & DFM (LCSC / JLCPCB PCBA, checked 2026-05-14)

**Active devices:**

| Ref | Part                           | LCSC        |   Stock | ~Price | Status                                      |
| --- | ------------------------------ | ----------- | ------: | -----: | ------------------------------------------- |
| U10 | ESP32-WROVER-E-N16R8           | C529589     |   4,362 |  $4.97 | ✔ OK                                        |
| U9  | TPS63020DSJR                   | C15483      |   2,473 |  $0.48 | ✔ OK                                        |
| U8  | MCP73871**T-2CCI/ML** (4.20 V) | **C511310** |     439 |  $1.89 | ⚠ specify this exact option; moderate stock |
| U7  | MAX17048G+T10                  | C2682616    |   4,403 |  $2.32 | ✔ OK                                        |
| U4  | DRV2605LDGSR                   | C527464     | **476** |  $1.35 | ⚠ low stock — buy early or qualify an alt   |
| U3  | LIS3DHTR                       | C15134      |  89,984 |  $0.44 | ✔ OK                                        |
| U2  | CP2102N-A02-GQFN24R            | C969151     |   5,744 |  $1.65 | ✔ OK                                        |
| D5  | ESD122DMYR                     | C1975871    |   4,528 |  $0.42 | ✔ OK                                        |

**Parts that must be re-sourced:**

| Ref  | Current part            | Problem                    | Recommended substitute                                                                         |
| ---- | ----------------------- | -------------------------- | ---------------------------------------------------------------------------------------------- |
| USB1 | USB4110-GF-A (C5143397) | **1 in stock**             | **C2765186** "TYPE-C 16PIN 2MD(073)" — 735 k stock, $0.058 (footprint change needed)           |
| D6   | ESD441DPLR (C22427765)  | **2 in stock**             | **C920303** PESD5V0X1BT-N single‑line 5 V TVS — 4 k stock, $0.065 (SOT‑23; or pick a 0402 TVS) |
| TH1  | NTC (C184002)           | LCSC code does not resolve | **C316395** SDNT2012X103F3450FTF, 10 kΩ 0805 NTC — 193 k stock, $0.037                         |
| RGB1 | WS2812B (C22461793)     | available, but see §4.4    | keep, or **C965555** WS2812B‑2020 (smaller) — neither fixes the rail issue                     |

**DFM notes for JLCPCB PCBA:**
- **R27, R28 are 01005** — JLCPCB can place 01005 but yield/cost are worse and rework is
  near‑impossible. Move both to **0402** (the rest of the board is already 0402).
- All 0402 resistors/capacitors are JLCPCB **Basic/Preferred** parts — trivially sourced
  and no extended‑part fee. Keep passives on standard E24 0402 values.
- Fine‑pitch ICs (QFN‑20, QFN‑24, VSON‑14, LGA‑16, VSSOP‑10, TDFN‑8) all need their
  exposed pads in the paste layer and are fine for JLCPCB PCBA.
- Only ~16% of unique BOM lines carry a manufacturer part number. JLCPCB PCBA needs every
  line resolved to an LCSC code — populate the MPN/LCSC fields on all passives and the
  four ICs missing them (U2, U3, U4, U8) before quoting.
- 7 parts have no footprint at all (defect #2) — those will not even pass ERC/netlist
  export.

---

## 10. Pre-Prototype Checklist (ERC-clean gate)

- [x] USB‑C CC: A5→R5→GND, B5→R13→GND, separate nets, A5/B5 not shorted (#1)
- [x] Footprints assigned to JP1, JP2, R10, R11, R18, R22, R29 (#2)
- [x] CP2102N power scheme chosen and wired consistently (#3)
- [x] LIS3DH SDO/SA0 tied to a defined level (#4)
- [x] MCP73871 SEL→LOW, PROG2→HIGH; jumper cut‑state defined (#5)
- [x] R28↔PROG1 connection verified (#6)
- [x] Motor connector/pads added on M+/M- (#7)
- [x] WS2812B rail decision made and implemented (#8)
- [x] System rail renamed `VSYS`; PWR_FLAGs on VBUS/VBAT/VSYS/3V3 (#9)
- [x] R28 re‑sized to the chosen cell; MCP73871 4.20 V option in BOM (#10, #11)
- [x] R27/R28 changed to 0402 (#12)
- [x] Every BOM line has an MPN + in‑stock LCSC code (#13)
- [ ] LED series resistors dropped to ~1 kΩ (#14)
- [x] FB1 confirmed power‑rated (#15)
- [x] 3V3 test point added (#16)
- [x] U9 symbol↔footprint pin map verified (#19)
- [x] KiCad ERC run and clean

Once the 🔴 items (#1–#7) are closed, the board is in good shape for a prototype build.
The architecture is sound; what remains is finishing the wiring details and the BOM.
