# ![Microchip Technology](images/MCHP-MGS-LOGO-H-BLK.png) How to Add A Widget Event Filter

Graphics does not exist in a vaccum.  The whole point of Graphics **User Interface** is to provide human-machine interaction.

The previous guide [How to Add a Widget Event Callback](./How-to-Add-a-Widget-Event-Callback) teaches how to create an widget event callback to widget.  This guide teaches widget event filter and how to set one up.

## Event Filters - Custom Event Handling

Event filters can be used to add or 'override' default widget event handling.

The allow events like **Touch Down/Up/Move, Change Language, Widget Paint, Widget Move, Widget Resized, Widget Focus** to be handled in Application Code.

Event filters can also be used to 'mute' specific events from being handled.

![Custom Event Handling With Event Filters](images/custom_eevnt_handling_with_event_filter.png)

### Example: Adding a Touch Move Event Filter to a Label Widget

Here is an example of adding a move event filter to the label "Fast" in [Legato Quickstart](https://mplab-discover.microchip.com/v1?s0=Legato&s1=Quickstart).

![Legato Quickstart](images/lcug_legatu_quickstart.png)

1) Open app.c in MPLABX

![Open app.c](images/app_file_in_mplabx.png)

2) Include definitions.h header file in app.c

![Include definition.h](images/include_definition_h.png)

3) Define the event filter function.  This will definte the actions that will be used when a touch event is received by the target widget

![Define Event Filter function](images/define_event_filter_function.png)

Here is the code for reference:

<pre><code>
static leBool app_filterEvent(leWidget* target, leWidgetEvent* evt, void* data)
{
    switch(evt->id)
    {
        case LE_EVENT_TOUCH_DOWN:
        {
            evt->owner = target;
            evt->accepted = LE_TRUE;
            break;
        }
        case LE_EVENT_TOUCH_MOVE:            
        {
            int x, y;
            leWidgetEvent_TouchMove * move = (leWidgetEvent_TouchMove *) evt;
            
            x = move->x;
            y = move->y;
            
            target->fn->setPosition(target, x, y);
            evt->accepted = LE_TRUE;
            
            break;
        }
        default:
            break;
    }
    
    return LE_FALSE;
}
</code></pre>

4) Also in app.c, define the event filter structure.

![Define Event Structure](images/define_event_structure.png)

Code for reference:

<pre><code>
static leWidgetEventFilter app_eventFilter =
{
    app_filterEvent,
    NULL
};
</code></pre>

5) Define the Screen0_OnShow event handler function (See the [How to Add a Screen Event](./How-to-Add-a-Screen-Event) guide for details). In the handler, the event filter will be registered for the ‘Fast.’ label widget on the screen. This will enable event handling for the widget, and will move the widget when touched and dragged on the screen.

![Register the Event Filter](images/register_event_filter.png)

Code for reference:

<pre><code>
void Screen0_OnShow(void)
{
    Screen0_fastLabel->fn->installEventFilter(Screen0_fastLabel, app_eventFilter);   
}

</code></pre>

***

# Conclusion

At this point, you’re ready to generate, build and run your application.  Touch and drag the ‘Fast.’ label to move it around the screen. Observe how its movement slows down when it’s moved over the MPLAB® Harmony Graphics Suite image.
Can you tell why it slows down?


***

If you are new to MPLAB® Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 Graphics Example Applications at MPLAB® Discover](https://mplab-discover.microchip.com/v1/itemtype/com.microchip.ide.project?s0=Legato)
* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)