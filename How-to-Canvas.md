# ![Microchip Technology](images/mhgs.png) Graphics Canvas User Guide

## What is the Graphics Canvas?
### Virtual Display

A ‘Virtual Display’ software layer for:

* Storing or pre-rendering frame data using GFX Library
* Configuring the Display Controller Layers to display the Frames
* Applying effects like Motion, Sprite Animation, Cropping and Fade In/Out using Display Controller Layers


![Legato Graphics Canvas Architecture](images/canvas_architecture_diagram.png)


**A Canvas Object contains frame information**
* Buffer address, resolution, color mode
* Layer ID, size, position, alpha
* Layer effects status and settings

**A Canvas Object is assigned a HW Layer in the Display Controller**
**Application calls Canvas APIs to set Display and Effects settings**


![Legato Graphics Canvas Application Diagram](images/canvas_application_timer_diagram.png)
