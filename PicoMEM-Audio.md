# Introduction

**Sound cards emulated (PicoMEM 1.X):**<br />
- Adlib (OPL2) using the emu8950 code : https://github.com/digital-sound-antiques/emu8950<br />
- CMS / Game Blaster / Dual SAA1099<br />
- Tandy / SN76489<br />
- Mindscape Music Board / Dual AY-3-8910
- Covox 

**PicoMEM 2.x:**
- "Adlib" is OPL3
- General MIDI (Using TinySoundFont)
- Gravis UltraSound

**Sound Blaster:**
- PicoMEM 1 uses emulated DMA, because that board does not have hardware DMA support. This reduces compatibility with some Sound Blaster software.
- PicoMEM 2 uses hardware DMA.

Set `BLASTER` and run `PMINIT /SB 1` to enable and configure the Sound Blaster. Set `ULTRASND` and run `PMINIT /GUS 1` to enable and configure the Gravis UltraSound on PicoMEM 2.

General MIDI will be included in released PicoMEM 2 firmware. It will be rendered with TinySoundFont; the matching PMINIT option can enable or disable it.

# Gravis UltraSound

**For the PicoMEM 2.x ONLY**

## Install the GUS Driver

Multiple games or application require Gravis Drivers/Patch (sounds) to work.<br />
Then, you need to Dowload the [GUS Drivers](https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/drivers/)<br /> (ultrasnd.zip)

Copy the files there in the Disk image or PC Disk : `C:\ULTRASND`

**Don't run the SETUP program**, you need to configure manually the GUS variables:

## Configure the GUS

The Gravis UltraSound needs 2 environment variable to be defined.<br />
The `ULTRASND` one is needed for PMINIT automatic configuration and also for GUS detection by games.<br />
Add this line in the `AUTOEXEC.BAT`:<br />

`SET ULTRASND=x,y,y,z,z`

`x` is the **GUS base port**, it can be set to 220, 230, 240, 250, 260 The recommended value is 240. (With SB at 220)<br />
`y` is the **DMA number**, it need to be placed on the SAME DMA where the Jumper are placed on the PicoMEM.<br />
`z` is the **IRQ number**, it can be 3 or 7 and a Jumper MUST be placed on this interrupt.<br />
**Warning :** For the moment, as the PicoMEM Interrupt is automatically configured to the Highest IRQ, IRQ 7 is not usable.<br />

`SET ULTRASND=240,1,1,5,5`<br />

The ULTRADIR is needed for Games to find the drivers and samples (Patch) location.<br />

`SET ULTRADIR=C:\ULTRASND`<br />

## Start the GUS with PMINIT

ULTRINIT.EXE may not work and is not needed for the PicoMEM.<br />
PMINIT will start the GUS emulation and it will use the ULTRASND variable parameters.<br />
<br />
Add `PMINIT /GUS 1` in the AUTOEXEC.BAT or run it when you need the GUS emulation.

PicoMEM 2 uses hardware DMA for GUS, subject to the DMA and IRQ jumper configuration selected in `ULTRASND`.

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

# Install the DAC (For PicoMEM < 2.0)

The PicoMEM can now produce Audio via an I2S DAC.<br />

The DAC used is the **GY-PCM5102** DAC, you can get it from various vendors like Amazon, Aliexpress...<br />

The DAC should be soldered on the Spare / I2S DAC Connector.<br /> 
! The pin name does not match the names on the module, it is normal.

**Before soldering the DAC, be sure that it is configured correctly**:<br />
Check the solders jumpers (1 to 4) on the bottom of the board.<br />

More details / Photo on the PicoGUS Wiki :<br />
https://github.com/polpo/picogus/wiki/Building-your-PicoGUS#assembly-order<br />

**PicoMEM 1.2A** board integrate the DAC, so, of course, no need to add it :) <br />