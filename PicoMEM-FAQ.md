## The PicoMEM BIOS Does not Start (With LED ON)

During the Startup, the PicoMEM BIOS page should be visible or at least, the message "PicoMEM - Init... "

**If it is not the case:**
- Check if your machine is not in the not supported machine list on the Git Home page.
- Try different BIOS Base Address with the "BIOS xxxx" command in the config.txt file:<br />
   https://github.com/FreddyVRetro/ISA-PicoMEM/wiki/Configuration-files#configtxt<br />
   See this Wiki page for more infos on address: [8086 Memory Map](https://wiki.osdev.org/Memory_Map_(x86))<br />
- You can try the "FAST RAM" Mode firmware. (Mandatory for some Commodore PC, Schneider Euro PC1)<br />
- On Portable machine, plug the power if not done.
- The PicoMEM May not be compatible with your machine.<br /> 

**If you have a Bootable DOS Floppy or a working STIDE/HDD:**<br /> 
You can check if the PicoMEM BIOS is visible with the "d D000:0000" command under debug.<br /> 
(Replace D000:0000 by another value if you modified the BIOS Address in the config.txt file)<br />
<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/MEMTEST.JPG" align="middle" height=60% width=60% ></a>

You can also test the PicoMEM I/O Port, "i 2A0" should return 0 or at least a value not FF.<br />
<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/IOTEST.JPG" align="middle" height=15% width=15% ></a>

Also, PMINIT can tell you if the I/O port is visible and allow you to use the PicoMEM as a sound card.

## BIOS Does not start : I see "PicoMEM - Init.... Done", but no setup menu

Force the PicoMEM Setup to start during the Optionnal ROM init: Add PREBOOT in the config.txt file like explained here:<br />
https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/images<br />

Explanation : The PicoMEM initialisation is in 2 Phases <br />
- First, the PicoMEM BIOS is started, it will Display "Init....Done"<br />
  During the init, the PicoMEM BIOS redirect the Boot Strap interrupt to start the Setup.<br />
- Then, at the end if its initialisation, the PC BIOS Start the Boot Strap code : PicoMEM menu will appear.<br />

If it does not start, it means that another board redirect the Boot Strap interrupt After the PicoMEM BIOS. (XTIDE, Disk ROM...)<br />
To avoid this, the PicoMEM ROM should be placed after it.


## BIOS settings are not saved

PicoMEM settings are saved on the PICOMEM.CFG file on the SD.<br />
The PicoMEM display an error at boot if it can't save the config file.<br />

You should check if the file is present and it should contains inside the name of the disk image you selected. (Open in an hex editor)<br />
You can try to use another SD and / or delete the PICOMEM.CFG file if present.<br />

## BIOS Error : "IO Port Error"

The PicoMEM I/O Port may not be detected in case of conflict or if the ISA BUS Timing for I/O is not correct for the PicoMEM (Not compatible)<br />
The PicoMEM needs the ports 2A0h to 2A3h to be available.<br />
There is actually no way to change the PicoMEM Base Port. <br />
If you are in this case, you should reach FreddyV for support/Help.

## BIOS Error : "BIOS Memory Error"

There is 8KB of emulated RAM just after the BIOS ROM (Base ROM Address+8KB)<br />
This RAM test did fail.<br />
Verify that there is no conflict in the ROM base address with something else. (Change the base address via the config.txt file)<br />
You can also try to adjust the ISA Timing in the BIOS (It is possible on some PC) to reduce the ISA BUS Clock or add Wait States on Memory signals.<br />

## BIOS Error : "Memory Error: PC Cache enabled or Command error"

This error occurs when there is memory cache enabled at the PicoMEM BIOS address range.<br />
There is generally BIOS option to disable Cache in the "Optionnal ROM" Address space.<br />
If not, the PicoMEM fonctionality needing RAM emulation will not work.<br />

## BIOS Error : "RAM: Fail"

The RAM test result displayed at the BIOS Startup is the PSRAM test.<br />
The PSRAM may fail if there is a problem with the MicroSD.<br />
If there is no RAM failure with the MicroSD removed, your MicroSD may be damaged or not compatible.<br />

## USB Mouse : How to use it and compatibility ?

To use an USB Mouse, you can use an USB OTG Adapter or an OTG Hub.<br />
Then USB Host and USB Mouse need to be enabled in the Advanced BIOS Menu.<br />
You must use the PMMOUSE Driver to initialize the USB Mouse.<br />
The mouse is for DOS only. It does not work in any Windows version.

## USB Mouse : Why there is no port and IRQ Settings ?

The PicoMEM use its Hardware interrupt for the Mouse support and this IRQ is Auto Detected.<br />
There is no I/O Port for the mouse as the data is transfered via emulated Memory.<br />

## USB Mouse : Troubleshoot a not working Mouse.

To Work, the PicoMEM interrupt need to be enabled : <br />
   Place a jumper on one of the IRQ Headers and check that the BIOS detect it correctly.<br /><br />
A Jumper need to be placed on the Power Header on the bottom right of the PicoMEM so that the Mouse can receive power.<br />
If the ne2000 use the same IRQ as the PicoMEM, the mouse will not work.<br />
The USB Host and USB Mouse need to be enabled in the Advanced BIOS Menu.<br />

## USB Joystick : How to use ?

To have USB Joystick working, USB Host mode and USB Joystick need to be enabled in the Advanced BIOS Menu.<br />

Supported Joystick are the XBOX compatible (XBOX 360, XBOX One) and PS4 Compatibles.<br />
Support Only one joystick for the moment, no driver needed.<br />
Will not work if a PC Joystick controller is already present (On Board or Sound Card)

## NE2000 : How to configure the Wifi SSID/Password ?

You need to create a wifi.txt file with 2 lines : The First one is the Wifi name/SSID and the second is the password.

## NE2000 : What Port/IRQ to select ?

**IRQ:** The PicoMEM has its own Hardware IRQ that is auto detected.<br />
If you use the same IRQ for the NE2000 as the Hardware IRQ, Only the N2000 will work.<br />
Anyway, if you want a better compatibility (For 486 or more), you can use the same interrupt for both.<br /><br />

**Port:** You can select any of the port listed in the advanced menu depending on the Port usage of the PC (No Conflict)

**Recommended** : Hardware IRQ (Jumper) 7, NE2000 IRQ 3 and port 300h are commonly used default values.<br />
**WARNING** : If your PC has an XTIDE or a RTC Chip, the port 300h may be already used !
              XT hard disk drive also often use the port 320h.
              The Gravis UltraSound and some RTC use the port 340h.

## NE2000 : How to use the network ?

You can use the packet driver from the firmware folder in this repository (pe2000)

## NE2000 : Does not work.

**Check the IRQ / Port configuration :**<br />
If the Board Address displayed during initialisation is 03:03:03:03:03 .... There is a conflict with the XTIDE (Default port 300h)<br />
If another not usual value is displayed (always the same value), there is a port conflict with another board. (Or an RTC)<br />
Verify that there is an interrupt detected by the PicoMEM (Should by 3,5 or 7, not 0)<br />
PicoMEM Interrupt number is visible at Boot time and in the BIOS Setup first page.<br />
Warning : Only IRQ <=7 are implemented.<br />

**Check your Wifi**<br />
The PicoMEM will inform you if the wifi.txt file is missing, or if the SSID is not found.
Please verify that the SSID/Password is correctly set in the wifi.txt file<br />
It was seen as failing on iphones default name ssid due to the " ' " caracter.<br />
You should change " myname's iphone" SSID to something without the '<br />

**PC Network configuration**<br />
The PC needs an IP Address. if you use mTCP, regularly refresh the IP with the DHCP command.<br />
More globally, check mTCP Web site for more troubleshooting.<br />

## NE2000/Wifi : Improve the signal Quality ?

As the Wifi antenna can be inside the PC Case, the Wifi signal is weak.<br />

A modification is possible, to add an external Antenna : 
<br />
**!!! Do it at your own Risk.**<br />
https://www.tarball.ca/posts/adding-an-external-antenna-to-the-picomem-pi-pico-w/

## EMS: Why the PicoMEM does not let me enable EMS ?<br />

To work, the EMS needs to have the full memory segment D or E Available. <br />
If not, the setup menu will not allow you to enable the EMS.<br />
You can correct this by moving the PicoMEM BIOS to the segment C (If it is in segment D)<br />

Also, EMS activation is disabled if the PSRAM (The Memory used to emulate EMS) is not enables/Working.<br />
The EMS is enables/Working it you see "Memory: Ok" displayed by the PicoMEM When it boot.<br />

## EMS: PMEMM Say EMS not detected<br />

In this case, the EMS Port selected in the BIOS Menu is probably in conflict with something else, try to change the Port.<br />

## Floppy : Can I change a Floppy after DOS Boot ?<br />

Yes, You need first to install the keyboard shortcut interrupt with the PMINIT utility:<br />
PMINIT /k <br />
Then, to select an other image, (A: Only) Press Left Ctrl + Shift +F2<br />
You can also change a floppy in the Floppy drive B: (From the November 2025 Firmware) if you previously added a Floppy image to the B: Drive.<br />

## Windows 95 : Which PicoMEM devices work ?<br />

Windows 95 Sound Blaster support has been tested. Add `SET BLASTER=...` and run `PMINIT /SB 1` in `AUTOEXEC.BAT` before Windows starts, and configure the Windows Sound Blaster driver to use the same port, IRQ and DMA.<br />

NE2000 support is expected to work under Windows 95, but it has not been tested. The PicoMEM mouse does not work in Windows 95 or in any other Windows version.<br />

## Floppy : When I hot swap a disk image, it is not recognized. ?<br />

Hot swap of floppy with different size does not work.<br />
Ensure that you swap disk with the same size. (Only 1.44MB, 720KB...)<br />
**This is normally corrected in the November 2025 Firmware.**

## Floppy : Why the boot on real Floppy Does not work ?<br />

Currently, the PicoMEM emulated MEMORY Does not support DMA: If you want to Boot on a Floppy, you may have to disable all the Memory emulation.<br />
The crash may occur only on DOS 6.0 as it use the higher memory space as disk buffer.<br />
This is the same with HDD using DMA, like XTA Drives.<br />

## HDD/Floppy boot fail : We see the message HDDx : Boot, then it crash

This article is for Boot from image failure.<br />
When the Boot text is displayed, it means that the image Boot sector was read correctly.<br />

Then, the problem is most likely an image error, a conflict or a Memory issue on the machine.<br />
- To check if the problem is the image, you can try to use the images available on this GitHub.<br />
- You can try to put the PicoMEM BIOS at another base Address using another image file, or with the config.txt file.<br />
- Does the PC Boot using an XTIDE and Floppy ? If Yes, you may have to test its memory with checkit for example.<br />
- IF the machine is a laptop or an homebrew computer, try tu add the Power supply or to change it.<br />
- You can also try diferent PicoMEM firmware version to check if it make any difference.<br />
- Ultimately, the PicoMEM RAM emulation may have a problem, but as of now, it had the same timing as the ROM emulation and as the BIOS Did start, it means it is reliable.<br />
 
## HDD image : Can I use a Compact Flash dump or 86BOX Image ?

The PicoMEM is working like DOSBOX for the Disk Geometry : It assume that the number of Sectors and Heads are fixed.<br />

The Disk Geometry in the PicoMEM is then always H:16 S:63 C:x  with X depending on the image size.<br />
Most of the relatively large (256Mg or more) has the same S and C values, then, it should work.<br />

## HDD image : File Copy/DOS commands are slow.

It is highly recommended to use reasonable disk size, below 500Mb. 200Mb is an ideal disk image, as it will be recognized and usable by DOS 6 and DOS 3.31
The advantage of the PicoMEM is that you can mount multiple small dize disk rather than a single Big disk.
Then, you can create different images for different usages.

When a disk image is big (more than 500Mb) MS DOS need to read the FAT table to find for files and data AND the PicoMEM also need to read the SD card file system to find the requested sector.
This result in multiple sectors read that may be done in double by the picoMEM, just to find one sector on the disk.
This affect the single sector read performances, even if the transfer speed is still fast.

A way to improve it:
- Defragment the disk image.
- Add BUFFERS in DOS for a small disk cache. (Add BUFFERS=10 in CONFIG.SYS)
- use multiple smaller disk images.
- use an A1 or better A2 application speed class MicroSD card.

An update in the picoMEM to add FAT cache is planned for the future.

## HDD : Got an error when trying to access "E:" with 3 images

DOS < Revision 4 Does not support more than 2 Hard Drive.



