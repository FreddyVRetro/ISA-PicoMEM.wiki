# Install the DAC

The PicoMEM can now produce Audio via an I2S DAC.

The DAC used is the GY-PCM5102 DAC, you can get it from various vendors like Amazon, Aliexpress...

The DAC should be soldered on the Spare / I2S DAC Connector. 
! The pin name does not match the names on the module, it is normal.

Before soldering the DAC, be sure that it is configured correctly: Check the solders jumpers (1 to 4) on the bottom of the board.
More details / Photo on the PicoGUS Wiki :
https://github.com/polpo/picogus/wiki/Building-your-PicoGUS#assembly-order


Devices emulated:
- Adlib (OPL2) using the emu8950 code : https://github.com/digital-sound-antiques/emu8950

Future:
The PicoMEM will be able to emulate the Tandy, CMS audio without problem, as well as add some audio notification like when USB is plugged.

# Limitations

Currently, the PicoMEM must stop the Audio mixing during disk access.

Then, when a game load data while having music playing, the sound may start to cut.
to avoid this, Audio id calculated in advance so that the sound does not cut during short (few sectors) disk access.