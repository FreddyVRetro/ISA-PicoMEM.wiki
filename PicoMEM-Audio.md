# Install the DAC

The PicoMEM can now produce Audio via an I2S DAC.<br />

The DAC used is the **GY-PCM5102** DAC, you can get it from various vendors like Amazon, Aliexpress...<br />

The DAC should be soldered on the Spare / I2S DAC Connector.<br /> 
! The pin name does not match the names on the module, it is normal.

**Before soldering the DAC, be sure that it is configured correctly**:<br />
Check the solders jumpers (1 to 4) on the bottom of the board.<br />

More details / Photo on the PicoGUS Wiki :<br />
https://github.com/polpo/picogus/wiki/Building-your-PicoGUS#assembly-order


**Devices emulated:**<br />
- Adlib (OPL2) using the emu8950 code : https://github.com/digital-sound-antiques/emu8950<br />
- CMS / Game Blaster<br />
- Tandy / SN76489<br />

**Tandy emulation and PC AT :**<br />
The Games are programmed to use the Tandy chip on its default port : C0<br />
On AT machines, this port is used by the DMA Controller, then the games need to be modified to be able to work.<br />

There is link to Port redirector tools and various info on this Vogons Thread:<br />
https://www.vogons.org/viewtopic.php?t=54249<br />

Software like VGMPlay and Mod Master XT can modify the Tandy port natively.

**Future:**<br />
More Audio devices may be added in the future.

# Limitations

Currently, the PicoMEM must stop the Audio mixing during disk access.

Then, when a game load data while having music playing, the sound may start to cut.<br />
To avoid this, Audio is calculated in advance so that the sound does not cut during short disk access. (few sectors) 