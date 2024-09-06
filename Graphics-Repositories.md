# Repository Structures

The MGS Harmony is separated into two types: Library repositories and Application repositories.  

The library repositories contain graphics library middleware code, graphics driver code, touch controller driver code, and tools.  A library repository is needed for code generation.

The application repositories contain MGS Harmony graphics demo applications projects. These projects can run out-of-the-box using MPLABX. They are generated to a specific version of the library repository on release.

# Repository List

## Library Repositories

|  Repository   |  Description  |
| ------------- | ------------- |
| [gfx](https://github.com/Microchip-MPLAB-Harmony/gfx)  | This repository contains the latest MGS Harmony library code and tools. It is updated regularly. It does not contain any applications. It has a [reference page](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/apps) to graphics repositories compatible with MGS Harmony. |
| [gfx_aria](https://github.com/Microchip-MPLAB-Harmony/gfx_aria) | This repository contains code and tools for the obsoleted Aria Graphics library, as well as Aria graphics demo applications. **This repository should not be co-located with the gfx repo. This is published for archival purposes. It should only be used in place of gfx.**|

## Application Repositories

| Repository | Product family |
| ---------- | -------------- |
| [gfx_apps_sam_9x75](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/sam9x75-ug/) | Graphics Application examples for SAM9X7 family |
| [gfx_apps_sam_d5x_e5x](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/same5xd5x-ug/) | Graphics Application examples for SAM D5x/E5x family|
| [gfx_apps_pic32mz_da](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/pic32mzda-ug/) | Graphics Application examples for: <br> PIC32MZ Graphics (DA) Family <br> PIC32MZ Graphics (DAK/DAL/DAR/DAS) Family |
| [gfx_apps_pic32cz_ca](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics Application examples for PIC32CZ CA Family |
| [gfx_apps_pic32cm_le_ls](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics Application examples for PIC32CM LE/LS Family |
| [gfx_apps_pic32mz_ef](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics Application examples for PIC32MZ Embedded Connectivity with Floating Point Unit (EF) Family |
| [gfx_apps_sam_9x60](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics and Image Sensor Application examples for SAM9X60 family |
| [gfx_apps_sam_a5d2](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics and Image Sensor Application examples for SAMA5D2 family |
| [gfx_apps_sam_c20_c21](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics Application examples for SAM C20/C21 Family |
| [gfx_apps_sam_e70_s70_v70_v71](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Graphics Application examples for SAM E70/S70/V70/V71 Family |
| [gfx_apps_sam_l22](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Segmented LCD Application examples for SAM L22 Family |
| [gfx_apps](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mgs/dev-kits/) | Obsolete Graphics Application repository with Aria and Legato applications |

# Methods to Download

The Harmony graphics repositories can be downloaded directly from their respective GitHub repositories, GUI-based GitHub tools such as [SourceTree](https://www.sourcetreeapp.com/)/[GitHub Desktop](https://desktop.github.com/), or using the Content Manager in the [MPLAB® Code Configurator (MCC)](https://www.microchip.com/en-us/tools-resources/configure/mplab-code-configurator).

# Download repositories using MPLAB® Code Configurator 

The MCC comes pre-installed with MPLABX. Please refer to the [MCC Content Manager Reference](https://onlinedocs.microchip.com/pr/GUID-59CD948B-61B1-4D9E-A1FC-A92994535410-en-US-5/index.html) on steps on using MCC.