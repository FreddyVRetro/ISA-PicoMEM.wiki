
The PicoMEM has an internal BIOS Setup allowing to configure the board completely.<br />
<br />
However, part of the settings, the one needing to be configured at the PC Start can be configured with a text file named "config.txt" <br />
ROM Base Port, Setup menu startup time, IRQ...

## Main Menu

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_MAIN2.JPG" align="middle" height=60% width=60% ></a>

Display the detected System (Before upgrade) RAM, Number of hloppy and HDD and Hardware IRQ.<br />

If the PicoMEM IRQ say "0", there is no jumper on the Interrupt header.<br />

- _**Fast Boot**_ : Reduce the Wait time for the BIOS Setup and Boot when On.

## Memory Menu (RAM/EMS)

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_RAM2.jpg" align="middle" height=60% width=60% ></a>

In this Menu, you can visualize the Memory present in the PC (Conventional (DOS), ROM, UMB) and the reserved/ROM part.<br />
The PC Memory is divided in Segment (Block of 64KB of Memory), and the PicoMEM can extend it in Block of 16Kb.<br />

As the PicoMEM is a 8Bit ISA Card, it can see only 1MB of Memory, then 16 Segment in total (0 to F)

The only way to extend the Memory with a 1MB capable board is one of these 3 Method:
- Extend the [Conventional Memory](https://en.wikipedia.org/wiki/Conventional_memory) (The 640KB zone from Segment 0 to 9) Up to 640KB or 736KB.
- Add UMA/UMB [(Upper Memory Area)](https://en.wikipedia.org/wiki/Upper_memory_area) on free zone in Segment A to E.
- Add EMS [(Expanded Memory)](https://en.wikipedia.org/wiki/Expanded_memory): This is a type of Memory using 16KB windows that can be mapped anywhere in a larger Memory. EMS Uses the Segment D or E.

### How does it work ?

The PicoMEM can use 128KB of the Pi Pico internal RAM or an External Memory Chip (PSRAM) connected via an [SPI Link](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface).<br />
The Pico RAM is fast enaugh to have the RAM Emulated with No Wait State on the ISA Bus.<br />
To Have the PSRAM (8Mb) working, Wait States are added to the Memory Read/Write, then, RAM emulation using the PSRAM is slower.<br />
Then, **you may notice slow down** if you move heavily used TSR or part of DOS to PSRAM emulated region.<br />

### How can I extend the PC Memory?

- **Add EMS:** You need to select an I/O Port and a base Address (_**EMS Port**_ / _**EMS Addr**_).<br />
EMS can be used only if the Segment D or E are available.<br />
!! EMS can't be enabled if the PSRAM test fail or PSRAM is disables.<br />
The PicoMEM emulate the LOTech EMS Board, then, to use EMS, you will have to install the LTEMM or PMEMM Driver.<br />

- **Add Conventionnal / UMA:** This is done with the _**PM RAM Extension**_ and _**PSRAM Extension**_ Options.<br />
You can select if you want to extend only with fast memory or extend all the PC RAM.<br />

- _**Exclude Video Segment**_ : EGA and VGA Memory (In Segment A) may not be detected by the PicoMEM. to avoid Conflict, you MUST Have this option On if you don't use a MDA or CGA Video card.<br />

- _**Maximize Conv Memory**_ : This Option ask the PicoMEM to extend the Conventionnal Memory Above the 640Kb. You can then have 736Kb of RAM with a CGA Video or 706Kb with an MDA.<br />

If you want to be an expert in 640Kb Barrier breaking, you can consult the ["Breaking the DOS 640k barrier" ](https://www.youtube.com/watch?v=Xcc_D7q9bQs&t=208s) Video.

- _**ROM0 and ROM1 Image**_ are menu that will allow to use files as an [Option ROM](https://en.wikipedia.org/wiki/Option_ROM). **NOT IMPLEMENTED**<br />
  **New:** Menu removed on the latest firmware version.<br />


## Disk Menu (HDD/Floppy)
<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_DISK2.jpg" align="middle" height=60% width=60% ></a>

The PicoMEM can use .IMG Files as Virtual Floppy and/or Hard Disk drive.<br />
.IMG files are disk binary images, without aditionnal information: (Like Sector, Head, Track)<br />

**Important :** The PicoMEM set the correct floppy geometry based on the files size.<br />
But Hard Disk Geometry will be set as **H:16, S:63, C:x** by default<br />
Then, **Image of disk with different Sector or Head count will not work !** (Small Compact Flash Image)<br />
Images with the same number of Sector per Cylinder may be able to Boot but will not work.<br />

**New:** Since november 2025 firmware, you can specify the disk geometry in a text file.<br />
The file must have the same name as the image and the extention ".chs"<br />
then, enter the geometry liek this :<br />
c,h,s > Example 100,16,31 : 100 cylinders, 16 heads, 31 sectors.<br />

**Warning :** The files name (excluding .img) **must not be longer that 13 Character**.<br />
              You can select up to 63 FDD or HDD image, support for Sub directory is planned.

 - _**FDD0-1 / HDD0-3 :**_ Select the FDD or HDD Image to mount.
 - _**PicoMEM Boot Code :**_ If you want to use the PC Boot code, disable this option.<br />
It is recommended to keep it On, except if other Disk ROM is present in the machine (Like XTIDE)
 - _**New Disk image :**_ You can create a new HDD image with this menu, it will ask you for the file name and its size in Mb.<br />
The PicoMEM will clean the first Mb of the image and add a default MBR sector.<br />

## Audio Menu

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_AUDIO.jpg" align="middle" height=60% width=60% ></a>

You can enable/configure some sound card emulation via this menu.<br />
**WARNING** More recent audio emulation like SB, GUS, General MIDI can only be enabled via pminit<br />

## Menu "Other" (Wifi/Diverse)

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_OTHER2.jpg" align="middle" height=60% width=60% ></a>

### NE2000<br />

  **Base Port** : Disable or select the Base Port.<br />
Be carefull as the XTIDE use also the Port 300h by default. Some Real time Clock and XT HDD can also use these ports.<br />

  **IRQ** : Define the Interrupt number to be used for NE2000. <br />
This Interrupt should be different than the PicoMEM Hardware IRQ, to allow other fonction to work.<br />
However, if you don't want to use other fonction with Interrupt, use the same IRQ will increase the compatibility.<br />
> To use NE2000 under windows, set the Pico IRQ to 3 and NE2000 to 3, network should be recognized (Windows 95/98)

**NE2000 emulation is done through the Wifi :** Place the SSID and password on a wifi.txt file on the SD ROOT.<br />
The Pi Pico Wifi chip is not really strong and in case of metal case, the wifi signal is reduced.<br />
It is highly recommended to have your wifi Access point close to the PC.<br />

A packet Driver (pm2000.exe) is needed under DOS, see the drivers section for more infos.

### USB Joystick<br />

Select On to enable Joystick emulation via an USB Joystick.<br />
Supported Joystick : 
- XBOX 360, XBOX One
- PS3
- XInput (Windows Standard Joystick)

PicoMEM 2 add much more Joystick support :
PS4, PS5, Switch, DirectInput, Generic...

**WARNING** : Will not work if a Joystick card is present or Joystick port present on a Sound Card. (Need to disable it)
(Example : Synclair PC200, Tandy 1000 EX/HX)

### Real Time Clock<br />

The PicoMEM can emulate the MM58167AN Real Time Clock Chip.<br />
When enabled, the RTC is emulated on the Port 2C0. 

It is the RTC used in the SixPackPlus V1 Board.<br />
On the PicoMEM 1, the date/time is cleared when the PicoMEM is turned off, you can keep the time if the 'PicoMEM is powered via USB.<br />
On the PicoMEM 2, the Clock is saved by a battery.<br />

On the PicoMEM 2 (Firmware after June 2026), you can directly add the GLaTICK ROM emulation for a direct BIOS/DOS time support.<br />
You can dowload the GLaTICK BIOS here : https://github.com/640-KB/GLaTICK/releases<br />
Take the first ROM image : MM58167, RP5C15<br />

config.txt can then look like this : <br />
`BIOS C800`<br />
`ROM CE00 GLaTICK_0.8.8_NS_RP.ROM`

## Tools Menu

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_TOOLS.jpg" align="middle" height=60% width=60% ></a>

## Other Infos

The PicoMEM BIOS Still contains some menu/Item not Active :<br />
REMOVED in the latest firmware revision.

Advanced:<br />
- SD Speed and PSRAM Speed are not active, they will allow to adjust the respective devices clock frequency to adapt to different components.

