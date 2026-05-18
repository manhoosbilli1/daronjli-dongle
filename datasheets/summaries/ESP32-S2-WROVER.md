# ESP32-S2-WROVER Module — Design Summary

**Source:** [Espressif ESP32-S2-WROVER datasheet v1.4](https://www.espressif.com/sites/default/files/documentation/esp32-s2-wrover_esp32-s2-wrover-i_datasheet_en.pdf), [ESP32-S2 GPIO ESP-IDF docs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s2/api-reference/peripherals/gpio.html), [Schematic Checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s2/schematic-checklist.html), [Strapping pin guide](https://www.espboards.dev/blog/esp32-strapping-pins/).

## Module
- 42-pin SMD module, 18.0 × 31.4 mm, integrated PCB antenna.
- ESP32-S2 SoC (single-core Xtensa LX7 @ 240 MHz) + 4 MB Flash + 2 MB PSRAM.
- Power: 3.0 V – 3.6 V, **3.3 V nominal**.
- Average current 80 mA, peak ~310 mA Wi-Fi TX.

## Module Pinout (Table 2, datasheet)
| Pin | Name | Type | Pin | Name | Type |
|-----|------|------|-----|------|------|
| 1 | GND | P | 22 | IO19 | I/O — **USB D−** |
| 2 | 3V3 | P | 23 | IO20 | I/O — **USB D+** |
| 3 | IO0 | I/O — **strap** | 24 | IO21 | I/O |
| 4 | IO1 | I/O / ADC1_CH0 | 25 | IO26 | I/O |
| 5 | IO2 | I/O | 26 | GND | P |
| 6 | IO3 | I/O | 27 | IO33 | I/O |
| 7 | IO4 | I/O | 28 | IO34 | I/O |
| 8 | IO5 | I/O | 29 | IO35 | I/O |
| 9 | IO6 | I/O | 30 | IO36 | I/O |
| 10 | IO7 | I/O | 31 | IO37 | I/O |
| 11 | IO8 | I/O | 32 | IO38 | I/O |
| 12 | IO9 | I/O | 33 | IO39 | I/O |
| 13 | IO10 | I/O | 34 | IO40 | I/O |
| 14 | IO11 | I/O | 35 | IO41 | I/O |
| 15 | IO12 | I/O | 36 | IO42 | I/O |
| 16 | IO13 | I/O | 37 | TXD0 / IO43 | I/O |
| 17 | IO14 | I/O | 38 | RXD0 / IO44 | I/O |
| 18 | IO15 | I/O | 39 | IO45 | I/O — **strap** |
| 19 | IO16 | I/O | 40 | IO46 | **Input-only**, **strap** |
| 20 | IO17 | I/O | 41 | EN | Active-HIGH chip enable |
| 21 | IO18 | I/O | 42 | GND | P |

## Strapping Pins (sampled at reset)
| Pin | Default | Function |
|-----|---------|----------|
| **IO0** | internal weak pull-UP (high) | 1 = SPI boot (run app); 0 = download mode (UART/USB DFU) |
| **IO45** | internal weak pull-DOWN (low) | VDD_SPI = 3.3 V (low); 1 = 1.8 V — keep LOW for module's onboard flash |
| **IO46** | internal weak pull-DOWN (low) | ROM print on UART0 control; **input-only**; **invalid combo: IO46=1 && IO0=0** |

→ **Do NOT load IO0 or IO45 with strong external loads.** IO46 should be left as input-only (do not drive externally during boot).

## Restricted / Special Pins
| Pin | Restriction |
|-----|-------------|
| IO19, IO20 | Native USB D−/D+ — exclusive use, no other peripherals |
| IO0 | Boot strap — only weak pull-up + button-to-GND, ≥10 kΩ on any external load |
| IO45, IO46 | Strap — leave free, or use for output-only functions sampled after boot |
| IO26 | Used internally by some PSRAM variants (WROVER); on -S2-WROVER the -2 model leaves IO26 free; stock -WROVER pins it for SPIRAM CS — **do not use IO26 as user GPIO on stock ESP32-S2-WROVER** |
| TXD0 (37) / RXD0 (38) | Default UART0 used by ROM bootloader → preferred for the CP2102N bridge |

## EN Pin
- RC delay required: **R = 10 kΩ pull-up to 3V3, C = 1 µF to GND** (datasheet recommendation).
- Add a reset pushbutton to GND in series with current-limit (optional).

## Decoupling
- 1× 10 µF + 1× 100 nF directly on pin 2 (3V3) to pin 1 (GND).
- Additional 100 nF distributed across other GND pins (1, 26, 42).

## I²C / UART / GPIO Allocation (Daronjli Dongle proposed)
| Function | Net | Module Pin | GPIO |
|----------|-----|------------|------|
| UART0 TX (to CP2102N RX) | TXD0 | 37 | IO43 |
| UART0 RX (from CP2102N TX) | RXD0 | 38 | IO44 |
| Native USB D−  | USB_DM | 22 | IO19 |
| Native USB D+ | USB_DP | 23 | IO20 |
| I²C SDA | SDA | 11 | IO8 |
| I²C SCL | SCL | 12 | IO9 |
| LIS3DH INT1 | ACC_INT1 | 13 | IO10 |
| LIS3DH INT2 | ACC_INT2 | 14 | IO11 |
| MAX17048 ALRT | BAT_ALRT | 15 | IO12 |
| MCP73831 STAT | CHG_STAT | 16 | IO13 |
| DRV2605 EN | HAPTIC_EN | 17 | IO14 |
| DRV2605 IN/TRIG | HAPTIC_TRIG | 18 | IO15 |
| WS2812B Data | RGB_DIN | 19 | IO16 |
| Boot button | IO0 (strap) | 3 | IO0 |
| Reset button | EN | 41 | — |

These choices avoid IO19/IO20 for anything other than USB, leave IO45/IO46 floating, and avoid IO26.
