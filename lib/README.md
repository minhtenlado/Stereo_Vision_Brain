# Stereo Vision Brain KiCad Library

This folder holds every symbol, footprint and 3D model used by the schematic and PCB. `sym-lib-table` and `fp-lib-table` in the project root point here through `${KIPRJMOD}`, so the project opens on another computer without installing extra libraries. For information about the board, see the [main README](../README.md).

| Path | Contents |
| --- | --- |
| `symbols/Stereo_Vision_Brain.kicad_sym` | 71 symbols |
| `footprints/Stereo_Vision_Brain.pretty/` | 70 footprints |
| `3dmodels/` | 66 STEP models |

## Main components

| Reference | Symbol | Footprint |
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

Resistors, capacitors, inductors, LEDs and JST connectors use generic symbols (`R`, `C`, `L`, `LED`, `Conn_01x0N_MountingPin`...) with footprints chosen by size or part number.

Each 3D file has the same name as its footprint, with nine exceptions:

| Footprint | 3D file |
| --- | --- |
| `MODULE_CM5108064B` | `CM5108064B.step`, plus `CM5_connector.step` used twice |
| `Analog_LQFN-32-6EP_4x6mm_P0.5mm_ThermalVias` | `LQFN-32_4x6mm_LT8645S.step` |
| `DFN-14-1EP_3x4.5mm_P0.65mm_EP1.65x4.25mm` | `VDFN-14-1EP_3x4.5mm_P0.65mm.step` |
| `HTSSOP-20-1EP_4.4x6.5mm_P0.65mm_EP3.4x6.5mm_Mask2.96x2.96mm_ThermalVias` | `HTSSOP-20-1EP_4.4x6.5mm_P0.65mm_EP3.4x6.5mm.step` |
| `M2_Slot_KeyM_H5.8_2242-2280` | `M2_Slot_KeyM_H5.8_2280.step` |
| `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm_ThermalVias` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm.step` |
| `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm_ThermalVias` | `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm.step` |
| `Texas_HSOP-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` | `HSOP-8-1EP_3.9x4.9mm_P1.27mm_EP2.41x3.1mm.step` |
| `WQFN-42-1EP_3.5x9mm_P0.5mm_EP2.05x7.55mm_ThermalVias` | `WQFN-42-1EP_3.5x9mm_P0.5mm.step` |

Mounting holes, fiducials, solder jumpers and the three test points TP1–TP3 have no 3D model because they are not physical parts.

## Reusing the library in another project

1. Copy the `lib/` folder next to that project's `.kicad_pro` file.
2. In **Preferences > Manage Symbol Libraries**, on the **Project Specific Libraries** tab, add `${KIPRJMOD}/lib/symbols/Stereo_Vision_Brain.kicad_sym`.
3. In **Preferences > Manage Footprint Libraries**, on the same tab, add `${KIPRJMOD}/lib/footprints/Stereo_Vision_Brain.pretty`.
4. Use the nickname `Stereo_Vision_Brain` for both, because the symbols refer to their footprints by this name.

Do not rename the `lib/` folder: the footprints load their 3D models from `${KIPRJMOD}/lib/3dmodels/`.

## Changes from the original libraries

- The thermal pads and vias under U3, U29 and U40, the GND pins of U1, pins 3 and 8 of `USON-10`, and the GND pins of the USB-C ports connect solidly to the copper zones, as on the board.
- `HDMI_Micro-D_Molex_46765-1xxx` has a smaller keepout area and 0.1 mm clearance so that traces can leave the connector.
- `USB3_A_Molex_48406-0001_Horizontal_Stacked` uses a 0.25 mm thermal gap on its four GND pins.
- The footprint filters of the connectors and LEDs no longer include a library name, so they match this combined library.
- All symbols and footprints now use the library name `Stereo_Vision_Brain`.

## Sources and licenses

| Item | Source | License |
| --- | --- | --- |
| `CM5108064B` (symbol, footprint, STEP), symbols `525592253` and `RJ45_WE_74991114412`, footprints `CSI_Camera_connector` and `WE-RJ45_74991114412` | SnapMagic Search (SnapEDA), modified | [CC BY-SA 4.0](https://support.snapmagic.com/en/articles/2957814-what-is-the-license-for-symbols-and-footprints) with Design Exception 1.0 |
| `WE-RJ45_74991114412.step` | Würth Elektronik | Würth Elektronik terms apply |
| `M2_Slot_KeyM_H5.8_*` (symbol, footprint, STEP) | [minhtenlado/kicad-m2-ssd-library](https://github.com/minhtenlado/kicad-m2-ssd-library) | MIT |
| `CSI_Camera_connector.step`, `USB3_A_Molex_48406-0001_Horizontal_Stacked.step`, `CM5_connector.step` | Simplified models drawn to the component dimensions. For visual placement only, not for enclosure fit checks | Part of this project |
| `LQFN-32_4x6mm_LT8645S.step`, `VDFN-14-1EP_3x4.5mm_P0.65mm.step`, `WQFN-42-1EP_3.5x9mm_P0.5mm.step`, `L_CommonModeChoke_TDK_ACT45B.step`, `Fuse_Littelfuse-NANO2-451_453.step` | Drawn from datasheet dimensions | Part of this project |
| Symbols `LT8645S`, `TS3DV642`; footprints `Analog_LQFN-32-6EP_4x6mm_P0.5mm_ThermalVias`, `L_CommonModeChoke_TDK_ACT45B` | Drawn from the datasheet | Part of this project |
| Symbols `C_0402_10pF_16V_NP0_YAGEO`, `C_0603_100nF_25V_X7R_Murata`, `C_1206_100uF_10V_X5R_Murata` | DevBriX component library | DevBriX terms apply |
| Everything else | KiCad 10 standard libraries, some modified | CC-BY-SA 4.0 with an [exception for electronic designs](https://www.kicad.org/libraries/license/) |
