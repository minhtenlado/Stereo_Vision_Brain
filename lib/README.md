# Thư viện KiCad của Stereo Vision Brain

Thư mục này chứa toàn bộ symbol, footprint và mô hình 3D mà schematic và PCB đang dùng. `sym-lib-table` và `fp-lib-table` ở thư mục gốc trỏ vào đây bằng `${KIPRJMOD}`, nên mở project trên máy khác không cần cài thêm thư viện. Thông tin về bo nằm ở [README chính](../README.md).

| Đường dẫn | Nội dung |
| --- | --- |
| `symbols/Stereo_Vision_Brain.kicad_sym` | 71 symbol |
| `footprints/Stereo_Vision_Brain.pretty/` | 70 footprint |
| `3dmodels/` | 66 mô hình STEP |

## Linh kiện chính

| Trên bo | Symbol | Footprint |
| --- | --- | --- |
| U1 | `CM5108064B` | `MODULE_CM5108064B` |
| U2 | `MCP2518FD-xQBB` | `DFN-14-1EP_3x4.5mm_P0.65mm_EP1.65x4.25mm` |
| U3 | `RP2040` | `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm_ThermalVias` |
| U4 | `74LVC1G07` | `SOT-23-5` |
| U5 | `MCP2558FD-xSN` | `SOIC-8_3.9x4.9mm_P1.27mm` |
| U6 | `W25Q128JVS` | `SOIC-8_5.3x5.3mm_P1.27mm` |
| U7 | `ICM-42688-P` | `Bosch_LGA-14_3x2.5mm_P0.5mm` |
| U8, U11, U14, U15, U16, U22, U23 | `TPD4E05U06DQA` | `USON-10_2.5x1.0mm_P0.5mm` |
| U9, U12, U27, U28 | `USBLC6-2SC6` | `SOT-23-6` |
| U10, U13, U30, U41 | `TPS2065CDBV` | `SOT-23-5` |
| U17 | `TPS2051CDBV` | `SOT-23-5` |
| U18 | `TPS26631PWP` | `HTSSOP-20-1EP_4.4x6.5mm_P0.65mm_EP3.4x6.5mm_Mask2.96x2.96mm_ThermalVias` |
| U19 | `LT8645S` | `Analog_LQFN-32-6EP_4x6mm_P0.5mm_ThermalVias` |
| U20, U21 | `LMR33630ADDA` | `Texas_HSOP-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` |
| U24, U25 | `TPS22917DBV` | `SOT-23-6` |
| U26 | `AL8860WT` | `TSOT-23-5` |
| U29 | `CP2102N-Axx-xQFN24` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm_ThermalVias` |
| U31 | `TCMT1103` | `SOP-4_4.4x2.6mm_P1.27mm` |
| U32 | `74AHCT541` | `TSSOP-20_4.4x6.5mm_P0.65mm` |
| U33–U37 | `SRV05-4` | `SOT-23-6` |
| U38 | `74LVC2G34` | `SOT-23-6` |
| U39 | `74LV14` | `TSSOP-14_4.4x5mm_P0.65mm` |
| U40 | `TS3DV642` | `WQFN-42-1EP_3.5x9mm_P0.5mm_EP2.05x7.55mm_ThermalVias` |
| Q1 | `CSD19537Q3` | `VSON-8_3.3x3.3mm_P0.65mm_NexFET` |
| T1 | `RJ45_WE_74991114412` | `WE-RJ45_74991114412` |
| J1 | `M2_Slot_KeyM_H5.8_2230-2280` | `M2_Slot_KeyM_H5.8_2242-2280` |
| J2 | `Barrel_Jack_MountingPin` | `BarrelJack_CUI_PJ-063BH_Horizontal` |
| J3 | `USB3_A_Stacked_48406-0001` | `USB3_A_Molex_48406-0001_Horizontal_Stacked` |
| J4 | `HDMI_Micro-D_46765-1001` | `HDMI_Micro-D_Molex_46765-1xxx` |
| J8, J9, J19 | `525592253` | `CSI_Camera_connector` (Molex 52559-2253) |
| J12, J13 | `USB_C_Receptacle_USB2.0_16P` | `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` |
| FL1 | `Choke_CommonMode_FerriteCore_1423` | `L_CommonModeChoke_TDK_ACT45B` |
| F1 | `Fuse` | `Fuse_Littelfuse-NANO2-451_453` |

Điện trở, tụ, cuộn cảm, LED và các connector JST dùng symbol chung (`R`, `C`, `L`, `LED`, `Conn_01x0N_MountingPin`...) với footprint theo kích thước hoặc mã linh kiện.

File 3D trùng tên với footprint, trừ chín trường hợp:

| Footprint | File 3D |
| --- | --- |
| `MODULE_CM5108064B` | `CM5108064B.step`, và `CM5_connector.step` dùng hai lần |
| `Analog_LQFN-32-6EP_4x6mm_P0.5mm_ThermalVias` | `LQFN-32_4x6mm_LT8645S.step` |
| `DFN-14-1EP_3x4.5mm_P0.65mm_EP1.65x4.25mm` | `VDFN-14-1EP_3x4.5mm_P0.65mm.step` |
| `HTSSOP-20-1EP_4.4x6.5mm_P0.65mm_EP3.4x6.5mm_Mask2.96x2.96mm_ThermalVias` | `HTSSOP-20-1EP_4.4x6.5mm_P0.65mm_EP3.4x6.5mm.step` |
| `M2_Slot_KeyM_H5.8_2242-2280` | `M2_Slot_KeyM_H5.8_2280.step` |
| `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm_ThermalVias` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm.step` |
| `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm_ThermalVias` | `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm.step` |
| `Texas_HSOP-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` | `HSOP-8-1EP_3.9x4.9mm_P1.27mm_EP2.41x3.1mm.step` |
| `WQFN-42-1EP_3.5x9mm_P0.5mm_EP2.05x7.55mm_ThermalVias` | `WQFN-42-1EP_3.5x9mm_P0.5mm.step` |

Lỗ bắt vít, fiducial, jumper hàn và ba điểm đo TP1–TP3 không có mô hình 3D vì không phải linh kiện.

## Dùng lại trong project khác

1. Chép thư mục `lib/` vào cạnh file `.kicad_pro` của project đó.
2. Vào **Preferences > Manage Symbol Libraries**, thẻ **Project Specific Libraries**, thêm `${KIPRJMOD}/lib/symbols/Stereo_Vision_Brain.kicad_sym`.
3. Vào **Preferences > Manage Footprint Libraries**, cũng ở thẻ đó, thêm `${KIPRJMOD}/lib/footprints/Stereo_Vision_Brain.pretty`.
4. Đặt nickname `Stereo_Vision_Brain` cho cả hai, vì symbol gọi footprint theo tên này.

Không đổi tên thư mục `lib/`, vì đường dẫn 3D trong footprint là `${KIPRJMOD}/lib/3dmodels/`.

## Khác với thư viện gốc

- Pad tản nhiệt và via dưới U3, U29, U40, chân GND của U1, chân 3 và 8 của `USON-10`, chân GND của cổng USB-C nối thẳng vào vùng đồng (Solid), giống trên bo.
- Footprint `HDMI_Micro-D_Molex_46765-1xxx` thu nhỏ vùng cấm và đặt clearance 0.1 mm để đi được dây ra khỏi cổng.
- Footprint `USB3_A_Molex_48406-0001_Horizontal_Stacked` dùng thermal gap 0.25 mm ở bốn chân GND.
- Footprint filter của connector và LED bỏ phần tên thư viện để khớp với tên thư viện chung ở đây.
- Mọi symbol và footprint đã đổi sang tên thư viện `Stereo_Vision_Brain`.

## Nguồn và giấy phép

| Thành phần | Nguồn | Giấy phép |
| --- | --- | --- |
| `CM5108064B` (symbol, footprint, STEP), symbol `525592253` và `RJ45_WE_74991114412`, footprint `CSI_Camera_connector` và `WE-RJ45_74991114412` | SnapMagic Search (SnapEDA), đã chỉnh sửa | [CC BY-SA 4.0](https://support.snapmagic.com/en/articles/2957814-what-is-the-license-for-symbols-and-footprints) kèm Design Exception 1.0 |
| `WE-RJ45_74991114412.step` | Würth Elektronik | Theo điều khoản của Würth Elektronik |
| `M2_Slot_KeyM_H5.8_*` (symbol, footprint, STEP) | [minhtenlado/kicad-m2-ssd-library](https://github.com/minhtenlado/kicad-m2-ssd-library) | MIT |
| `CSI_Camera_connector.step`, `USB3_A_Molex_48406-0001_Horizontal_Stacked.step`, `CM5_connector.step` | Vẽ đơn giản theo kích thước linh kiện. Chỉ để xem vị trí, không dùng để kiểm tra lắp vỏ | Thuộc project này |
| `LQFN-32_4x6mm_LT8645S.step`, `VDFN-14-1EP_3x4.5mm_P0.65mm.step`, `WQFN-42-1EP_3.5x9mm_P0.5mm.step`, `L_CommonModeChoke_TDK_ACT45B.step`, `Fuse_Littelfuse-NANO2-451_453.step` | Vẽ theo kích thước trong datasheet | Thuộc project này |
| Symbol `LT8645S`, `TS3DV642`; footprint `Analog_LQFN-32-6EP_4x6mm_P0.5mm_ThermalVias`, `L_CommonModeChoke_TDK_ACT45B` | Vẽ theo datasheet | Thuộc project này |
| Symbol `C_0402_10pF_16V_NP0_YAGEO`, `C_0603_100nF_25V_X7R_Murata`, `C_1206_100uF_10V_X5R_Murata` | Thư viện linh kiện của DevBriX | Theo DevBriX |
| Phần còn lại | Thư viện chuẩn KiCad 10, một số đã chỉnh sửa | CC-BY-SA 4.0 kèm [ngoại lệ cho thiết kế điện tử](https://www.kicad.org/libraries/license/) |
