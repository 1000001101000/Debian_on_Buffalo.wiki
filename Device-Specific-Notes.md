### Terastation III Devices (TS-XL, TS-RXL and TS-WXL) ###
These Devices are based on the MV78100 SoC which is supported by the Linux kernel but is not enabled by the kernel provided by Debian. They rely on a custom kernel which is configured to enable MV78100 support and patched to allow the Terastation's PCI SATA and RTC to work properly. These kernel packages are hosted in the /PPA directory of this project, the installer images handle setting up APT include this repository automatically.

### Orion/MV78100 Devices using PCI SATA: Terastation II/III (TS-HTGL, TS-RHGL, TS-XL and TS-RXL) ###
There were large changes made to how PCI is handled in Linux 4.13 which seems to have broken PCI support for the older, non-device tree devices running on Orion/MV78100 SoCs. I'm looking into how to correct this, though I'm not much of a kernel developer. In the meantime I've packaged the last 4.12 kernel for use in the Debian Buster installer for these devices. 

This doesn't actually affect the 2-bay TS-WXL which does not use PCI for anything. Currently the installer installs the the 4.12 kernel this device as well but it can be upgraded to the 4.19 kernel that is equivalent to Debian's Buster kernel with the following commands:  
  
   `dpkg --purge linux-image-tsxl`  
   `apt-get install linux-image-tswxl`

I may make this automatic at some point int the future.

### All Terastations (except the TS1200D) ###
These devices use an on-board microcontroller to manage some of their hardware functions. Generally, the older the devices is the more that is controlled by the microcontroller. Some of the things controlled by the microcontroller include:
* LEDs
* Buttons
* LCD Screen
* Fans
* Temperature Sensors
* Buzzer
* Power management

Part of the boot process for these devices includes the microcontroller waiting for a specific "boot_end" signal to indicate that the firmware booted successfully, otherwise the device reboots after a certain period of time which ranges from about 10 minutes for the older devices to ~4 hours on the TS3000 devices. The installer Includes a script that runs at boot and sends this signal.

Details of the protocol used to control the microcontroller can be found here:  
[https://buffalonas.miraheze.org/wiki/Terastation_Microcontroller_Interface](https://buffalonas.miraheze.org/wiki/Terastation_Microcontroller_Interface) 

I've put together a Python library for interfacing with the microcontroller which includes examples:  
[https://github.com/1000001101000/Python_buffalo_libmicon](https://github.com/1000001101000/Python_buffalo_libmicon)

There's also a utility written in C that was used with the early Linkstations for the same purpose. I've created a fork which includes some fixes to allow it be used to set LCD messages (which is used within the installer):  
[https://github.com/1000001101000/micro-evtd](https://github.com/1000001101000/micro-evtd)


### Rack-mounted Devices (TS-RXL, TS1400R, TS3400R) ###
When the devices boot they set the fan to high speed which is extremely loud. I've added logic to the installer to lower them to medium during the installation (which is still pretty loud). The installer installs a "fan daemon" script which sets the fan speed via configurable temperature thrsholds. see [Post Installation Options](https://github.com/1000001101000/Debian_on_Buffalo/wiki/Post-Installation-Options)  
