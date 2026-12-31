# Stereo Vision Brain — Raspberry Pi CM5 Carrier Board

**6-layer carrier board for the Raspberry Pi Compute Module 5, made for stereo-vision robots: two CSI cameras with a hardware trigger, NVMe SSD, Gigabit Ethernet, USB 3.0, CAN FD, and an RP2040 for motors, encoders and IMU. Designed in KiCad 10.**

![Module](https://img.shields.io/badge/Module-Raspberry%20Pi%20CM5-b5123e?style=flat-square)
![Co-processor](https://img.shields.io/badge/Co--processor-RP2040-7a2048?style=flat-square)
![KiCad](https://img.shields.io/badge/Designed%20with-KiCad%2010-3156a3?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-6%20copper%20layers-147d64?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-prototype%20pending-e7a12f?style=flat-square)

![Stereo Vision Brain, 3D view](images/board_3D.jpg)

> [!IMPORTANT]
> **Status:** the schematic and PCB routing are complete. The **final DRC has not been run, no production files have been exported, and no board has been built yet**. See [section 8](#8-project-status) for the remaining work.

**Quick links:** [Schematic PDF](schematic.pdf) · [KiCad library](lib/)

**Contents:** [1. Specifications](#1-specifications) · [2. System Architecture](#2-system-architecture) · [3. Connectors & Pinout](#3-connectors--pinout) · [4. GPIO Map](#4-gpio-map) · [5. Power](#5-power) · [6. PCB](#6-pcb) · [7. Project Files](#7-project-files) · [8. Project Status](#8-project-status) · [9. License](#9-license)

## 1. Specifications

| Item | Details |
| --- | --- |
| Main module | **Raspberry Pi CM5** (U1, part number CM5108064B): 8 GB RAM, 64 GB eMMC, Wi-Fi |
| Cameras | 2 × MIPI CSI, 4 lanes, 22-pin 0.5 mm (J8, J9) |
| Display | Micro HDMI (J4); 4-lane MIPI DSI (J19), which shares its MIPI port with camera J9 through **TS3DV642** (U40) |
| SSD | M.2 Key M slot (J1), PCIe x1, size 2242 or 2280 |
| Network | Gigabit Ethernet, RJ45 with integrated magnetics (T1) |
| USB | 2 × USB 3.0 Type-A (J3), limited to 1 A per port |
| CAN FD | **MCP2518FD** (U2) and **MCP2558FD** (U5), termination switched by SW3 |
| Co-processor | **RP2040** (U3) with 16 MB flash (U6), connected to the CM5 over UART and SWD |
| Sensor | 6-axis IMU **ICM-42688-P** (U7), connected to the RP2040 over SPI |
| Robot control | 6 × 5 V PWM outputs, 2 × A/B/Z encoder inputs, opto-isolated emergency stop |
| Camera support | External trigger output (J10), constant-current IR LED driver (J11) |
| Flashing and debug | USB-C for eMMC flashing (J12), USB-C console through **CP2102N** (J13), RP2040 SWD (J7) |
| Power input | 12 VDC barrel jack, 5.5 × 2.5 mm, with fuse, reverse-polarity protection and **TPS26631** eFuse (U18) |
| RTC | Built into the CM5, CR2032 backup cell (BT1) |
| PCB | 160 × 110 mm, 6 layers, 1.6 mm thick, all components on the top side |

## 2. System Architecture

```mermaid
flowchart LR
    CAM0["Camera 0<br/>J8"] -->|"MIPI0"| CM5["U1 Raspberry Pi CM5"]
    CAM1["Camera 1<br/>J9"] --> MUX["U40 TS3DV642<br/>selected by SW8"]
    MUX -->|"MIPI1"| CM5
    CM5 --> MUX --> DSI["DSI display<br/>J19"]
    CM5 --> HDMI["Micro HDMI<br/>J4"]
    CM5 <-->|"PCIe x1"| SSD["M.2 SSD<br/>J1"]
    CM5 <-->|"1000BASE-T"| ETH["RJ45<br/>T1"]
    CM5 <--> USB["USB 3.0 x2<br/>J3"]
    CM5 <-->|"SPI0"| CAN["U2, U5 CAN FD<br/>J6"]
    CM5 <-->|"UART, SWD"| RP["U3 RP2040"]
    RP <-->|"SPI"| IMU["U7 IMU"]
    RP --> PWM["PWM x6<br/>J15"]
    ENC["Encoder x2<br/>J17, J18"] --> RP
    ESTOP["Emergency stop<br/>J14"] --> RP
    RP -->|"trigger"| TRIG["J10"]
    RP --> IR["IR LED<br/>J11"]
```

## 3. Connectors & Pinout

| Connector | Location | Function | Pinout |
| --- | --- | --- | --- |
| **J2** | Top edge | 12 VDC power input | Center positive |
| **T1** | Top edge | Gigabit Ethernet | RJ45 |
| **J3** | Top edge | USB 3.0 Type-A, stacked | USB 3.0 |
| **J4** | Top edge | Display | Micro HDMI, Type D |
| **J12** | Top edge | CM5 eMMC flashing | USB-C, USB 2.0 |
| **J13** | Top edge | CM5 console through CP2102N | USB-C, USB 2.0 |
| **J8** | Right edge | Camera 0, silkscreen `CSI_CAMERA_1` | 1 `3V3` · 22 `GND` |
| **J9** | Right edge | Camera 1, silkscreen `CSI_CAMERA_2` | 1 `3V3` · 22 `GND` |
| **J6** | Left edge | CAN FD | 1 `5V` · 2 `CANH` · 3 `CANL` · 4 `GND` |
| **J16** | Left edge | CM5 UART2, 3.3 V logic | 1 `5V` · 2 `TX` · 3 `RX` · 4 `CTS` · 5 `RTS` · 6 `GND` |
| **J14** | Left edge | Emergency stop, normally closed contact | 1 and 2 |
| **J15** | Bottom edge | 5 V PWM for servos or ESCs | 1 `5V` · 2–7 `PWM1`–`PWM6` · 8 `GND` |
| **J17**, **J18** | Bottom edge | Encoder 1, encoder 2 | 1 `5V` · 2 `A` · 3 `B` · 4 `Z` · 5 `GND` |
| **J7** | Bottom edge | RP2040 SWD | 1 `SWCLK` · 2 `GND` · 3 `SWDIO` |
| **J20** | Bottom edge | 5 V supply for the DSI display | 1 `5V` · 2 `5V` · 3 `GND` |
| **J10** | Bottom edge | Camera trigger | 1 `TRIG` · 2 `GND` · 3 `TRIG` · 4 `GND` · 5 `VTRIG` |
| **J11** | Bottom edge | IR LED | 1 `LED+` · 2 not connected · 3 `LED−` |
| **J19** | On board | DSI display | 1 `3V3` · 22 `GND` |
| **J1** | On board | SSD | M.2 Key M |
| **J5** | On board | 5 V fan, 4-wire | 1 `5V` · 2 `PWM` · 3 `GND` · 4 `TACHO` |

> [!WARNING]
> J8, J9 and J19 are numbered in reverse compared with the Raspberry Pi 22-pin cable: cable pin *n* lands on connector pin *23 − n*. Check against the actual cable and camera before connecting anything.

### Switches, buttons, jumpers and LEDs

| Reference | Function |
| --- | --- |
| **SW1** `BOOT / WP` | Switch 1: puts the CM5 in eMMC flashing mode. Switch 2: write-protects the EEPROM |
| **SW2** | CM5 power button |
| **SW3** `TERM 120R` | Turn both switches on to connect the CAN termination |
| **SW4** `BOOTSEL`, **SW5** `RUN` | Puts the RP2040 in bootloader mode, resets the RP2040 |
| **SW6**, **SW7** | User buttons for the CM5 and the RP2040 |
| **SW8** `CAM1 / DSI` | Selects camera 1 or the DSI display. Change it only with the power off |
| **JP1**, **JP2** | Close to disable Wi-Fi, close to disable Bluetooth |
| **JP3** `VTRIG` | Selects the trigger level: 1.8 V (default) or 3.3 V |
| **D1** green, **D2** yellow | CM5 power, CM5 activity |
| **D8**, **D9**, **D10** | `+5V`, `+3.3V` and `M2_3.3V` present |
| **D12**, **D13** | Console transmit, console receive |
| **D3**, **D5** | SSD activity, RP2040 status |
| **D15**, **D16**, **D17** | User LEDs `SYS` and `CAM`, emergency stop indicator |

### Flashing the operating system to eMMC

1. Turn the power off and set SW1 switch 1 to ON.
2. Connect J12 to a computer first, then apply 12 V to J2.
3. Run [`rpiboot`](https://github.com/raspberrypi/usbboot), then write the operating system with Raspberry Pi Imager.
4. Turn the power off, set SW1 switch 1 back to OFF, unplug J12, then apply power again.

J12 does not power the board.

## 4. GPIO Map

| CM5 | Function | CM5 | Function |
| --- | --- | --- | --- |
| GPIO4, 5, 6, 7 | UART2 `TX`, `RX`, `CTS`, `RTS` to J16 | GPIO18, 19 | `SYS` and `CAM` LEDs |
| GPIO8, 9, 10, 11 | SPI0 `CE0`, `MISO`, `MOSI`, `SCLK` to CAN | GPIO20 | Button SW6 |
| GPIO12, 13 | UART to RP2040: `TX`, `RX` | GPIO22, 23, 24 | RP2040 `RUN`, `SWDIO`, `SWCLK` |
| GPIO14, 15 | Console `TX`, `RX` | GPIO25 | CAN interrupt |
| GPIO16, 17, 21, 26, 27 | Power fault inputs: USB 1, USB 2, display, eFuse, external 5 V | CAM_GPIO0 | Power enable for both cameras |

| RP2040 | Function | RP2040 | Function |
| --- | --- | --- | --- |
| GPIO0, 1 | UART to CM5: `TX`, `RX` | GPIO20, 21 | IMU `INT1`, `FSYNC` |
| GPIO2–7 | PWM1–PWM6 | GPIO22 | PWM enable, active low |
| GPIO8, 9, 10 | Encoder 1 `A`, `B`, `Z` | GPIO23 | Emergency stop state |
| GPIO11, 12, 13 | Encoder 2 `A`, `B`, `Z` | GPIO24 | Button SW7 |
| GPIO14 | Camera trigger | GPIO25, 28 | Status LED, emergency stop LED |
| GPIO15 | IR LED brightness (PWM) | GPIO26, 27 | ADC: input voltage, input current |
| GPIO16, 17, 18, 19 | IMU SPI: `MISO`, `CS`, `SCK`, `MOSI` | GPIO29 | Not connected |

Encoder signals pass through the inverting buffer U39, so the RP2040 reads them inverted. The direction of rotation is still correct because A and B are both inverted, but the `Z` pulse must be read as active low.

## 5. Power

| Rail | Source | Supplies |
| --- | --- | --- |
| `VIN_EFUSE` | J2 → fuse F1 → reverse-polarity protection Q1 → eFuse U18, 5 A limit | Three buck converters, IR LED driver, emergency stop circuit |
| `+5V` | **LT8645S** (U19), IC rated for 8 A | CM5, USB, HDMI, fan, DSI display, `+5V_EXT` |
| `M2_3.3V` | **LMR33630** (U20), 3 A, enabled by the CM5 | SSD |
| `+3.3V` | **LMR33630** (U21), 3 A, enabled after the CM5 starts | RP2040, IMU, CAN, cameras |
| `+5V_EXT` | **TPS2065C** (U30), 1 A | J6, J15, J16, J17, J18 |

> [!WARNING]
> - Use a **12 VDC, 5 A, center-positive** adapter. The circuit works from 10 V, and the J2 jack is rated for 24 V at most.
> - `+5V_EXT` supplies a total of **1 A** shared by all five connectors. Servos and motors need their own power supply.

When the emergency stop contact opens, U32 disables all six PWM outputs in hardware, independent of firmware.

## 6. PCB

| Parameter | Value |
| --- | --- |
| Size | 160 × 110 mm, 4 × M3 mounting holes, 3 fiducials |
| Stackup | JLC06161H-3313, 1 oz outer copper, 0.5 oz inner copper |
| Layers | `F.Cu` components and high-speed signals · `In1` GND · `In2` low-speed signals · `In3` power · `In4` GND · `B.Cu` high-speed signals |
| Routing style | X-Y rule: horizontal on `In2`, vertical for low-speed traces on `B.Cu`, buses routed as parallel bundles |
| 90 Ω pairs | PCIe, USB 3.0, USB 2.0: 0.161 mm wide, 0.25 mm gap |
| 100 Ω pairs | HDMI, MIPI, Ethernet: 0.1278 mm wide, 0.25 mm gap |
| P/N skew | Tuned to 0 mm, except one USB 2.0 pair at 0.04 mm (calculated from the layout) |
| CM5 antenna | Module placed at the right edge, with an 8.5 × 15 mm copper-free area under the antenna on all 6 layers |

| Connector side | Top side |
| :---: | :---: |
| ![3D view of the connector side](images/board_3D_ports.jpg) | ![3D view of the top side](images/board_top.jpg) |

| Bottom side | `F.Cu`: components, high-speed signals |
| :---: | :---: |
| ![3D view of the bottom side](images/board_bottom.jpg) | ![F.Cu layer](images/F_cu.png) |

| `In1.Cu`: GND | `In2.Cu`: low-speed signals |
| :---: | :---: |
| ![In1.Cu layer](images/In1_cu.png) | ![In2.Cu layer](images/In2_cu.png) |

| `In3.Cu`: power | `In4.Cu`: GND |
| :---: | :---: |
| ![In3.Cu layer](images/In3_cu.png) | ![In4.Cu layer](images/In4_cu.png) |

| `B.Cu`: high-speed signals, vertical traces |
| :---: |
| ![B.Cu layer](images/B_cu.png) |

All images are rendered from the KiCad files, not photos of a real board.

## 7. Project Files

```text
Stereo_Vision_Brain/
├── Stereo_Vision_Brain.kicad_pro    # open this file first
├── Stereo_Vision_Brain.kicad_sch    # CM5 sheet
├── ssd-m2.kicad_sch                 # M.2 slot
├── can-fd.kicad_sch                 # CAN FD
├── rp2040.kicad_sch                 # RP2040, flash, IMU
├── usb3_a.kicad_sch                 # USB 3.0
├── screen.kicad_sch                 # HDMI, DSI
├── power.kicad_sch                  # power supplies
├── ethernet.kicad_sch               # Ethernet
├── camera.kicad_sch                 # cameras, trigger, IR LED
├── flash-debug.kicad_sch            # USB-C for eMMC flashing, console
├── io.kicad_sch                     # PWM, encoders, UART, emergency stop
├── Stereo_Vision_Brain.kicad_pcb    # 6-layer PCB
├── Stereo_Vision_Brain.kicad_dru    # custom design rules
├── sym-lib-table, fp-lib-table      # library tables, pointing to lib/
├── lib/                             # symbols, footprints, 3D models
├── schematic.pdf                    # schematic, 11 pages
└── images/                          # 3D views and layer images
```

### Opening the project

1. Install **KiCad 10** or later. Older versions cannot open these files.
2. Download the repository, or run `git clone https://github.com/minhtenlado/Stereo_Vision_Brain.git`.
3. Open `Stereo_Vision_Brain.kicad_pro`.

No extra libraries are needed: all symbols, footprints and 3D models are in [`lib/`](lib/). When copying the project, keep `lib/` next to the `.kicad_pro` file.

## 8. Project Status

**Done**

- [x] 11-page schematic.
- [x] 6-layer PCB fully routed, 314 nets matching the schematic.
- [x] P/N length matching for the differential pairs.
- [x] Self-contained library, with no dependency on the KiCad standard libraries.

**Before ordering boards**

- [ ] Run the final ERC and DRC in KiCad 10.
- [ ] Check the pin order of J8, J9 and J19 against the actual camera and display cables.
- [ ] Export Gerber, drill, BOM and component placement files.

In the BOM, U1 stands for two 100-pin Hirose DF40C-100DS-0.4V(51) receptacles and four 1.5 mm spacers, not the CM5 module itself.

**After assembling the prototype**

- [ ] Measure the power rails, current draw and temperature of U18, U19, U20 and U21.
- [ ] Test PCIe, USB 3.0, Ethernet, HDMI, both cameras and the DSI display.
- [ ] Test CAN FD, PWM, encoders, IMU, trigger and the emergency stop circuit.
- [ ] Write the RP2040 firmware.

## 9. License

- **Hardware:** this repository has no `LICENSE` file yet. Making it public does not grant permission to copy, modify or commercialize the design.
- **Third-party libraries and 3D models:** these keep their own licenses, see [`lib/README.md`](lib/README.md).

---

**Designed by Phan Huynh Van Do** · **2026**
