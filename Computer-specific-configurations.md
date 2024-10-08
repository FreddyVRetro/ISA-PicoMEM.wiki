# How to use the PicoMEM with existing HDD ?

**!! Use the PicoMEM with an existing HDD was tested on few machines, this may not work yet.**

### With a Legacy HDD (XTA, Filecard, IDE):<br />
When an existing Legacy HDD is present, it will be put as HDD0.<br />
If you want to add a PicoMEM disk image, place it as HDD1.<br />
In the recent firmware, you can replace HDD0 with an image, but the existing disk will no more be accessible.

**For Firmware <= 28 June :**<br />
The PicoMEM Will boot only on the HDD0 and HDD0 is always the existing disk. <br />
Then, if the computer disk is not bootable, it is not possible to Boot the machine on a disk.<br />

### With an XTIDE:<br />
You need to place the XTIDE BIOS (ROM Address) Before the PicoMEM BIOS.<br />
Then, it is recommended to place the XTIDE at C800 and the PicoMEM at D000.<br />
You can only Boot on the PicoMEM Disk as the XTIDE will place its Disk after the PicoMEM ones.<br />
**Note :** It may crash if you use more than 1 emulated disk<br />
You also need to disable the "Use PicoMEM Boot code" to allow the XTIDE to Start.<br />

When there is an existing Disk on the PC, **you may need to add PREBOOT** in the config.txt file.

### Other important point: 

XT Hard drive often use the DMA. It is then not possible to use the PicoMEM with these disk and emulated RAM in this case.

# How to use the PicoMEM with the Book8088 ?

To allow the PicoMEM to Start, the PicoMEM BIOS setup must start before the XTIDE BIOS<br />
To do this, a special configuration was designed :<br /> 
Add PREBOOT in the config.txt file in the uSD home directory. (Not implemented in April 24 Firmware)<br />
It is recommended to add BIOS C800 to place the PicoMEM BIOS at the begining of the extension ROM Address Space.<br />
**A Book8088 config.txt example file is placed in the GitHub firmware directory**

**EMS :** Select the port 388, default port (368) will not work.

**For a Book8088 with VGA :<br />**
Enable the option "Exclude Video RAM* in the RAM emulation menu.

**Note for the 8MHz Mode:**<br />
- It is not stable in Battery mode only, you must plug an external power.<br />
- **EMS and PSRAM emulated RAM** Does not work.<br />
- As the ISA timings are not standard in this mode, it is not guaranteed to work on all the Book8088.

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

Somebody recntly solved Boot issue by changing one capacitor on the ISA extention Board. <br />
IF it can help someone else, here is the link: <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/issues/53 <br />

# Toshiba T3100e / T3200e

Some person got difficulties to have it working, you can find infos there : <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/issues/7

# TANDY 1000

Tandy 1000 with Tandy Graphic (Before Tandy RLX) need a special parameter in config.txt <br />
See this Wiki section for more infos : <br />
https://github.com/FreddyVRetro/ISA-PicoMEM/wiki/Configuration-files#configtxt