# ![Microchip Technology](images/mhgs.png) Double Buffering: [Legato](https://microchip-mplab-harmony.github.io/gfx/) vs [Aria](https://github.com/Microchip-MPLAB-Harmony/gfx_aria)

## Aria: Single Buffer

The draw algorithms can paint pixels directly into the display [frame buffer](https://en.wikipedia.org/wiki/Framebuffer) in Aria Graphics Library.  This the most simplistic method and requires the least amount of memory.  The drawback is visually observable [**screen tearing**](https://en.wikipedia.org/wiki/Screen_tearing), since the display controller has to refresh the display at a much higher rate than the pixels are updated by the draw algorithms.

![Aria Single Buffer Draw](images/aria_single_buffer_draw.png)

## Aria: Double Buffer

Screen tearing can be eliminated by using two frame buffers. This scheme doubles the memory requirement.  

The draw algorithms update the **back/write buffer**. The display controller reads from **front/read buffer**.


![Aria Back Buffer Draw](images/aria_double_buffer_draw_1.png)


The buffers roles are swapped at [V-BLANK](https://en.wikipedia.org/wiki/Vertical_blanking_interval). The front/read buffer is now the back/write buffer for the draw algorithms and the display controller reads from the former back/write buffer, now the front/read buffer.


![Aria Front Buffer Read](images/aria_double_buffer_draw_2.png)


The last step is for the draw algorithm to apply the same updates to the former front/read buffer such that the content from both buffers are in-sync.


![Aria Front Buffer Read](images/aria_double_buffer_draw_3.png)


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 Graphics Example Applications at MPLAB® Discover](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=Legato)
* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start)
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](issues).
