# Stereo Vision Brain — Raspberry Pi CM5 Carrier Board

**6-layer carrier board for the Raspberry Pi Compute Module 5, made for stereo-vision robots: two CSI cameras with a hardware trigger, NVMe SSD, Gigabit Ethernet, USB 3.0, CAN FD, and an RP2040 for motors, encoders and IMU. Designed in KiCad 10.**

![Module](https://img.shields.io/badge/Module-Raspberry%20Pi%20CM5-b5123e?style=flat-square)
![Co-processor](https://img.shields.io/badge/Co--processor-RP2040-7a2048?style=flat-square)
![KiCad](https://img.shields.io/badge/Designed%20with-KiCad%2010-3156a3?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-6%20copper%20layers-147d64?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-prototype%20pending-e7a12f?style=flat-square)

![Stereo Vision Brain, ảnh 3D](images/board_3D.jpg)

> [!IMPORTANT]
> **Trạng thái:** schematic và PCB đã đi dây xong. Bo **chưa chạy DRC lần cuối, chưa xuất file sản xuất và chưa được gia công**. Các việc còn lại nằm ở [mục 8](#8-project-status).

**Xem nhanh:** [Schematic PDF](schematic.pdf) · [Thư viện KiCad](lib/)

**Mục lục:** [1. Thông số](#1-specifications) · [2. Sơ đồ khối](#2-system-architecture) · [3. Đầu nối](#3-connectors--pinout) · [4. Chân GPIO](#4-gpio-map) · [5. Nguồn](#5-power) · [6. PCB](#6-pcb) · [7. Thư mục và cách mở](#7-project-files) · [8. Trạng thái](#8-project-status) · [9. Giấy phép](#9-license)

## 1. Specifications

| Hạng mục | Thông số |
| --- | --- |
| Module chính | **Raspberry Pi CM5** (U1, mã CM5108064B): 8 GB RAM, 64 GB eMMC, có Wi-Fi |
| Camera | 2 cổng MIPI CSI 4 lane, 22 chân 0.5 mm (J8, J9) |
| Màn hình | Micro HDMI (J4); MIPI DSI 4 lane (J19), dùng chung đường MIPI với camera J9 qua **TS3DV642** (U40) |
| SSD | Khe M.2 Key M (J1), PCIe x1, cỡ 2242 hoặc 2280 |
| Mạng | Gigabit Ethernet, RJ45 có sẵn biến áp (T1) |
| USB | 2 cổng USB 3.0 Type-A (J3), mỗi cổng giới hạn 1 A |
| CAN FD | **MCP2518FD** (U2) và **MCP2558FD** (U5), có điện trở đầu cuối bật bằng SW3 |
| Vi điều khiển phụ | **RP2040** (U3) kèm flash 16 MB (U6), nối CM5 qua UART và SWD |
| Cảm biến | IMU 6 trục **ICM-42688-P** (U7), nối RP2040 qua SPI |
| Điều khiển robot | 6 ngõ PWM 5 V, 2 encoder A/B/Z, nút dừng khẩn cách ly bằng optocoupler |
| Hỗ trợ camera | Xung trigger ra ngoài (J10), nguồn dòng cho đèn IR (J11) |
| Nạp và debug | USB-C nạp eMMC (J12), USB-C console qua **CP2102N** (J13), SWD cho RP2040 (J7) |
| Nguồn vào | Jack 12 VDC 5.5 × 2.5 mm, có cầu chì, chống ngược cực và eFuse **TPS26631** (U18) |
| RTC | RTC có sẵn trong CM5, pin CR2032 (BT1) |
| PCB | 160 × 110 mm, 6 lớp, dày 1.6 mm, linh kiện nằm hết ở mặt trên |

## 2. System Architecture

```mermaid
flowchart LR
    CAM0["Camera 0<br/>J8"] -->|"MIPI0"| CM5["U1 Raspberry Pi CM5"]
    CAM1["Camera 1<br/>J9"] --> MUX["U40 TS3DV642<br/>chọn bằng SW8"]
    MUX -->|"MIPI1"| CM5
    CM5 --> MUX --> DSI["Màn DSI<br/>J19"]
    CM5 --> HDMI["Micro HDMI<br/>J4"]
    CM5 <-->|"PCIe x1"| SSD["SSD M.2<br/>J1"]
    CM5 <-->|"1000BASE-T"| ETH["RJ45<br/>T1"]
    CM5 <--> USB["USB 3.0 x2<br/>J3"]
    CM5 <-->|"SPI0"| CAN["U2, U5 CAN FD<br/>J6"]
    CM5 <-->|"UART, SWD"| RP["U3 RP2040"]
    RP <-->|"SPI"| IMU["U7 IMU"]
    RP --> PWM["PWM x6<br/>J15"]
    ENC["Encoder x2<br/>J17, J18"] --> RP
    ESTOP["Dừng khẩn<br/>J14"] --> RP
    RP -->|"trigger"| TRIG["J10"]
    RP --> IR["Đèn IR<br/>J11"]
```

## 3. Connectors & Pinout

| Đầu nối | Vị trí | Dùng cho | Thứ tự chân |
| --- | --- | --- | --- |
| **J2** | Mép trên | Nguồn vào 12 VDC | Cực dương ở giữa |
| **T1** | Mép trên | Gigabit Ethernet | RJ45 |
| **J3** | Mép trên | USB 3.0 Type-A, hai tầng | USB 3.0 |
| **J4** | Mép trên | Màn hình | Micro HDMI, loại D |
| **J12** | Mép trên | Nạp eMMC của CM5 | USB-C, USB 2.0 |
| **J13** | Mép trên | Console của CM5 qua CP2102N | USB-C, USB 2.0 |
| **J8** | Mép phải | Camera 0, chữ in `CSI_CAMERA_1` | 1 `3V3` · 22 `GND` |
| **J9** | Mép phải | Camera 1, chữ in `CSI_CAMERA_2` | 1 `3V3` · 22 `GND` |
| **J6** | Mép trái | CAN FD | 1 `5V` · 2 `CANH` · 3 `CANL` · 4 `GND` |
| **J16** | Mép trái | UART2 của CM5, mức 3.3 V | 1 `5V` · 2 `TX` · 3 `RX` · 4 `CTS` · 5 `RTS` · 6 `GND` |
| **J14** | Mép trái | Nút dừng khẩn, tiếp điểm thường đóng | 1 và 2 |
| **J15** | Mép dưới | PWM 5 V cho servo hoặc ESC | 1 `5V` · 2–7 `PWM1`–`PWM6` · 8 `GND` |
| **J17**, **J18** | Mép dưới | Encoder 1, encoder 2 | 1 `5V` · 2 `A` · 3 `B` · 4 `Z` · 5 `GND` |
| **J7** | Mép dưới | SWD của RP2040 | 1 `SWCLK` · 2 `GND` · 3 `SWDIO` |
| **J20** | Mép dưới | Nguồn 5 V cho màn DSI | 1 `5V` · 2 `5V` · 3 `GND` |
| **J10** | Mép dưới | Trigger camera | 1 `TRIG` · 2 `GND` · 3 `TRIG` · 4 `GND` · 5 `VTRIG` |
| **J11** | Mép dưới | Đèn IR | 1 `LED+` · 2 để trống · 3 `LED−` |
| **J19** | Trong bo | Màn hình DSI | 1 `3V3` · 22 `GND` |
| **J1** | Trong bo | SSD | M.2 Key M |
| **J5** | Trong bo | Quạt 5 V, 4 dây | 1 `5V` · 2 `PWM` · 3 `GND` · 4 `TACHO` |

> [!WARNING]
> J8, J9 và J19 đánh số ngược với cáp 22 chân của Raspberry Pi: chân *n* của cáp nằm ở chân *23 − n* của đầu nối. Hãy so với cáp và camera thật trước khi cắm.

### Công tắc, nút nhấn, jumper và LED

| Ký hiệu | Chức năng |
| --- | --- |
| **SW1** `BOOT / WP` | Gạt 1: đưa CM5 vào chế độ nạp eMMC. Gạt 2: khóa ghi EEPROM |
| **SW2** | Nút nguồn của CM5 |
| **SW3** `TERM 120R` | Bật cả hai để nối điện trở đầu cuối CAN |
| **SW4** `BOOTSEL`, **SW5** `RUN` | Đưa RP2040 vào chế độ nạp, reset RP2040 |
| **SW6**, **SW7** | Nút người dùng của CM5, của RP2040 |
| **SW8** `CAM1 / DSI` | Chọn camera 1 hoặc màn DSI. Chỉ gạt khi đã tắt nguồn |
| **JP1**, **JP2** | Đóng để tắt Wi-Fi, tắt Bluetooth |
| **JP3** `VTRIG` | Chọn mức trigger 1.8 V (mặc định) hoặc 3.3 V |
| **D1** xanh lá, **D2** vàng | CM5 có nguồn, CM5 đang hoạt động |
| **D8**, **D9**, **D10** | Có `+5V`, `+3.3V`, `M2_3.3V` |
| **D12**, **D13** | Console đang phát, đang thu |
| **D3**, **D5** | SSD hoạt động, trạng thái RP2040 |
| **D15**, **D16**, **D17** | LED người dùng `SYS`, `CAM` và báo dừng khẩn |

### Nạp hệ điều hành vào eMMC

1. Tắt nguồn, gạt SW1 số 1 sang ON.
2. Cắm J12 vào máy tính rồi mới cấp 12 V vào J2.
3. Chạy [`rpiboot`](https://github.com/raspberrypi/usbboot), sau đó ghi hệ điều hành bằng Raspberry Pi Imager.
4. Ngắt nguồn, gạt SW1 số 1 về OFF, rút J12 rồi cấp nguồn lại.

J12 không cấp nguồn cho bo.

## 4. GPIO Map

| CM5 | Dùng cho | CM5 | Dùng cho |
| --- | --- | --- | --- |
| GPIO4, 5, 6, 7 | UART2 `TX`, `RX`, `CTS`, `RTS` ra J16 | GPIO18, 19 | LED `SYS`, `CAM` |
| GPIO8, 9, 10, 11 | SPI0 `CE0`, `MISO`, `MOSI`, `SCLK` tới CAN | GPIO20 | Nút SW6 |
| GPIO12, 13 | UART tới RP2040: `TX`, `RX` | GPIO22, 23, 24 | `RUN`, `SWDIO`, `SWCLK` của RP2040 |
| GPIO14, 15 | Console `TX`, `RX` | GPIO25 | Ngắt CAN |
| GPIO16, 17, 21, 26, 27 | Báo lỗi nguồn: USB 1, USB 2, màn hình, eFuse, 5 V ngoài | CAM_GPIO0 | Bật nguồn hai camera |

| RP2040 | Dùng cho | RP2040 | Dùng cho |
| --- | --- | --- | --- |
| GPIO0, 1 | UART tới CM5: `TX`, `RX` | GPIO20, 21 | `INT1`, `FSYNC` của IMU |
| GPIO2–7 | PWM1–PWM6 | GPIO22 | Cho phép PWM, mức thấp là bật |
| GPIO8, 9, 10 | Encoder 1 `A`, `B`, `Z` | GPIO23 | Trạng thái dừng khẩn |
| GPIO11, 12, 13 | Encoder 2 `A`, `B`, `Z` | GPIO24 | Nút SW7 |
| GPIO14 | Trigger camera | GPIO25, 28 | LED trạng thái, LED dừng khẩn |
| GPIO15 | Độ sáng đèn IR (PWM) | GPIO26, 27 | ADC đo điện áp vào, dòng vào |
| GPIO16, 17, 18, 19 | SPI của IMU: `MISO`, `CS`, `SCK`, `MOSI` | GPIO29 | Để trống |

Tín hiệu encoder đi qua cổng đảo U39 nên RP2040 đọc ngược mức. Chiều quay vẫn đúng vì A và B cùng đảo, còn xung `Z` phải đọc theo mức thấp.

## 5. Power

| Đường nguồn | Tạo từ | Cấp cho |
| --- | --- | --- |
| `VIN_EFUSE` | J2 → cầu chì F1 → chống ngược cực Q1 → eFuse U18, giới hạn 5 A | Ba mạch buck, đèn IR, mạch dừng khẩn |
| `+5V` | **LT8645S** (U19), IC định mức 8 A | CM5, USB, HDMI, quạt, màn DSI, `+5V_EXT` |
| `M2_3.3V` | **LMR33630** (U20), 3 A, bật khi CM5 cho phép | SSD |
| `+3.3V` | **LMR33630** (U21), 3 A, bật sau khi CM5 chạy | RP2040, IMU, CAN, camera |
| `+5V_EXT` | **TPS2065C** (U30), 1 A | J6, J15, J16, J17, J18 |

> [!WARNING]
> - Dùng adapter **12 VDC, 5 A, cực dương ở giữa**. Mạch chạy được từ 10 V, và jack J2 chỉ định mức tới 24 V.
> - `+5V_EXT` chỉ cấp tổng cộng **1 A** cho cả năm đầu nối. Servo và động cơ phải có nguồn riêng.

Khi nút dừng khẩn hở mạch, U32 ngắt cả sáu ngõ PWM bằng phần cứng, không phụ thuộc firmware.

## 6. PCB

| Thông số | Giá trị |
| --- | --- |
| Kích thước | 160 × 110 mm, 4 lỗ vít M3, 3 fiducial |
| Stackup | JLC06161H-3313, đồng ngoài 1 oz, đồng trong 0.5 oz |
| Các lớp | `F.Cu` linh kiện và tín hiệu nhanh · `In1` GND · `In2` tín hiệu chậm · `In3` nguồn · `In4` GND · `B.Cu` tín hiệu nhanh |
| Cách đi dây | Kiểu X-Y: `In2` đi ngang, dây chậm trên `B.Cu` đi dọc, các bus đi thành bó song song |
| Cặp 90 Ω | PCIe, USB 3.0, USB 2.0: rộng 0.161 mm, khe 0.25 mm |
| Cặp 100 Ω | HDMI, MIPI, Ethernet: rộng 0.1278 mm, khe 0.25 mm |
| Lệch P/N | Đã cân về 0 mm, riêng một cặp USB 2.0 còn 0.04 mm (tính từ file) |
| Anten CM5 | Module đặt sát mép phải, vùng 8.5 × 15 mm dưới anten không có đồng ở cả 6 lớp |

| Phía cổng kết nối | Mặt trên |
| :---: | :---: |
| ![Ảnh 3D phía cổng kết nối](images/board_3D_ports.jpg) | ![Ảnh 3D mặt trên](images/board_top.jpg) |

| Mặt dưới | `F.Cu`: linh kiện, tín hiệu nhanh |
| :---: | :---: |
| ![Ảnh 3D mặt dưới](images/board_bottom.jpg) | ![Lớp F.Cu](images/F_cu.png) |

| `In1.Cu`: GND | `In2.Cu`: tín hiệu chậm |
| :---: | :---: |
| ![Lớp In1.Cu](images/In1_cu.png) | ![Lớp In2.Cu](images/In2_cu.png) |

| `In3.Cu`: nguồn | `In4.Cu`: GND |
| :---: | :---: |
| ![Lớp In3.Cu](images/In3_cu.png) | ![Lớp In4.Cu](images/In4_cu.png) |

| `B.Cu`: tín hiệu nhanh, dây dọc |
| :---: |
| ![Lớp B.Cu](images/B_cu.png) |

Ảnh được dựng từ file KiCad, chưa phải ảnh bo thật.

## 7. Project Files

```text
Stereo_Vision_Brain/
├── Stereo_Vision_Brain.kicad_pro    # mở file này trước
├── Stereo_Vision_Brain.kicad_sch    # trang CM5
├── ssd-m2.kicad_sch                 # khe M.2
├── can-fd.kicad_sch                 # CAN FD
├── rp2040.kicad_sch                 # RP2040, flash, IMU
├── usb3_a.kicad_sch                 # USB 3.0
├── screen.kicad_sch                 # HDMI, DSI
├── power.kicad_sch                  # nguồn
├── ethernet.kicad_sch               # Ethernet
├── camera.kicad_sch                 # camera, trigger, đèn IR
├── flash-debug.kicad_sch            # USB-C nạp eMMC, console
├── io.kicad_sch                     # PWM, encoder, UART, dừng khẩn
├── Stereo_Vision_Brain.kicad_pcb    # PCB 6 lớp
├── Stereo_Vision_Brain.kicad_dru    # luật khoảng cách riêng
├── sym-lib-table, fp-lib-table      # khai báo thư viện, trỏ vào lib/
├── lib/                             # symbol, footprint, mô hình 3D
├── schematic.pdf                    # schematic, 11 trang
└── images/                          # ảnh 3D và ảnh từng lớp
```

### Mở project

1. Cài **KiCad 10** trở lên. Các bản cũ hơn không mở được file này.
2. Tải repo về, hoặc chạy `git clone https://github.com/minhtenlado/Stereo_Vision_Brain.git`.
3. Mở `Stereo_Vision_Brain.kicad_pro`.

Không cần cài thêm thư viện: symbol, footprint và mô hình 3D đều nằm trong [`lib/`](lib/). Khi sao chép, giữ `lib/` nằm cạnh file `.kicad_pro`.

## 8. Project Status

**Đã xong**

- [x] Schematic 11 trang.
- [x] PCB 6 lớp đi dây xong, 314 net khớp với schematic.
- [x] Cân độ dài P/N cho các cặp vi sai.
- [x] Thư viện nằm trọn trong project, mở được trên máy không cài thư viện KiCad.

**Trước khi đặt bo**

- [ ] Chạy ERC và DRC lần cuối trên KiCad 10.
- [ ] So thứ tự chân của J8, J9, J19 với cáp camera và cáp màn hình thật.
- [ ] Xuất Gerber, drill, BOM và tọa độ linh kiện.

U1 trong BOM là hai socket 100 chân Hirose DF40C-100DS-0.4V(51) và bốn trụ đỡ 1.5 mm, không phải module CM5.

**Sau khi lắp mẫu**

- [ ] Đo các đường nguồn, dòng tiêu thụ và nhiệt độ của U18, U19, U20, U21.
- [ ] Thử PCIe, USB 3.0, Ethernet, HDMI, hai camera và màn DSI.
- [ ] Thử CAN FD, PWM, encoder, IMU, trigger và mạch dừng khẩn.
- [ ] Viết firmware cho RP2040.

## 9. License

- **Phần cứng:** repo chưa có file `LICENSE`, nên việc công khai không đồng nghĩa với cho phép sao chép, sửa đổi hay thương mại hóa.
- **Thư viện và mô hình 3D của bên thứ ba:** giữ giấy phép riêng, xem [`lib/README.md`](lib/README.md).

---

**Designed by Phan Huynh Van Do** · **2026**
