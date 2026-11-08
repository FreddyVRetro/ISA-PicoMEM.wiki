# How to use the PicoMEM with existing HDD ?

**!! Use the PicoMEM with an existing HDD was tested on few machines, this may not work yet.**

### With a Legacy HDD (XTA, Filecard, IDE)<br />
When an existing Legacy HDD is present, it will be put as HDD0.<br />
If you want to add a PicoMEM disk image, place it as HDD1.<br />
In the recent firmware, you can replace HDD0 with an image, but the existing disk will no more be accessible.

**For Firmware <= 28 June :**<br />
The PicoMEM Will boot only on the HDD0 and HDD0 is always the existing disk. <br />
Then, if the computer disk is not bootable, it is not possible to Boot the machine on a disk.<br />

### With an XTIDE<br />
You need to place the XTIDE BIOS (ROM Address) Before the PicoMEM BIOS.<br />
Then, it is recommended to place the XTIDE at C800 and the PicoMEM at D000.<br />
You can only Boot on the PicoMEM Disk as the XTIDE will place its Disk after the PicoMEM ones.<br />

**Note :** 
- You also need to disable the "Use PicoMEM Boot code" to allow the XTIDE to Start.<br />

If XTIDE or MFM / SCSI BIOS start after PicoMEM one, **add PREBOOT** in the config.txt file.

### XT Computers HDD 

XT Hard drive often use the DMA and IRQ5:<br />
Then, be carefull when you select the IRQ for the PicoMEM<br />
DMA Will not work if the PicoMEM is not a PicoMEM 2<br />

# Book8088

To allow the PicoMEM to Start, the PicoMEM BIOS setup must start before the XTIDE BIOS<br />
To do this, **add PREBOOT** in the config.txt file in the uSD home directory.

It is recommended to add BIOS C800 to place the PicoMEM BIOS at the begining of the extension ROM Address Space.<br />
**A Book8088 config.txt example file is placed in the GitHub firmware directory**

**EMS :** Select the port 388, default port (368) will not work.

**For a Book8088 with VGA :<br />**
Enable the option "Exclude Video RAM* in the RAM emulation menu.

**Note for the 8MHz Mode:**<br />
- It is not stable in Battery mode only, you must plug an external power.<br />
- **EMS and PSRAM emulated RAM** Does not work.<br />
- As the ISA timings are not standard in this mode, it is not guaranteed to work on all the Book8088.

**PicoMEM 2:**<br />
**EMS and PSRAM emulated RAM** are working even at 8MHz<br />

# Schneider Euro PC 1

The PicoMEM 1.14 may need to use the Fast RAM (_FR) Firmware and EMS Does not work.<br />
PicoMEM 2 : Fast RAM no more needed, and EMS is working.<br />

# Commodore PC10 / PC20

The PicoMEM is tested successfully on my Commodore PC10-2.<br />
Anyway, the EMS and PSRAM emulated RAM Does not work, only the PMRAM RAM Emulation (With the pico memory) is working.<br />

On some PC10, it work only in "Turbo" or "Double" Speed mode (Ctrl Alt+D or +T)<br />
**New:** You can also test the Fast RAM Mode firmware. (_FR)

# Monotech NuXT Computer <br />

Don't forget to disable the Upper memory zone where the PicoMEM BIOS is placed. (See the Issue #13)<br />
(https://github.com/monotech/NuXT/)

# IBM 5150

Early verion of the IBM 5150 does not support optional ROM. <br />
Then, PicoMEM (Or Even XTIDE) will not work work with it. <br />

**Minimal version : 10/27/82** <br />

**References:** <br />
https://www.minuszerodegrees.net/5150/bios/5150_bios_revisions.htm <br />
https://www.minuszerodegrees.net/5150/motherboard/5150_u33.htm

# IBM PS/1

Add these lines in the config.txt file : <br />
BIOS C800<br />
PREBOOT<br />

# Amstrad PPC640 / PPC512

The PPC604/512 may work or not depending on the expantion slot board used.<br />

Somebody recently solved Boot issue by changing one capacitor on the ISA extention Board. <br />
IF it can help someone else, here is the link: <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/issues/53 <br />

**PicoMEM 2** : Board boot is resolved. (Power supply circuit is different)

# Toshiba T3100e / T3200e

Some person got difficulties to have it working, you can find infos there : <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/issues/7

# TANDY 1000

Tandy 1000 with Tandy Graphic (Before Tandy RLX) need a special parameter in config.txt <br />
See this Wiki section for more infos : <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/wiki/Configuration-files#configtxt

Tandy 1000 ROM Address can be a little tricky, for Tandy TL, a working location is D800.<br />
C000 or C800 work for Tandy 1000 HX (then probably SX)

**WARNING**: Don't use the PREBOOT option in the config.txt.

**Tandy 1000 EX/HX**

They have no DMA Controller, except if you add a RAM Card. Then, Sound Blaster is not possible.<br />
If you need Adlib, enable Adlib only, not SB.<br />

IRQ: **Only the Hardware IRQ3** is wired, Don't place a jumper on the other IRQ.<br />
If you can anyway configure the PicoMEM on IRQ5, as this IRQ is controlled by the Video controller and is called regularly.<br />
Also, remove the Jumpers on DMA.

# TANDY 1000 RLX / RSX HD

It seems that some of these Tandy 1000 can't work with XTIDE and PicoMEM.<br />
a New BIOS developped by "Cloudschatze" solve the issue : <br />

https://forum.vcfed.org/index.php?threads/picomem-project-pi-pico-on-an-isa-board.1241199/page-17#post-1424729<br />
https://forum.vcfed.org/index.php?threads/tandy-1000-rlx-and-rsx-bios-modifications.1246429/

# Compaq Portable III

PicoMEM 1.14 : Won't show the SETUP with network and mouse adaptor<br />
This issue is maybe due to the network adapter having a ROM, that redirect the BOOT strap.<br />
https://github.com/FreddyVRetro/ISA-PicoMEM/issues/144<br />
