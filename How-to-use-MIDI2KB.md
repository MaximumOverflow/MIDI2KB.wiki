Using MIDI2KB only requires a few steps:
* You can launch MIDI2KB by navigating to its folder and typing `./MIDI2KB`  
* Once opened, the program will ask you to select a MIDI input device.  
You will be able to change input device later, if needed.  
* Depending on whether or not you specified a config file when launching MIDI2KB, you may need to load one by typing the following command: `load [PATH TO CONFIG FILE]`  

Here's a list of all supported commands:
* quit/exit/close: close the program 

* load [file]: load a new config file 
* reload: reload the current config file 

* list keymaps: show the currently loaded keymaps 
* list devices: show the currently available devices 

* clear keymaps: deselect the current config file and clear all keymaps 
* clear console: clear the console 

* change device: select a new input device 

* toggle [feature] [on/off]: enable/disable a feature
  * Toggleable features: logging, keymap
    
* use device [device]: select the specified input device
* use keymap [file]: see 'load'

This list can also be accessed by typing `help`

MIDI2KB also supports a few launch arguments:
* -h: list supported launch arguments
* -l [FILE]: load config file
* -d [DEVICE ID]: select input device
* -debug: enable event logging