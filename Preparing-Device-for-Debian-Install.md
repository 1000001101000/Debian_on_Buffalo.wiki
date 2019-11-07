# Notes Before Beginning #
* This process replaces Buffalo's Linux based firmware with Debian Linux. 
* This process does not make any changes to the device itself, the hardware, boot loader, etc are not changed in anyway.
* The install can be performed without loosing the data on the device but it is recommended that you backup any data beginning. 
* If something goes wrong during the install (such as a power outage or improper /boot configuration) the device can be left in an unbootable state which may require recovering via connecting the drive to a PC or using TFTP.
* It is vital that /boot is set up properly, otherwise the device will not boot properly after the install. The easiest way to ensure /boot is set up correctly is to re-use the one created by the stock firmware.


# Download Installer Files for the Device #
The installer files are organized by Debian version and architecture. My goal is to provide support for the current Stable and Oldstable releases where possible. The files from older versions may still be available won't be updated/supported. 

For more infomration about the individual Debian versions see:
[https://www.debian.org/releases/](https://www.debian.org/releases/)

For LS200,LS400,TS1000 and TS3000 devices the installer files are found in the "installer-images/armhf-devices" 

For older devices (TS-XEL, etc) the installer files are found in the "installer-images/armel-devices".

Rename the files to the appropriate filenames, for most devices this is uImage.buffalo and initrd.buffalo. For the TS-XEL it is uImage-88f6281.buffalo and initrd.buffalo.

# Prepare the Device for the Install #
## Option 1: Load onto Device Running the Stock Firmware ##
This option involves replacing the stock firmware's boot files with the installer files. It assumes you already have the stock firmware installed on your device. You can find information about installing it if you don't already here:
[https://buffalonas.miraheze.org/wiki/Restoring_Stock_Firmware_without_TFTP](https://buffalonas.miraheze.org/wiki/Restoring_Stock_Firmware_without_TFTP)

The main advantages of this approach are:
* Does not require disassembly of device or removal of drives
* Does not require connecting disks to another system
* Requires less knowledge of partitioning, formatting and software raid.


Some disadvantages are:
* Requires a PC running java for acp_commander.
* ACP commander does not work for all models/firmware versions.


The steps are:
1. Obtain a copy of acp_commander_cli.jar either from the Tools directory or from nas-central.org (defunct)
2. Use acp-commander to find the device's IP address if needed.

   `java -jar acp_commander_cli.jar -f`
3. Use acp_commander to send the command "chmod -R 777 /boot"

   `java -jar acp_commander_cli.jar -t <device ip address> -ip <device ip address> -c "chmod -R 777 /boot" -pw <your admin password>` 
4. Use acp_commander to send the command "busybox telnetd &"

   `java -jar acp_commander_cli.jar -t 192.168.1.184 -ip 192.168.1.184 -c "busybox telnetd &" -pw password`
5. Connect to the device via telnet, the username is "admin" and the password is your admin password for the device.

6. Navigate to the /boot directory.

    `cd /boot`
7. Copy the installer files from your PC using sftp or wget. You could also copy them to a network share on the device, then copy them to /boot from /mnt/disk.... or /mnt/array....

I've posted the terminal output from running this method here:  
 
[Example:-Loading-installer-files-using-stock-firmware](https://github.com/1000001101000/Debian_on_Buffalo/wiki/Example:-Loading-installer-files-using-stock-firmware)


## Option 2: Load files onto device manually ##
If you do not plan to re-use the partitions and raid arrays provided by the stock firmware you will need to create a suitable boot volume. This must meet the following requirements.

* Must be on a disk with a GPT or MBR partition table
* Must be either the first partition or a raid1 array made up of only first partitions
* If the volume is a raid1 array it must use metadata version 0.90
* Must be formatted as EXT3 or EXT2 (Use EXT3)
* The Inode size for /boot must be set to 128 for Orion/MV78100 Devices (TS2PRO, Terastation III, Linkstation PRO (LS-GL) etc.
 `mkfs.ext3 -I 128 /dev/sdx1`
* Must be relatively small (1G is fine for most devices)

Once the boot volume has been created, mount it and copy the boot files for the device to it. Examples will eventually be posted on a separate examples section.

   
Once the installer files are in place, reboot your device to start the installer.

You can also load the boot files via TFTP. The procedure for getting these devices to boot via TFTP varies a bit from device to device. I've linked to a decent article over at https://buffalonas.miraheze.org/wiki/Restoring_Stock_Firmware_via_TFTP

 