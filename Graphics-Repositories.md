# Repository Structures

The MHGS is separated into two types: Library repositories and Application repositories.  

The library repositories contain graphics library middleware code, graphics driver code, touch controller driver code, and tools.  A library repository is needed for code generation.

The application repositories contain MPLABX graphics demo applications projects. These projects can run out-of-the-box using MPLABX. They are generated to a specific version of the library repository on release.

# Repository List

## Library Repositories

|  Repository   |  Description  |
| ------------- | ------------- |
| [gfx](https://github.com/Microchip-MPLAB-Harmony/gfx)  | This repository contains the latest Legato Graphics library code and tools. It is updated regularly. It does not contain any applications. It has a [reference page](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/apps) to graphics repositories compatible with Legato graphics. |
| [gfx_aria](https://github.com/Microchip-MPLAB-Harmony/gfx_aria) | This repository contains code and tools for the obsoleted Aria Graphics library, as well as Aria graphics demo applications. **This repository should not be co-located with the gfx repo. This is published for archival purposes. It should only be used in place of gfx.**|

# Methods to Download

The Harmony graphics repositories can be downloaded directly from their respective GitHub repositories, GUI-based GitHub tools such as [SourceTree](https://www.sourcetreeapp.com/)/[GitHub Desktop](https://desktop.github.com/), or using the Content Manager in the [MPLAB® Code Configurator (MCC)](https://www.microchip.com/en-us/tools-resources/configure/mplab-code-configurator).

# Download repositories using MPLAB® Code Configurator 

The MCC comes pre-installed with MPLABX. Please refer to the [MCC Content Manager Reference](https://onlinedocs.microchip.com/pr/GUID-59CD948B-61B1-4D9E-A1FC-A92994535410-en-US-5/index.html) on steps on using MCC.