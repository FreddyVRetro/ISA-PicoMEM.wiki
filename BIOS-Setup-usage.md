
The PicoMEM has an internal BIOS Setup allowing to configure the board completely.<br />
<br />
However, part of the settings, the one needing to be configured at the PC Start can be configured with a text file named "config.txt" <br />
ROM Base Port, Setup menu startup time, IRQ...

## Startup banner

When the PC starts, the PicoMEM displays its banner. Press **S** at the prompt to open Setup; another key or the end of the countdown continues startup.

![Example PicoMEM 2 startup banner](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_boot_banner.png)

This rendered example uses sample values; the lines can vary with the card, configuration and firmware.

| Banner information | Meaning |
|---|---|
| BIOS date and `D000` | The option ROM date and its memory segment |
| `Memory change` | The computer's memory configuration was detected or changed, so the PicoMEM memory map was reset |
| `ROM`, `Port`, `IRQ` and `Boot Count` | The ROM segment, command I/O port, card interrupt and number of starts since power-on |
| `Memory`, `MicroSD` and `USB` | Status of PSRAM, the microSD card and the USB host |
| `Config : Ok` | A status indication; it does not confirm that the saved settings file was read |
| `Wifi` and `USB devices` | WiFi connection information, when available, and connected USB devices |

After the prompt, the card also reports the memory it added and the disk images mounted. The separate boot prompt can offer keys for choosing a boot device.

## Setup pages

The following images show PicoMEM 2 examples. PicoMEM 1 screens are similar but have different available options. Screens and settings can vary with firmware.

## Main Menu

![PicoMEM 2 Setup Main page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_main.png)

Displays the detected system RAM before expansion, numbers of floppy and hard drives, and PicoMEM IRQ.<br />

If the PicoMEM IRQ say "0", there is no jumper on the Interrupt header.<br />

- _**Fast Boot**_ : Reduce the Wait time for the BIOS Setup and Boot when On.

## Memory Menu (RAM/EMS)

![PicoMEM 2 Setup Memory page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_memory.png)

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
![PicoMEM 2 Setup Disk page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_disk.png)

The CD-ROM and MKE CD Port rows are specific to PicoMEM 2. The image names and settings shown are examples.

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

**Names and folders :** Existing image files can have up to 128 characters, including the extension.
The folder path and file name together can have up to 190 characters.
Subfolders are supported under the FLOPPY and HDD folders.
The 13-character limit applies only to the name entered for a **new** hard disk image. The older warning at the bottom of the example screen does not describe the current limit for existing files.

 - _**FDD0-1 / HDD0-3 :**_ Select the FDD or HDD Image to mount.
 - _**PicoMEM Boot Code :**_ If you want to use the PC Boot code, disable this option.<br />
It is recommended to keep it On, except if other Disk ROM is present in the machine (Like XTIDE)
 - _**New Disk image :**_ You can create a new HDD image with this menu, it will ask you for the file name and its size in Mb.<br />
The PicoMEM will clean the first Mb of the image and add a default MBR sector.<br />

## Audio Menu

![PicoMEM 2 Setup Audio page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_audio.png)

You can enable/configure some sound card emulation via this menu.<br />
**WARNING** More recent audio emulation like SB, GUS, General MIDI can only be enabled via pminit<br />

## Menu "Other" (Wifi/Diverse)

![PicoMEM 2 Setup Other page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_other.png)

### NE2000<br />

  **Base Port** : Disable or select the Base Port.<br />
Be carefull as the XTIDE use also the Port 300h by default. Some Real time Clock and XT HDD can also use these ports.<br />

  **IRQ** : Define the Interrupt number to be used for NE2000. <br />
This Interrupt should be different than the PicoMEM Hardware IRQ, to allow other fonction to work.<br />
However, if you don't want to use other fonction with Interrupt, use the same IRQ will increase the compatibility.<br />
> NE2000 is expected to work under Windows 95, but has not been tested there.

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

On PicoMEM 1 or 2 firmware supporting ROM files, you can add the GLaTICK ROM for BIOS/DOS time support. It replaces ASTCLOCK when configured with the RTC enabled.<br />
You can download the GLaTICK BIOS here : https://github.com/640-KB/GLaTICK/releases<br />
Take the first ROM image : MM58167, RP5C15<br />

config.txt can then look like this : <br />
`BIOS C800`<br />
`ROM CE00 GLaTICK_0.8.8_NS_RP.ROM`

## Tools Menu

![PicoMEM 2 Setup Tools page](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_setup_tools.png)

## Other Infos

The PicoMEM BIOS Still contains some menu/Item not Active :<br />
REMOVED in the latest firmware revision.

Advanced:<br />
- SD Speed and PSRAM Speed are not active, they will allow to adjust the respective devices clock frequency to adapt to different components.

