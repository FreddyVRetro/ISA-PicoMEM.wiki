# Install the DAC

The PicoMEM can now produce Audio via an I2S DAC.<br />

The DAC used is the **GY-PCM5102** DAC, you can get it from various vendors like Amazon, Aliexpress...<br />

The DAC should be soldered on the Spare / I2S DAC Connector.<br /> 
! The pin name does not match the names on the module, it is normal.

**Before soldering the DAC, be sure that it is configured correctly**:<br />
Check the solders jumpers (1 to 4) on the bottom of the board.<br />

More details / Photo on the PicoGUS Wiki :<br />
https://github.com/polpo/picogus/wiki/Building-your-PicoGUS#assembly-order<br />

**PicoMEM 1.2A** board integrate the DAC, so, of course, no need to add it :) <br />

**Sound cards emulated:**<br />
- Adlib (OPL2) using the emu8950 code : https://github.com/digital-sound-antiques/emu8950<br />
- CMS / Game Blaster / Dual SAA1099<br />
- Tandy / SN76489<br />
- Mindscape Music Board / Dual AY-3-8910

**Future:**<br />
More Audio devices may be added in the future.

# Tandy (SN76489)

The IBM PC Junior and then Tandy 10000 Computers used the TI SN76489 audio chip.<br />
The PicoMEM can emulate this chip, you can start the emulation via the BIOS or PMInit.<br />

**Tandy emulation and PC AT :**<br />
The Games are programmed to use the Tandy chip on its default port : C0<br />
On AT machines, this port is used by the DMA Controller, then the games need to be modified to be able to work.<br />

There is link to Port redirector tools and various info on this Vogons Thread:<br />
https://www.vogons.org/viewtopic.php?t=54249<br />

Games supporting Tandy : https://www.mobygames.com/attributes/attribute/32/<br />

Software like VGMPlay and Mod Master XT can modify the Tandy port natively.

# CMS/GameBlaster<br />

The Creative Music System is the first Creative sound card, made of 2x Phillips SAA1099 Chip.<br />

VGM Wiki : https://www.vgmpf.com/Wiki/index.php?title=Creative_Music_System<br />
Games supporting CMS : https://www.mobygames.com/attributes/attribute/42/<br />

# Mindscape Music Board<br />

The Mindscape Music Board use 2x AY-3-8910 audio chip.<br />
It is supported by only one application and maybe one or two games.<br />

**WARNING:** Its default base port is 300h, then, can conflict with lot of things (NE2000, XTIDE, HDD...)<br />

It can be also used to replay MSX, Atari ST, Amstrad CPC and others music via VGM files.<br />
I am currently updating Mod Master XT to support it.<br />

Aditionnal registers are added to allow for Clock frequency change.<br />

ian VGMPlay supporting the Mindscape : https://github.com/ianromanick/vgmplay <br />
Trixter Mindscape Video : https://www.youtube.com/watch?v=Eeo4INoGyRY <br />
Mindscape files/resources : http://archives.oldskool.org/pub/drivers/Mindscape/Music%20Board/ <br />

# Limitations

Currently, the PicoMEM must stop the Audio mixing during disk access.

Then, when a game load data while having music playing, the sound may start to cut.<br />
To avoid this, Audio is calculated in advance so that the sound does not cut during short disk access. (few sectors) 

**New (May 2024 Firmware):** Audio mix is forced after every Disk access, then, reduce these audio STOP.<br />