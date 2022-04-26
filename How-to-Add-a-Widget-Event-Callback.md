# ![Microchip Technology](images/mhgs.png) How to Create A Widget Event Callback

Graphics does not exist in a vaccum.  The whole point of Graphics **User Interface** is to provide human-machine interaction.

The previous guide [How to Add a Screen Event](./How-to-Add-a-Screen-Event) introduces event by teaching how to create an event to trigger a screen transition.  This guide teaches event callback and how to add an event callback to a widget.

## Event Callbacks

Event callbacks can:

* Call Legato graphics library functions to update the user interface
* Call a driver or peripheral library (PLIB) function to control hardware
* Call application funcations for busines logic operations

Different widgets have various kinds of events to add callbacks to.

![Screen and Event Callback](images/screen_and_widget_event_callback.png)

## Enabling Event Callbacks with the Event Manager

The Event Manager is an interface to enable/disable event callbacks for a screen as well as for all the even-capable widgets in that screen.

In the Graphics Composer, press Event Manager under the Project menu item to access the Event Manager interface.

![Event Manager](images/using_the_event_manager.png)

## Enabling Event Callbacks via the Object Editor

You can enable/disable screen and widget event callbacks by using the Object Editor also.

The events for the screen will show-up in the Object Editor window when you select the screen in the Screens sub-window.
![Screen Event Callbacks Object Editor](images/screen_event_object_editor.png)

The events for the widget will show-up in the Object Editor window when you select the widget in the Screen Tree sub-window.
![Widget Event Callbacks Object Editor](images/widget_event_object_editor.png)


## Implementing Event Callbacks

Callback functions for enabled events are declared and called by the library.

Event callback functions must be user-defined in application code.

![Event Callback Code Generation](images/eventcallback_code_generation.png)

### Event Callbacks Best Practice

* Define all callback functions for a screen and widgets inside a screen-specific application source file.  This makes for a cleaner project since screen-specific code are in one source file.

![Screen Specific Application Source Files](images/screen_specific_app_source_files.png)

### Example: Adding Event Callbacks to Screen Specific Application Source File

Here is an example of how to add event callbacks for a screen named "Screen0".  The callbacks are for several button widgets to activate some LEDS.

In MPLABX:

a) Add a new C source file by right-clicking on Source Files, then go to New > Other

![Add a new C source file](images/add_a_new_source_file.png)

b) Set Categories to C

c) Set File Types to ‘C Source File’

d) Click ‘Next’

![Set file type](images/set_file_type.png)

e) Set File Name to app_Screen0

f) Click Finish to complete

![File name and click Finish](images/filename_click_finish.png)

g) Open the file app_Screen0.c

![Open Screen File](images/open_screen_file.png)

h) Include the header file definitions.h

i) Add the Widget Callback Definitions (HINT: Copy the function declarations from the screen header file and just add the definition)

![Add Callback Definitionas](images/add_callback_definitions.png)

**NOTE: LEDx_On/Off macros are pre-defined in the SAM E70 XULT board BSP. If these macros are not available for your board, use MHC Pin Configuration to add these LED macros**


## Event Filters - Custom Event Handling

Event filters can be used to add or 'override' default widget event handling.

The allow events like **Touch Down/Up/Move, Change Language, Widget Paint, Widget Move, Widget Resized, Widget Focus** to be handled in Application Code.

Event filters can also be used to 'mute' specific events from being handled.

![Custom Event Handling With Event Filters](images/custom_eevnt_handling_with_event_filter.png)


***

# Next Step

At this point, you’re ready generate, build and run your application. This tutorial series is complete.


***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 Graphics Example Applications at MPLAB® Discover](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=Legato)
* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)