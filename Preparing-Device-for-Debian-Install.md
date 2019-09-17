# Notes Before Beginning #
* This process replaces Buffalo's Linux based firmware with Debian Linux. 
* This process does not make any changes to the device itself, the hardware, boot loader, etc are not changed in anyway.
* The install can be performed without loosing the data on the device but it is recommended that you backup any data beginning. 
* If something goes wrong during the install (such as a power outage or improper /boot configuration) the device can be left in an unbootable state which may require recovering via connecting the drive to a PC or using TFTP.
* It is vital that /boot is set up properly, otherwise the device will not boot properly after the install. 


# Download Installer Files for the Device #
The installer files are organized by Debian version and architecture. My goal is to provide support for the current Stable and Oldstable releases where possible. The files from older versions may still be available won't be updated/supported. 

For more infomration about the individual Debian versions see:
[https://www.debian.org/releases/](https://www.debian.org/releases/)

For LS200,LS400,TS1000 and TS3000 devices the installer files are found in the "installer-images/armhf-devices" 

For older devices (TS-XEL, etc) the installer files are found in the "installer-images/armel-devices" 

# Prepare the Device for the Install #
## Option 1: Load onto Device Running the Stock Firmware ##

## Option 2: Load files onto device manually ##
 