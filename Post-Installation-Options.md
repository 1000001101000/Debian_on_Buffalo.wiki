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
see:  
[https://github.com/1000001101000/Python_buffalo_libmicon](https://github.com/1000001101000/Python_buffalo_libmicon)  

## RTC/ Hardware Clock ##
Most of these devices have a RS5C372 realtime clock module (except LS200 and TS-XEL) but currently Debian does not include support for it in their kernel. To prevent the time from defaulting to 1/1/1970 the installer installs ntp and fake-hwclock to ensure the clock defaults to the time at the last shutdown and then updates from the internet.

If you would like to use the RS5C372 you can enable it's support by compiling the appropriate kernel module (this is what I do for hardware testing). I created a script that automates the process of building and installing individual modules, it's published at:  
  
https://github.com/1000001101000/Debian_Module_Builder  
  
The required option is CONFIG_RTC_DRV_RS5C372=y which is included as one of the examples in the script.

from @vale-max:  
at boot time the module is enabled after the kernel tries to pick up the HW clock time, so system time is not updated until fake-hwclock or ntp come into play. see:  
  
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=855203

I circumvented this problem by adding the following udev rule as suggested in this forum post:  
  
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=855203  
  
`KERNEL=="rtc0", RUN+="/sbin/hwclock --rtc=$root/$name --hctosys"`