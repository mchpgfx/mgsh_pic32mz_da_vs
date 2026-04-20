
# MGS Quickstart for PIC32MZ DA Curiosity with 4.3" WQVGA Display

This is a Microchip Graphics Suite (MGS) Harmony quickstart project for the **PIC32MZ DA Curiosity Development Kit (EV87D54A)** with the **High-Performance 4.3" WQVGA Display Module with maXTouch Technology (AC320005-4)**.

## User Guide

For complete setup instructions, hardware configuration, and getting started information, refer to the official user guide:

**[PIC32MZ DA User Guide for Microchip Graphics Suite (MGS)](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/pic32mzda-ug/)**

## Hardware Requirements

- **Development Board**: [PIC32MZ DA Curiosity Development Kit (EV87D54A)](https://www.microchip.com/en-us/development-tool/EV87D54A)
- **Display**: [High-Performance 4.3" WQVGA Display Module with maXTouch Technology (AC320005-4)](https://www.microchip.com/en-us/development-tool/AC320005-4)
- **Device**: PIC32MZ2064DAR176

## About the PIC32MZ DA

The PIC32MZ DA is a high-performance 32-bit microcontroller running up to 200 MHz. It features:
- Integrated Graphics Controller (GLCD) with 32MB DDR2 SDRAM
- 2D GPU for hardware-accelerated graphics
- Display support up to WVGA resolution
- Integrated graphics LCD controller with layer blending
- USB, Ethernet, and CAN connectivity
- Extensive peripheral set for embedded applications

## Project Structure

| Path                                       | Purpose                                                                                                                             |
|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| _build                                     | The [CMake build tree](https://cmake.org/cmake/help/latest/manual/cmake.1.html#introduction-to-cmake-buildsystems), can be deleted. |
| cmake                                      | Generated [CMake](https://cmake.org/) files. May be deleted if user.cmake has not been added                                        |
| .vscode                                    | See [VSCode](https://code.visualstudio.com/docs/getstarted/settings)                                                                |
| .vscode\settings.json                      | Workspace specific settings                                                                                                         |
| .vscode\mgs_qs_pic32mz_da_wqvga.mplab.json | The MPLAB project file, should not be deleted                                                                                       |
| out                                        | Final build artifacts                                                                                                               |
