# ![Microchip Technology](images/mhgs.png) Graphics Canvas User Guide

## What is the Graphics Canvas?

<details><summary>Click here to expand details</summary>
<p>

### Virtual Display

A ‘Virtual Display’ software layer for:

* Storing or pre-rendering frame data using the Legato Graphics Library
* Configuring the Display Controller Layers to display the Frames
* Applying effects like Motion, Sprite Animation, Cropping and Fade In/Out using Display Controller Layers


![Legato Graphics Canvas Architecture](images/canvas_architecture_diagram.png)


### Canvas Objects


**A Canvas Object contains frame information**
* Buffer address, resolution, color mode
* Layer ID, size, position, alpha
* Layer effects status and settings

**A Canvas Object is assigned a HW Layer in the Display Controller**
**Application calls Canvas APIs to set Display and Effects settings**


![Legato Graphics Canvas Object Diagram](images/canvas_object_diagram.png)


### Canvas Effects


Graphics Canvas can be used to display a frame in various ways – cropped, translated, alpha blended, etc.

Graphics Canvas has ready-to-use APIs to apply ‘Effects’ like Motion or Fade In/Out


![Legato Graphics Canvas Application Diagram](images/canvas_application_timer_diagram.png)

</p>
</details>


## How to Configure Graphics Canvas in MPLAB® Harmony Configurator?


<details><summary>Click here to expand details</summary>
<p>


Graphics Canvas is added as a component between the Legato component and the graphics controller component.


![Legato Graphics Canvas MHC Component Diagram](images/canvas_mhc_project_configuration.png)


Here are some of the settings in the Graphics Canvas component


![Legato Graphics Canvas Component Settings](images/canvas_mhc_configuration_options.png)


</p>
</details>


## How to interface Graphics Canvas with Application Code?


<details><summary>Click here to expand details</summary>
<p>

In application code, make sure to include the follow header files:

* **gfx_canvas.h** – Core module, private functions, glue code to library and display controller driver
* **gfx_canvas_api.h** – Public module, interface functions


This is an example of how Graphics Canvas should be initialized:


![Legato Graphics Canvas App Init](images/canvas_code_app_initialization.png)


This is an example of how Graphics Canvas API should be accessed during application runtime operations:


![Legato Graphics Canvas App Runtime](images/canvas_code_app_runtime.png)


</p>
</details>
