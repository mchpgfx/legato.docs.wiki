# ![Microchip Technology](images/mhgs.png) Graphics Canvas User Guide

## What is the Graphics Canvas feature?

**NOTE:** The Graphics Canvas feature is only supported for devices with internal graphics controller with layer support such as the PIC32MZ DA or the SAM 9x60. 


Click [here](https://youtu.be/gGD6TBCgQzg) for a visual demonstration of the Graphics Canvas feature.

<details><summary>Click here to expand details</summary>
<p>

### Virtual display

**Graphics Canvas is a virtual display**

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

 (This is an example from [Legato Climate Control](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_CLIMATE_CONTROL))


![Legato Graphics Canvas App Init](images/canvas_code_app_initialization.png)


This is an example of how Graphics Canvas API should be accessed during application runtime operations:


(This is an example from [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD))


![Legato Graphics Canvas App Runtime](images/canvas_code_app_runtime.png)


</p>
</details>


## How to use Graphics Canvas to add Move and Fade effects?


<details><summary>Click here to expand details</summary>
<p>

This is what needs to be set at application initialization:


(This is an example from [Legato Climate Control](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_CLIMATE_CONTROL))


![Legato Graphics Effects App Init](images/canvas_code_move_during_initialization.png)


Call this API to move a layer from one set of coordinates to another.  Delta is the speed adjustment:


(This is an example from [Legato Climate Control](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_CLIMATE_CONTROL))


![Legato Graphics Canvas Move Effect Code](images/canvas_code_move_translate_effect.png)


Call this API to fade a layer from one alpha value to another in step value:


(This is an example from [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD))


![Legato Graphics Canvas Fade Effect Code](images/canvas_code_move_fade_effect.png)


</p>
</details>


## How to use Graphics Canvas to add Sprite Animation effects?


<details><summary>Click here to expand details</summary>
<p>

### Sprite Animation

* Graphics Canvas can be used to do sprite animation of multiple RAW images in memory
* Images must have the same color mode as Canvas Object
* A graphics controller layer is assigned to the Canvas Object
* The Pixel Buffer for the Canvas Object is updated to the address of the current image to be shown


![Legato Graphics Canvas Sprite Animation Explanation](images/canvas_sprite_animation_diagram.png)


### Example Code

Here is how to call canvas APIs to execute sprite animations:


(This is an example from [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD))


![Legato Graphics Canvas Sprite Animation Code](images/canvas_code_sprite_runtime.png)


</p>
</details>

## How to use Graphics Canvas to create smooth screen transitions?

<details><summary>Click here to expand details</summary>
<p>

As seen in [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD), Graphics Canvas can be used to create smooth screen transition.


[![Smooth Screen Transition Example](videos/canvas_screen_transition_example.gif)](https://youtu.be/LrQuhkFQ_co)

Click the image or [here](https://youtu.be/LrQuhkFQ_co) to see video demonstration.


Here are the steps to do it:
1. Use 2 canvas objects per layer

> For static screen (normal screen size)

> For sliding screen transition (oversized to 2x width)

2. Start with Screen 0 in Canvas 0
3. Copy Canvas 0 buffer to Left Side of Canvas 1
4. Show Left Side of Canvas 1 (Screen 0)
5. Switch to Screen 1, GFX Library draws on Canvas 0
6. Copy Canvas 0 (screen 1) to right side of Canvas 1 (**gfxcCopyBuffer**)
7. Use Canvas Move to slide Canvas 1 from left (Screen 0) to right (Screen 1) (**gfxcStartEffectMove**)
8. Show Canvas 0 for Screen 1


![Smooth Screen Transition Setup Diagram](images/canvas_screen_transition_diagram.png)


</p>
</details>


***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 Graphics Example Applications at MPLAB® Discover](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=Legato)
* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start)
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues).
