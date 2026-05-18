# daronjli_dongle

USB dongle with ESP32-WROVER, TPS63020 buck-boost, WS2812B RGB, ESD-protected (active dev)

## At a Glance

- **Status**: Partial / WIP
- **Board size**: (no Edge.Cuts outline yet)
- **Layers**: 4
- **Components**: 65
- **Key ICs**:
  - U2: CP2102N-Axx-xQFN24
  - U3: LIS3DH
  - U4: DRV2605LDGS
  - U7: MAX17048G+T10
  - U8: MCP73871T‑2CCI/ML
  - U9: TPS63020DSJR
  - U10: ESP32-WROVER-E

## Schematic

![Schematic](reports/schematic.png)

Full PDF: [reports/schematic.pdf](reports/schematic.pdf)

## Component Roles

- **ESP32-WROVER-E** (U10) - main MCU; Wi-Fi/BT, runs the dongle firmware
- **CP2102N-Axx-xQFN24** (U2) - USB-to-UART bridge for programming + serial console over USB-C
- **TPS63020DSJR** (U9) - buck-boost regulator; produces stable 3.3 V from a LiPo cell that swings 3.0-4.2 V
- **MCP73871T-2CCI/ML** (U8) - LiPo charger with PowerPath; handles USB-vs-battery sourcing
- **MAX17048G+T10** (U7) - I2C fuel gauge for battery state-of-charge
- **DRV2605LDGS** (U4) - haptic motor driver (ERM/LRA) for tactile feedback
- **LIS3DH** (U3) - 3-axis accelerometer for orientation / wake-on-motion
- **WS2812B (RGB1)** - addressable RGB status LED
- **ESD441DPLR / ESD122DMYR** (D5, D6, D9, D10) - ESD protection on USB and exposed test points

> CLAUDE.md notes the PCB is currently out-of-sync with the schematic. Critical issues to fix before next fab: R10 must be 22.1k (not 1k), Q4 ORing is non-functional, U2 VIO is floating.

## PCB

![3D top](reports/board-3d.png)

![3D bottom](reports/board-3d-back.png)

**Top copper**

![PCB top](reports/pcb-top.svg)

**Bottom copper**

![PCB bottom](reports/pcb-bottom.svg)

## Bill of Materials

| Refs | Value | Footprint | Qty | MPN | LCSC |
|------|-------|-----------|----:|-----|------|
| C1,C3,C7,C14-C18,C21-C23 | 100nF | Capacitor_SMD:C_0402_1005Metric | 11 |  |  |
| C5,C11,C24,C26,C27 | 22uF | Capacitor_SMD:C_0603_1608Metric | 5 |  | [C59461](https://www.lcsc.com/product-detail/_C59461.html), [C86295](https://www.lcsc.com/product-detail/_C86295.html) |
| C6,C8,C10 | 4.7uF | Capacitor_SMD:C_0402_1005Metric | 3 |  | [C307423](https://www.lcsc.com/product-detail/_C307423.html) |
| C9,C12,C19,C20 | 1uF | Capacitor_SMD:C_0402_1005Metric | 4 |  |  |
| C13,C28 | 10uF | Capacitor_SMD:C_0402_1005Metric | 2 |  |  |
| C25 | 47uF | Capacitor_SMD:C_0603_1608Metric | 1 |  | [C140782](https://www.lcsc.com/product-detail/_C140782.html) |
| D4,D7,D8 | Red | PCM_JLCPCB:D_0603 | 3 |  | [C2286](https://www.lcsc.com/product-detail/_C2286.html) |
| D5 | ESD122DMYR | ESD122:X2SON-3_L1.3-W0.6-L | 1 | ESD122DMYR |  |
| D6,D9,D10 | ESD441DPLR | C22427765:X2SON-2_L0.6-W0.3-P0.35 | 3 | ESD441DPLR |  |
| JP2 | Jumper_2_Bridged | Jumper:SolderJumper-2_P1.3mm_Bridged_RoundedPad1.0x1.5mm | 1 |  |  |
| JP3-JP5 | Jumper_2_Open | Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm | 3 |  |  |
| L2 | 1uH | Inductor_SMD:L_4.0x4.0mm_Pad2.0x2.4mm | 1 |  | [C142484](https://www.lcsc.com/product-detail/_C142484.html) |
| Q1,Q2 | BC817 | Package_TO_SOT_SMD:SOT-23 | 2 |  |  |
| R1,R20 | 47kΩ | PCM_JLCPCB:R_0402 | 2 |  | [C25792](https://www.lcsc.com/product-detail/_C25792.html) |
| R3,R10,R14,R15,R28,R29,R32 | 10k | Resistor_SMD:R_0402_1005Metric | 7 |  |  |
| R5,R9,R13,R30,R31,R33 | 5.1kΩ | PCM_JLCPCB:R_0402 | 6 |  | [C25905](https://www.lcsc.com/product-detail/_C25905.html) |
| R7 | 2.2k | Resistor_SMD:R_0402_1005Metric | 1 |  |  |
| R11 | 330k |  | 1 |  |  |
| R12,R17,R19 | 10kΩ | PCM_JLCPCB:R_0402 | 3 |  | [C25744](https://www.lcsc.com/product-detail/_C25744.html) |
| R16,R34,R35 | 4.7kΩ | PCM_JLCPCB:R_0402 | 3 |  | [C25900](https://www.lcsc.com/product-detail/_C25900.html) |
| R18 | 110k |  | 1 |  |  |
| R21,R25 | 100k | Resistor_SMD:R_0402_1005Metric | 2 |  |  |
| R22 | 47.5k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C25896](https://www.lcsc.com/product-detail/_C25896.html) |
| R23 | 768k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C416574](https://www.lcsc.com/product-detail/_C416574.html) |
| R24 | 137k | Resistor_SMD:R_0402_1005Metric | 1 |  | [C5153963](https://www.lcsc.com/product-detail/_C5153963.html) |
| R27 | 0R | Resistor_SMD:R_0402_1005Metric | 1 |  |  |
| RGB1 | WS2812B | PCM_JLCPCB:LED_WS2812B_PLCC4_5.0x5.0mm_P3.2mm | 1 |  | [C22461793](https://www.lcsc.com/product-detail/_C22461793.html) |
| TH1 | Thermistor_NTC | Resistor_SMD:R_0805_2012Metric | 1 |  | [C184002](https://www.lcsc.com/product-detail/_C184002.html) |
| TP1-TP4,TP9-TP16 | TestPoint | TestPoint:TestPoint_Pad_3.0x3.0mm | 12 |  |  |
| TP5-TP8 | TestPoint | TestPoint:TestPoint_Pad_D1.0mm | 4 |  |  |
| U2 | CP2102N-Axx-xQFN24 | Package_DFN_QFN:QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm | 1 |  |  |
| U3 | LIS3DH | Package_LGA:LGA-16_3x3mm_P0.5mm_LayoutBorder3x5y | 1 |  |  |
| U4 | DRV2605LDGS | Package_SO:VSSOP-10_3x3mm_P0.5mm | 1 |  |  |
| U7 | MAX17048G+T10 | easyeda2kicad:TDFN-8_L2.0-W2.0-P0.50-BL-EP1.2 | 1 | MAX17048G+T10 |  |
| U8 | MCP73871T‑2CCI/ML | Package_DFN_QFN:QFN-20-1EP_4x4mm_P0.5mm_EP2.5x2.5mm | 1 |  | [C511310](https://www.lcsc.com/product-detail/_C511310.html) |
| U9 | TPS63020DSJR | TPS63020DSJR:VSON-14_L4.0-W3.0-P0.50-BL-EP_TI_DSJ | 1 | TPS63020DSJR |  |
| U10 | ESP32-WROVER-E | esp_wrover:WIFIM-SMD_39P-L31.4-W18.0-P1.27-1 | 1 | ESP32-WROVER-E-N16R8 |  |
| USB1 | USB4110-GF-A | usbc_horizontal_mount:USB-C-SMD_TYPE-C-16P-USB4110-GF-A | 1 | USB4110-GF-A |  |

_23 of 38 line items don't have an LCSC code in the schematic - search [LCSC](https://www.lcsc.com/) or [JLC parts search](https://jlcsearch.tscircuit.com/) by MPN or footprint when sourcing._

## Files

- `daronjli_dongle.kicad_pro` - KiCad project
- `daronjli_dongle.kicad_sch` - schematic source
- `daronjli_dongle.kicad_pcb` - PCB layout source
- `reports/schematic.pdf` - full schematic (printable)
- `reports/bom.csv` - bill of materials
- `reports/pcb-top.svg`, `reports/pcb-bottom.svg` - copper artwork
- `reports/board-stats.json` - KiCad-generated board statistics

---

_Renders and metadata auto-generated by `Backup-KiCadProject.ps1` using KiCad 10.0._

