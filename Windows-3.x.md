# Windows 3.x

Windows 3.x has not been fully tested on PicoMEM. 
If you success fully test any features, please contact me.

## CD-ROM

On PicoMEM 2, load a DOS CD driver and MSCDEX before starting Windows, then
check whether the drive is available. 
See [CD-ROM emulation](CD‐ROM-emulation.md).

## Sound Blaster and GUS

Initialize the sound device with PMINIT before starting Windows. 
Use a matching Windows sound driver and configure the same port, IRQ and DMA.
Operation has not been verified.

The [Gravis archive](https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/drivers/ultrasnd.zip)
contains Windows UltraSound driver files. PicoMEM 2 GUS setup is described in
[PicoMEM Audio](PicoMEM-Audio.md); do not run the Gravis setup program.

## Mouse

PMMOUSE does not work in Windows.
