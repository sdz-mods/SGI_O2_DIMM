# SGI O2 128MB DRAM Module

Open hardware files for a replacement 128 MB DRAM module for the Silicon Graphics O2 workstation.

This design was created to use currently available (in production), off-the-shelf components. The repository contains the editable CAD files, schematic PDF, BOM, pick-and-place data, Gerbers, JLCPCB production package, and photos for the `O2_DRAM_128MB` revision `A00` module.

![SGI O2 128MB DRAM module](7.PHOTOS/S1.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S2.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S3.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S4.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S5.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S6.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S7.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S8.png)
![SGI O2 128MB DRAM module](7.PHOTOS/S9.jpg)


## Background

The SGI O2 uses proprietary memory modules, and original high-capacity parts are not always easy to find. This board is intended as a manufacturable 128 MB replacement module using modern PCB production and obtainable memory/support ICs.

## Repository Contents

| Folder | Contents |
| --- | --- |
| `1.SCH_BRD/` | Editable schematic and board files in Autodesk Eagle format. These can also be imported into other EDA tools, such as KiCad. |
| `2.SCH_PDF/` | Schematic exported as PDF. |
| `3.P&P/` | Pick-and-place files. |
| `4.BOM/` | Full bill of materials exported from the design. |
| `5.GERBER/` | Gerber, drill, outline, legend, soldermask, and copper layer files, plus a zipped Gerber package. |
| `6.JLC/` | Files prepared for JLCPCB assembly: Gerber zip, BOM, and CPL. |
| `7.PHOTOS/` | Reference photos of the assembled module. |

## Design Summary

- Target system: Silicon Graphics O2
- Module capacity: 128 MB
- Board revision: `A00`
- CAD format: Eagle `.sch` and `.brd`
- PCB copper layers: 6, exported as `copper_l1.gbr` through `copper_l6.gbr`

Major active components in the BOM:

- `U3`-`U20`: 18 x `IS42S16400N-7TL` SDRAM devices
- `U1`: `SN74ALVCH16721DGG` Flip-Flop
- `U2`: `CDCVF2510APW` PLL clock driver

The remaining populated parts are decoupling/bulk capacitors and one ferrite bead.

## Manufacturing Notes

For JLCPCB production, use the files in `6.JLC/`:

1. Upload `O2_DRAM_128MB_GERBER.zip` as the PCB Gerber package.
2. Upload `BOM.csv` as the assembly bill of materials.
3. Upload `CPL.csv` as the component placement file.

Important PCB settings from the project documentation:

- Thickness: 1.2 mm
- Surface finish: ENIG
- Gold fingers: yes
- Edge beveling: not required
- JLC stackup: `JLC06121H-3313A` preferred, or `JLC06121H-3313`

