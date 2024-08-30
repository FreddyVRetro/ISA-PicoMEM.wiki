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

**Future:**<br />
The PicoMEM will be able to emulate the Tandy, CMS audio without problem, as well as add some audio notification like when USB is plugged.

# Limitations

Currently, the PicoMEM must stop the Audio mixing during disk access.

Then, when a game load data while having music playing, the sound may start to cut.<br />
To avoid this, Audio is calculated in advance so that the sound does not cut during short disk access. (few sectors) 