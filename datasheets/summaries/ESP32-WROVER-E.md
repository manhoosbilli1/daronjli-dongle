# ESP32-WROVER-E (-N16R8) — Design Summary

**Source:** [Espressif ESP32-WROVER-E/IE Datasheet v2.1](https://www.espressif.com/sites/default/files/documentation/esp32-wrover-e_esp32-wrover-ie_datasheet_en.pdf), [ESP32 GPIO docs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html), [Strapping-pin reference](https://www.espboards.dev/blog/esp32-strapping-pins/), [esptool boot-mode docs](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html), [Set-flash-voltage eFuse docs](https://docs.espressif.com/projects/esptool/en/latest/esp32/espefuse/set-flash-voltage-cmd.html).

## Module
- ESP32-D0WD-V3 SoC (dual-core LX6 @ 240 MHz, Wi-Fi b/g/n + BLE 4.2)
- **-N16R8**: 16 MB SPI Flash + 8 MB PSRAM (octal)
- Package: 38-pin SMD + bottom EP, **18.0 × 31.4 × 3.3 mm**
- VDD: **3.0 V – 3.6 V** (3.3 V typ)
- Iavg ≈ 80 mA, Ipeak ≈ 500 mA Wi-Fi TX

## Module Pinout (Table 3, datasheet)
| Pin | Name | Notes |
|-----|------|-------|
| 1 | GND | |
| 2 | 3V3 | Power input |
| 3 | EN | Active-HIGH chip-enable (reset) |
| 4 | SENSOR_VP / GPIO36 | **input-only**, ADC1_CH0 |
| 5 | SENSOR_VN / GPIO39 | **input-only**, ADC1_CH3 |
| 6 | IO34 | **input-only**, ADC1_CH6 |
| 7 | IO35 | **input-only**, ADC1_CH7 |
| 8 | IO32 | I/O, ADC1_CH4, XTAL_32K_P |
| 9 | IO33 | I/O, ADC1_CH5, XTAL_32K_N |
| 10 | IO25 | I/O, DAC_1 |
| 11 | IO26 | I/O, DAC_2 |
| 12 | IO27 | I/O |
| 13 | IO14 | I/O, MTMS, HSPI_CLK |
| 14 | **IO12** | I/O, MTDI, **🔴 STRAPPING — VDD_SDIO voltage select** |
| 15 | GND | |
| 16 | IO13 | I/O, MTCK |
| 17 | SHD/SD2 (IO9) | **Internal flash — NC** |
| 18 | SWP/SD3 (IO10) | **Internal flash — NC** |
| 19 | SCS/CMD (IO11) | **Internal flash — NC** |
| 20 | SCK/CLK (IO6) | **Internal flash — NC** |
| 21 | SDO/SD0 (IO7) | **Internal flash — NC** |
| 22 | SDI/SD1 (IO8) | **Internal flash — NC** |
| 23 | **IO15** | I/O, MTDO, **🔴 STRAPPING — silences boot msg if LOW** |
| 24 | **IO2** | I/O, **🔴 STRAPPING — must NOT be HIGH at boot if IO0 is LOW** |
| 25 | **IO0** | I/O, **🔴 STRAPPING — boot mode (HIGH=run, LOW=download)** |
| 26 | IO4 | I/O |
| 27 | **IO16** | **PSRAM CS — NOT AVAILABLE on -N16R8** |
| 28 | **IO17** | **PSRAM CLK — NOT AVAILABLE on -N16R8** |
| 29 | **IO5** | I/O, **🔴 STRAPPING — debug-print on boot** |
| 30 | IO18 | I/O, VSPI_CLK |
| 31 | IO19 | I/O, VSPI_MISO |
| 32 | NC | |
| 33 | IO21 | I/O, default I²C SDA |
| 34 | RXD0 (IO3) | UART0 RX (also weakly involved in boot ROM messaging) |
| 35 | TXD0 (IO1) | UART0 TX |
| 36 | IO22 | I/O, default I²C SCL |
| 37 | IO23 | I/O, VSPI_MOSI |
| 38 | GND | |
| 39 (EP) | GND | **Solder to GND plane with thermal vias** |

## Strapping-Pin Reference (latched at EN release)
| GPIO | Internal | Function | Hard rule |
|------|----------|----------|-----------|
| **IO0**  | weak pull-UP | 1 = SPI-flash boot, 0 = download | Add 10 kΩ↑ + boot button to GND |
| **IO2**  | weak pull-DOWN | with IO0=0, IO2=0→UART download, IO2=1→legacy SDIO download | Leave NC or pull DOWN |
| **IO5**  | weak pull-UP | 1 = U0TXD silent boot, 0 = U0TXD prints debug | Leave NC (pulled UP internally) |
| **IO12 (MTDI)** | weak pull-DOWN | **0 = VDD_SDIO 3.3 V (correct), 1 = 1.8 V → flash brown-out / boot fail** | **Add an external 10 kΩ↓ to GND** (Espressif schematic checklist), or burn eFuse `XPD_SDIO_TIEH` to lock 3.3 V |
| **IO15 (MTDO)** | weak pull-UP | 1 = print debug, 0 = silent boot, also disables JTAG print | Leave NC if not needed |

> **⚠ Loading rule:** any strapping pin used as a normal GPIO must be in a deterministic state during the ~50 ms after EN release. Externals that float or are pulled the wrong way will cause intermittent boot failures.

## Pins NOT Available on ESP32-WROVER-E-N16R8
- IO6 – IO11 (internal flash). Module pins 17–22 are physically NC.
- **IO16, IO17 (internal PSRAM)** — physical pins 27, 28 expose them but they are tied to PSRAM internally. Treat as NC.
- IO20, IO24, IO28, IO29, IO30, IO31 — do not exist in the package (S2 only).

## Required External Components (per Espressif Schematic Checklist)
| Item | Value | Where |
|------|-------|-------|
| Power decoupling | 22 µF || 100 nF | as close as possible to pin 2 |
| EN RC delay | R = 10 kΩ to 3V3, C = 1 µF to GND | pin 3, τ ≈ 10 ms recommended |
| IO0 boot circuit | 10 kΩ to 3V3 + N.O. button to GND | pin 25 |
| **IO12 pull-down** | **10 kΩ to GND** (recommended in production) | pin 14 |
| IO15 (if unused) | leave NC | pin 23 |
| EP / GND | thermal pad with ≥4 vias | bottom |

## Native USB Note
ESP32-WROVER-E (classic ESP32) **does NOT have native USB**. USB-UART must be done through the CP2102N bridge — which matches our design.

## DAC / ADC notes
- IO25 = DAC1, IO26 = DAC2 — usable as GPIO too.
- ADC2 (any of IO0/2/4/12/13/14/15/25/26/27) is **disabled while Wi-Fi is active**. Use ADC1 (IO32–IO39) for any analog input that runs during Wi-Fi.

## Layout Rules
1. Antenna keep-out: **no metal below the on-board antenna keep-out region** (per datasheet §6).
2. Module on edge of PCB (antenna side flush with PCB edge).
3. EP soldered with ≥4 thermal vias to GND plane.
4. 3V3 trace ≥ 0.5 mm wide between bulk caps and pin 2.
5. Place 100 nF directly on pin 2; 22 µF within ~5 mm.
