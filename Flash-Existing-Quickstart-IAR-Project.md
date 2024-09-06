# ![Microchip Technology](images/MCHP-MGS-LOGO-H-BLK.png) IAR Build Quickstart Project

Build an existing Quickstart Project. You’ll start by loading launching IAR Workbench, open the quickstart workspace, compile the project.

# Launch Workbench

Launch IAR EW for arm.   

![Microchip Technology](images/iar_ide.PNG)

# Load Quickstart into Workspace

Load the quickstart workspace. You have the option of loading any IAR workspace. In this example we will load  [legato_qs_e70_xu_tm4301b.IAR](https://github.com/Microchip-MPLAB-Harmony/gfx_apps_sam_e70_s70_v70_v71/tree/master/apps/legato_quickstart).

Under **File** menu, select **Open Workspace**.

![Microchip Technology](images/iar_open_workspace_menu.PNG)

In the file dialog, select the *.eww* file. In our example, we will use:
[legato_qs_e70_xu_tm4301b.IAR](https://github.com/Microchip-MPLAB-Harmony/gfx_apps_sam_e70_s70_v70_v71/tree/master/apps/legato_quickstart)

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

In this guide, you learned to program an existing quickstart IAR project. The steps were to launch IAR Workbench for ARM, load an existing quickstart application, build an program the project onto your development board.

# Next Step

Go to the next guide in this series to create a new IAR project: [Create New IAR Project](./Create-New-Quickstart-IAR-Project)

***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start)
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***
