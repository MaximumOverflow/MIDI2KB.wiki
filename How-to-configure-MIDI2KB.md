### Introduction
MIDI2KB uses a simple set of rules to map MIDI events to keyboard events.  
Those rules are will be loaded from a config file, either at initialization or at runtime.

### How to create a MIDI2KB config file:  

All keymaps must have the following structure: `[EVENT TYPE] [KEY] [CONDITION] [TRIGGER]  -> [ACTION] [KEY/SHORTCUT];`  
List of supported event types: `ANY, PRESS, RELEASE, PRESSURE,`  
List of supported conditions: `IS/=, ABOVE/>, BELOW/<`  
List of supported actions: `PRESS, HOLD, RELEASE, TOGGLE`  
The key must be specified using a numeric value. You can find out the key id by enabling event logging in MIDI2KB and pressing the key.  
The trigger will usually be a numeric value. It is possible to ignore such value by writing the word 'ANY' instead of a number.  
You can add comments to the file by surrounding them with square brackets.

Here's an example of a MIDI2KB config file:  
> [MIDI2KB config file example]  
> PRESS 62 ABOVE 20 -> PRESS F1;  
> PRESS 52 BELOW 50 -> TOGGLE R;   
>
> PRESS 64 IS ANY -> HOLD G;  
> RELEASE 64 IS ANY -> RELEASE G;  
>
> ANY 45 IS ANY -> PRESS F10;
