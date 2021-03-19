# ![Microchip Technology](images/mhgs.png) Getting Started With Composer

With Legato composer, you can develop on Microchip PIC32 and SAM devices – MCU & MPU. Using cohesive UI design technology and legato graphics library, composer minimizing your time-to-market and maximizing your cost savings.

## License

Legato Composer uses the  [MPLAB Harmony License](https://github.com/automaate/gfx/blob/master/mplab_harmony_license.md).

## System Requirements 

Your computer should meet the [recommended system requirements](https://microchipdeveloper.com/mplabx:requirements). 

## Software Requirements

The MPLAB Harmony framework can be downloaded directly from the Harmony [GitHub](https://github.com/Microchip-MPLAB-Harmony) site, or you can use the [framework downloader tool](https://microchipdeveloper.com/harmony3:mhc-overview) from within the [MPLAB® X IDE](https://microchipdeveloper.com/mplabx:start).

#### Windows

The Windows application dependencies are bundled with the executable.

Fresh installs of the Windows operation system may be lacking a Microsoft Visual Studio C/C++ runtime library.  The runtime library can be downloaded from [Microsoft's Website](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0).

#### Linux

Legato composer is supported for Linux Platforms. Linux GFX v3.7.0 and later distributions may need to install additional libraries before Legato composer will run. At a minimum, Composer requires these Linux items: 

| Name | Dependency |
| ---- | --- |
| [qt version 5.14.1](https://www.qt.io/download) | Qt5Core, Qt5Gui, QtSNetwork, Qt5Test, Qt5Widgets, Qt5Xml |
| [FreeType](https://www.freetype.org/) | libfreetype6-dev|
| [FreeImage](https://freeimage.sourceforge.io/) |libfreeimage-dev |
| [Zlib](http://www.zlib.net/) | libzlib-dev |

#### MacOSX

Legato Composer is supported on MacOS and the application bundle can be found in the folder 'gfx/middleware/legato/composer/macos'.

There is a known with cloning and downloading MacOS application bundles from the MPLAB Harmony graphics repository.  The Git tool does not preserve the executable bit on the actual Legato Composer application executable.  Users will need to update the execute permission on the file 'gfx/middleware/legato/composer/macos/composer.app/Contents/MacOS/composer'.  Once this is updated the application will properly launch as expected through the MHC tool and MacOS Finder applications.

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues).