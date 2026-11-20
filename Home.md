# ISA PicoMEM wiki

This Wiki contains information about the PicoMEM.

## Getting started

### 1. Check your board and firmware

Identify your PicoMEM model and use the firmware intended for that board. Follow the programming instructions if an update is needed.

**[Firmware downloads, update instructions and release notes](https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/firmware)**

### 2. Prepare the microSD card

Format the card as FAT16, FAT32 or exFAT. Create `FLOPPY` and `HDD` folders in its root and copy your disk images into them. PicoMEM 2 can also use a `CDROM` folder for CD images. For a first boot, use a bootable DOS floppy or a prepared hard disk image.

**[Disk images and microSD preparation instructions](https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/images)**

You normally choose your drives in Setup, not in a text file. If your computer needs a different BIOS address or other startup settings, see [Configuration files](Configuration-files.md). Also check [Computer-specific configurations](Computer-specific-configurations.md) for advice about your machine.

### 3. Install the card

Switch off and unplug the PC before fitting the card, inserting the microSD card or changing jumpers. Check the IRQ jumpers for your board and make sure its I/O ports and memory window do not conflict with another adapter; see the resource guidance below.

### 4. Open Setup and choose your disks

Switch on the PC and press **S** when the PicoMEM banner appears. Check the **Main** page, then open **Disk** and select your floppy and/or hard disk images. Leave optional emulated devices disabled initially. Press **Esc** to save and leave Setup.

See [BIOS Setup usage](BIOS-Setup-usage.md) for the banner, screenshots and settings. If another disk BIOS such as XTIDE should handle booting, check the **PicoMEM Boot Code** setting.

### 5. Boot DOS

Boot from your prepared hard disk image, or press **A** at the PicoMEM boot prompt to boot from a mounted floppy image. A newly created empty hard disk image still needs partitioning and formatting: boot from a DOS floppy, then use `FDISK` and `FORMAT` as you would with a real disk.

### 6. Add the drivers and features you need

Copy the DOS utilities to your DOS drive and follow the instructions for the features you want. For example, `PMINIT` initializes sound devices and can install disk-swap shortcuts; EMS, the DOS mouse and networking use their own drivers. Enable features one at a time and check for resource conflicts.

**[Driver and utility downloads](https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/drivers)** - **[Driver setup and usage](PicoMEM-Drivers.md)**

For the optional PicoMEM 2 OLED and buttons, see [PicoMEM 2 front panel](PicoMEM-2-Front-Panel.md).

## I/O, Memory and Interrupt conflicts

As the PicoMEM can emulate many devices, check for resource conflicts. If the PC does not boot, disable optional emulated devices and re-enable them one by one to find a conflict.

**Even with everything disabled, the PicoMEM use:**<br />
The **I/O ports 2A0h-2A7h** (which must be free of other devices)<br />
**One Hardware Interrupt** configured via a "Jumper" on the board.<br />
**24 KB of memory space**, at D0000h-D5FFFh by default.<br />

**List of commonly used IO Port can be found here:**<br />
https://www.stanislavs.org/helppc/ports.html<br />
https://wiki.osdev.org/I/O_Ports<br />
https://bochs.sourceforge.io/techspec/PORTS.LST<br />

**List of Hardware Interrupts**<br />
https://en.wikipedia.org/wiki/Interrupt_request

## PicoMEM 1 & 2 Interrupts:

**PicoMEM 1:**<br />
The PicoMEM 1 uses one hardware interrupt.<br />
Fit **only one IRQ jumper** on a PicoMEM 1.<br />
This interrupt is redirected to the PicoMEM BIOS that can start any other IRQ.<br />
For example, when you put the Jumper on the IRQ 7 and Configure the IRQ 3 for the network card, the IRQ 3 is launched by the PicoMEM BIOS, via the IRQ7.<br />
The PicoMEM IRQ is needed if you want multiple interrupt (IRQ3 for NE2000, IRQ5 for Sound Blaster) and it is also used by the PicoMEM Mouse.<br />

**PicoMEM 2:**<br />
The **PicoMEM 2 can use every hardware IRQ independently** : You can add a jumper to the IRQ 3,5,6 and 7.<br />
The PicoMEM 2 will use the highest IRQ for its usage and others can be used for audio/network emulation.<br />