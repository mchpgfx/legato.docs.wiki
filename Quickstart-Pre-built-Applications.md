# ![Microchip Technology](images/mhgs.png) Quickstart Prebuilt Applications

Quickstart prebuilt applications let you start with MPLAB® Harmony Graphics Suite in about 30 seconds. These applications should give you a ready-made starting point for writing your graphics apps with MPLAB® Harmony Graphics Suite.

These applications were created using Microchip [supported development boards](Supported-Development-Boards). 

To find a detailed description of these applications, see [Examples and Demonstrations](https://microchip-mplab-harmony.github.io/gfx/00548.html).

Follow the steps below to run a quickstart application.

|## Step 1: Get the Quickstart app

1. Download the applicable [repositories](Graphics-Repositories).

## Step 2: Import the Quickstart app

1. Open the MPLAB® X IDE and select **File->Open Project**

![Microchip Technology](images/existingproj1.png)

2. Navigate to the **`apps`/`legato_quickstart/firmware`** and select one of the [MPLAB® X quickstart projects](Application-Demonstrations). Then click the **Open Project** button.

3. Under **Projects**, right-click project name, select **Set as Main Project**.

## Step 3: Launch MPLAB® Harmony Configurator (MHC)
1. After the project opens, start the MPLAB® Harmony Configurator. In the MPLAB® X IDE, select **_`Tools->Embedded->MPLAB® Harmony Configurator`_**.
2. Select the path to the folder containing the MPLAB® Harmony framework and click **Launch**.
3. The Configuration Database Setup window opens. Select **[] gfx**, then click Launch.
4. After MHC is loaded, observe the **Project Graph**.

## Step 4. Generate Source Code
1. When done, click the **Save** icon before generating the code, as shown below.

![Microchip Technology](images/save_mhc_step1.png)

2. Save the configuration in its default location when prompted.

3. Click on the **Code Generate** button, as shown below, to start generating code.

![Microchip Technology](images/generate_code_step1.png)

4. Click on the **Generate** button in the **Generate Project** window, keeping the default settings as shown below.
If prompted to save the configuration, click **Save**.

![Microchip Technology](images/generate_code_step2.png)

MHC will include all the MPLAB® Harmony library files and generate the code based on the MHC selections. The generated code would add files and folders to your Harmony project.

## Step 5. Program Device

1. Clean and build your application by clicking the **Clean and Build** button below.

![Microchip Technology](images/clean_and_build_icon.png)

2. Program your application to the device by clicking the **Make and Program** button below.

![Microchip Technology](images/make_and_program.png)

3. Observe in the MPLABX console output window for successful deployment.

4. Review the Quickstart [application documentation](Application-Demonstrations) to confirm matching output on display.

***
## Next Steps
* Build and run our [applications](Application-Demonstrations)
* Understand our [board support facilities](Quickstart-Board-Support-Application)
* Learn how to [build new applications](Build-a-New-Application)

***
If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

** Do you think this page is helpful**? Send [feedback](issues).
