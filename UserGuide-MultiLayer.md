# ![Microchip Technology](images/MCHP-MGS-LOGO-H-BLK.png) Multi-Layer User Guide

## What is the Multi-layering in graphics?


### Multi-layering Composition


<details><summary>Click here to expand details</summary>
<p>


* A layer is a virtual construct that can hold graphical elements.
* Multi-layering is the combining of layers into a single images.
* It creates the illusion that all those elements are parts of the same scene.


![Multi-Layer Compositing](images/multi_layer_compositing_sw.png)


</p>
</details>


### Software-based Compositing


<details><summary>Click here to expand details</summary>
<p>

* In this scheme, the graphics library combines the elements from multiple source layers into a single frame.
* This requires CPU processing power and bus bandwidth, which can become significant for large resolution layers.


![Software-based Multi-layer Compositing](images/multi_layer_compositing.png)


</p>
</details>


### Hardware Compositing


<details><summary>Click here to expand details</summary>
<p>

* Integrated display controllers such as the [GLCD](https://ww1.microchip.com/downloads/en/DeviceDoc/54_GLCD_60001379A.pdf) and the [LCDC](https://www.microchip.com/wwwproducts/en/SAM9X60) supports multiple hardware overlays.
* Each overlay has its own frame buffer.
* The graphics library renders to each overlay frame buffer depending on the draw requirement.
* The display controller composites the overlays into a single frame.
* It becomes a form of hardware graphics acceleration.
* **Dynamic content with minimal load on the CPU, and no GPU needed.**


![Hardware Accelerated Multi-Layer Compositing](images/multi_layer_compositing_hw.png)


</p>
</details>


## How to setup multiple layers in MPLAB® Harmony Graphics?


### From MPLAB® Harmony Graphics Composer


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**

* Hardware Overlays are supported in Legato and Composer using Layers.


![Multi-Layer in Composer](images/multi_layer_mhgc_howto.png)


NOTE: If you have a hard time viewing this image, right-click and open the image in a new tab to enlarge it.


* Here is a visualization of what goes on behind the scenes.


![Multi-Layer Behind the Scenes](images/multi_layer_behind_the_scenes.png)


</p>
</details>


## What are some Multi-layering best practices?


### Pro Tip #1: Use Multi-layers to overlay dynamic content


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**

(This is an example from [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD))


![Multi-Layer for Dynamic Content](images/multi_layer_pro_tip_dashboard.png)


</p>
</details>


### Pro Tip #2: Layers are often ideal for UI Controls


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**

(This is an example from [Legato Video Player](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_VIDEO_PLAYER))


![Multi-Layer Overlay UI Control](images/multi_layer_pro_tip_video_player.png)


</p>
</details>


### Pro Tip #3: Use layers for semi-transparent effects


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**


![Multi-Layer for transparency](images/multi_layer_pro_tip_transparency_effect.png)


</p>
</details>


### Pro Tip #4: Layers can be used as sprite animators


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**

#### Use the [GLCD](https://ww1.microchip.com/downloads/en/DeviceDoc/54_GLCD_60001379A.pdf) or the [LCDC](https://www.microchip.com/wwwproducts/en/SAM9X60) for needle sprite animation

* Pre-rotated needle images are stored in DDR/SDRAM
* Upper layers are used to display the needles
* To start the animation, the layer start address is set to the location of the images in DDR/SDRAM
* The GLCD/LCDC layer position is also adjusted to show the needles at the correct location on the screen

(This is an example from [Legato Dashboard](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=LEGATO_DASHBOARD))


![Multi-Layer for sprite animation](images/multi_layer_pro_tip_sprite_animation.png)


</p>
</details>


### Pro Tip #5: Use layers for sliding menus or panels


<details><summary>Click here to expand details</summary>
<p>

**IMPORTANT NOTE: Multi-layering in MPLAB® Harmony Graphics relies on display controllers with hardware overlay support.  For software-based multi-layering, the recommendation is to use a single layer in the [Screen Designer](https://github.com/mchpgfx/legato.docs/wiki/Understanding-Composer) window.  The panel widget can be used as the virtual layer construct.**

* Create an oversized Layer in MPLAB® Harmony Graphics Composer
  * Add all the menu widgets to the layer
  * Only widgets that will slide should be in this layer
* Set the display controller x-stride using the display controller PLIB
* To move the layer to the left, add the x-offset position (in bytes) of the menu to the start address of the frame buffer in the display controller
* **Fast and smooth motion can be achieved with very little CPU usage and without a GPU**


</p>
</details>

### Pro Tip #6: If you are using multiple screens in your design, ensure all the screens have the same number of layers

<details><summary>Click here to expand details</summary>
<p>

It is best practice to set all the screens in your design with the maximum number of layers needed for any one screen. For example, if you need three layers in screen 1 and only one layer in screen 2, please enable all three layers in screen 2 as well. You can add a clear panel widget to the layers that are unused.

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
