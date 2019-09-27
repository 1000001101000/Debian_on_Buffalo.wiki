## Using LEDs ##
### GPIO Leds ###
I've done my best to map all the LEDs which are controlled by the system's GPIO controller in the device tree so that they can be used directly (on some models some are controlled by a separate microcontroller or directly by the sata controller). The entries for the LEDs can be found under /sys/class/leds/. They can be toggled on and off by setting their "brightness":

   `~# echo 1 > /sys/class/leds/led\:function\:white/brightness`  
   `~# echo 0 > /sys/class/leds/led\:function\:white/brightness`  

I've generally set the power led to "on" in the device trees and have left all other leds to "off". You can set the leds to use a trigger like disk activity or network activity to control it. To see a list of available triggers for the current kernel:  
  
   `~# cat /sys/class/leds/led\:function\:white/trigger`

To change it:   
   
   `~# echo disk-activity > /sys/class/leds/led\:function\:white/trigger`  

### Microcontroller Leds (all Terastations except TS1200D) ###
This project included examples of how to set the LEDs via a python script.
see: [https://github.com/1000001101000/Python_buffalo_libmicon](https://github.com/1000001101000/Python_buffalo_libmicon)  


