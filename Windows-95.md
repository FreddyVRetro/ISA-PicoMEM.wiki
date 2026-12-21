# Windows 95

Windows 95 has not been fully tested on PicoMEM.
If you successfully test any features, please contact me.

## Sound Blaster

Set `BLASTER` and run `PMINIT /SB 1` in `AUTOEXEC.BAT` before Windows starts. 
Configure the Windows Sound Blaster driver with the same port, IRQ and DMA.
Work with the Default Sound Blaster Driver, no other driver needed.

## Gravis UltraSound

On PicoMEM 2, initialize with `PMINIT /GUS 1` and use a compatible Windows
driver configured for the same resources. Windows GUS operation has not been
verified on PicoMEM. See [PicoMEM Audio](PicoMEM-Audio.md) for DOS setup and
the Gravis software download.

## CD-ROM

Enable the MKE interface and select an image in PicoMEM 2 Setup.

The [PicoGUS CD-ROM guide](https://github.com/polpo/picogus/wiki/CD%E2%80%90ROM-Emulation)
describes installing the Windows MKEPanasonic CD-ROM driver using
**Control Panel > Add New Hardware** and setting its I/O port in
**Device Manager** to match the card. This has not been verified on PicoMEM.

See [CD-ROM emulation](CD‐ROM-emulation.md) for image preparation.

## SD and USB files

Run PMDFS from `AUTOEXEC.BAT` to make the microSD card and USB drive
accessible in Windows. See [PicoMEM Drivers](PicoMEM-Drivers.md) for setup.

## Network and mouse

- A Windows NE2000 driver is expected to work but has not been tested. 
  Match its port and IRQ to PicoMEM's settings.
- PMMOUSE does not work in Windows.