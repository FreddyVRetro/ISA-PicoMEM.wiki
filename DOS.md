# DOS

PicoMEM adds storage, memory, sound and other devices to a DOS computer.
Use the BIOS Setup and DOS utilities to enable the features you need.

PicoMEM floppy and hard disk images use the BIOS disk interface; no DOS disk
driver is needed.

## CD-ROM

PicoMEM 2 emulates a CD-ROM drive. Load a device driver such as `CDMKE.SYS`
or `ELTORITO.SYS` in `CONFIG.SYS`, then `MSCDEX` or `SHSUCDX` in
`AUTOEXEC.BAT`. See [CD-ROM emulation](CD‐ROM-emulation.md) for setup.

The [PicoMEM driver folder](https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/drivers/SBCD)
also includes Creative's `SBCD.SYS` DOS driver.

## Audio

- **Sound Blaster:** set `BLASTER` and run `PMINIT /SB 1`.
- **GUS:** on PicoMEM 2, install the
  [Gravis software and patches](https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/drivers/ultrasnd.zip),
  set `ULTRASND` and `ULTRADIR`, then run `PMINIT /GUS 1`.

See [PicoMEM Audio](PicoMEM-Audio.md) for configuration and resource settings.

## PicoMEM drivers

- **PMMOUSE:** DOS mouse.
- **PMEMM:** EMS memory.
- **PM2000:** NE2000 packet driver.
- **PMDFS:** access to SD and USB files; use PMDFS3 for DOS 3.2 to 3.31.
- **ASTCLOCK:** set the DOS clock from the PicoMEM RTC. Not needed when
  GLaTICK is configured as a ROM and the RTC is enabled.

Download and setup details are on [PicoMEM Drivers](PicoMEM-Drivers.md).
