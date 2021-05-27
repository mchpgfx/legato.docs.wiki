# ![Microchip Technology](images/mhgs.png) Getting Started With Composer

With Legato composer, you can develop on Microchip PIC32 and SAM devices – MCU & MPU. Using cohesive UI design technology and legato graphics library, composer minimizing your time-to-market and maximizing your cost savings.

## License

Legato Composer uses the  [MPLAB® Harmony License](https://github.com/automaate/gfx/blob/master/mplab_harmony_license.md).

## System Requirements 

Your computer should meet the [recommended system requirements](https://microchipdeveloper.com/mplabx:requirements). 

## Software Requirements

The MPLAB® Harmony framework can be downloaded directly from the Harmony [GitHub](https://github.com/Microchip-MPLAB-Harmony) site, or you can use the [framework downloader tool](https://microchipdeveloper.com/harmony3:mhc-overview) from within the [MPLAB® X IDE](https://microchipdeveloper.com/mplabx:start).

#### Windows

All Legato Composer dependency libraries are bundled alongside the executable.

Fresh installs of the Windows operation system may be lacking a **Microsoft Visual Studio C/C++ runtime library**.  The runtime library can be downloaded from [Microsoft's Website](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0).

#### Linux

Legato Composer is has been tested using Ubuntu 18 LTS and Ubuntu 20 LTS.  The following dependencies need to be installed on the system: 

| Name | Package Name |
| ---- | --- |
| [FreeType](https://www.freetype.org/) | libfreetype6-dev|
| [FreeImage](https://freeimage.sourceforge.io/) | libfreeimage-dev |
| [Zlib](http://www.zlib.net/) | libzlib-dev |

These can be installed through the system package management system using the command **'sudo apt-get install libfreetype6-dev libfreeimage-dev libzlib-dev'**.

#### MacOS

The Legato Composer MacOS application bundle can be found in the folder 'gfx/middleware/legato/composer/macos'.

There is a known issue with cloning and downloading MacOS application bundles from the MPLAB® Harmony graphics repository.  The Git tool does not preserve the executable bit on the actual Legato Composer application executable.  Users will need to update the execute permission on the file 'gfx/middleware/legato/composer/macos/composer.app/Contents/MacOS/composer'.  

[How to Set File Permissions in Mac OS](https://www.macinstruct.com/tutorials/how-to-set-file-permissions-in-mac-os-x/)

Once this is updated the application will properly launch as expected through the MHC tool and MacOS Finder applications.

***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues).