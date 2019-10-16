
### All Terastations (except the TS1200D) ###
These devices use an on-board microcontroller to manage some of their hardware functions. Generally, the older the devices is the more that is controlled by the microcontroller. Some of the things controlled by the microcontroller include:
* LEDs
* Buttons
* LCD Screen
* Fans
* Temperature Sensors
* Buzzer
* Power management

Part of the boot process for these devices includes the microcontroller waiting for a specific "boot_end" signal to indicate that the firmware booted successfully 

Details of the protocol used to control the microcontroller can be found here:  
[https://buffalonas.miraheze.org/wiki/Terastation_Microcontroller_Interface](https://buffalonas.miraheze.org/wiki/Terastation_Microcontroller_Interface) 

I've put together a Python library for interfacing with the microcontroller which includes examples:  
[https://github.com/1000001101000/Python_buffalo_libmicon](https://github.com/1000001101000/Python_buffalo_libmicon)

There's also a utility written in C that was used with the early Linkstations for the same purpose. I've created a fork which includes some fixes to allow it be used to set LCD messages (which is used within the installer):  
[https://github.com/1000001101000/micro-evtd](https://github.com/1000001101000/micro-evtd)


### Rack-mounted Devices (TS-RXL, TS1400R, TS3400R) ###
The fans on these devices are loud. 
