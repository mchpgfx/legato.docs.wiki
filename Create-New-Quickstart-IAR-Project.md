# ![Microchip Technology](images/MCHP-MGS-LOGO-H-BLK.png) Create New Quickstart IAR Project

Create a new Quickstart IAR Project. You’ll start by launching the standalone version of MHC, create a new Harmony3 project, set IAR as the IDE, launch Composer, build and program your project.

# Launch Stanalone MHC

MHC project can be loaded in stand-alone mode.

Launch MHC. Go to MHC folder directory (/<*Harmonypath*>/mhc/) and double click the runmhc.bat file.

![Microchip Technology](images/run_standalone_mhc.png)

Under **File** menu, click **New Configuration**.

![Microchip Technology](images/mhc_new_configuration.png)

Set **Project Configuration** options as illustrated:

![Microchip Technology](images/mhc_new_project.png)

When the **Configuration Database Setup** dialog is displayed, select **Launch**

<!-- ![Microchip Technology](images/mhc_new_project.png) -->

# Set Compiler Option

MHC can be configured to use one of three compiler options. For this project, we will use IAR. Under **Configuration Options**, set **Compiler** to **IAR**.

![Microchip Technology](images/iar_compiler_option.png)

# Create a E70 based application

Load SAM E70 BSP into the workspace. Under **Available Components**, expand Board Support Packages (BSPs).  Double-click **SAM E70 Explained Ultra BSP**.

Load SAM E70 Graphics Template for 4.3 display into workspace. Under **Available Components**, expand **Graphics/Templates** double-click **MGS Harmony w/ PDA TM4301b Display**.

When **Confirm Component Auto-Activation?** dialog is displayed, select **Yes**.

![Microchip Technology](images/cnga_confirm_activation1.png)

When **Confirm Component Auto-Activation?** dialog is displayed for FreeRTOS, select **No**.

![Microchip Technology](images/cnga_no_rtos.png)

When **Confirm Attachment Auto-Connect?** dialog is displayed for maxtouch, select **Yes**.

![Microchip Technology](images/cnga_auto_connect_maxtouch.png)

When **Confirm Component Deactivation?** dialog is displayed , select **Yes**.

When **Confirm Component Auto-Activation?** dialog is displayed for SCM LCC, TWIHS, I2C, and TIME select **Yes**.

![Microchip Technology](images/cnga_confirm_activation2.png)

When **Confirm Attachment Auto-Connect?** dialog is displayed for SCM LCC TMR and I2C, select **Yes**.

![Microchip Technology](images/cnga_confirm_auto_connect.png)

When **Confirm Attachment Auto-Connect?** dialog is displayed for  LCC TMR, select **Yes**.

![Microchip Technology](images/cnga_confirm_auto_connect2.png)

# Create a simply pre-configured graphics design

![Microchip Technology](images/launch_composer.png)

 Design your UI - For a walkthrough with Legato composer that teaches some development fundamentals, check out tutorial [How to create a New Project](./How-to-Use-New-Project-Wizard).  Besure to select **start with basic template** and set your resolution to 480x272 instead of the default.

## Generate Harmony3 code and IAR project files

Click the generate button icon

![Microchip Technology](images/generate_code_step1.png)

![Microchip Technology](images/generate_code_step2.png)

 Save configuration and generaton project. MHC will generate all required projects files including a skeleton application code. These files are located in the project. 

 MHC will create the IAR project directory **legato_qs_e70_xu_tm4301b.IAR** and create all Harmony3 project files. The follwing files are created:

 * legato_quickstart_e70_xult_wqvga.ewp
 * legato_quickstart_e70_xult_wqvga.eww        - IAR project file
 * legato_quickstart_e70_xult_wqvga.h3state

For more information on IAR file extensions see [IAR file types](https://www.iar.com/support/tech-notes/ide/which-files-should-be-version-controlled/).

# Launch Workbench

Launch IAR EW for arm.   

![Microchip Technology](images/iar_ide.PNG)

# Load Quickstart into Workspace

Load the quickstart workspace. You have the option of loading any IAR workspace. In this example we will load  **legato_qs_e70_xu_tm4301b.IAR**.

Under **File** menu, click **Open Workspace**.

![Microchip Technology](images/iar_open_workspace_menu.PNG)

In the file dialog, select the *.eww* file. In our example, we will use: **legato_qs_e70_xu_tm4301b.IAR**.

![Microchip Technology](images/iar_open_workspace_file.PNG)

# Build Quickstart

Build the quickstart workspace.

Under **Project** menu, select **Rebuild All**.

![Microchip Technology](images/iar_rebuild_workspace.PNG)

# Program Quickstart

Build the quickstart workspace. You will have to ensure the debugger drvier is set for your target.

Under **Project** menu, select **Options**. Under **Categories**, select **Debugger**. Set **Driver** option to **CMSIS_DAP**. Select **Ok**.

![Microchip Technology](images/iar_set_debugger.PNG)

Under **Project** menu, select **Download and Debug**.

![Microchip Technology](images/iar_debug_workspace.PNG)

# Summary

In this guide, you learned to create a new IAR Harmony3 project. The steps were to launch the standalone version of MHC, create a configuration, and load a preexisting UI design. Then launch IAR Workbench for ARM, load the new quickstart application, build and program the project onto your development board.

# Next Step


***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start)
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***
