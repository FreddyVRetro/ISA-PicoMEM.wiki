# ISA PicoMEM wiki

This Wiki contains information about the PicoMEM.

## Getting started

You may need to **update your board to the latest firmware**.<br />
The firmware directory contains the latest firmware, programming instructions and revision history.<br />
https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/firmware

Then, prepare a **microSD card** with folders, images and configuration files.<br />
Instructions on how to configure a MicroSD can be found under the Github images folder:<br />
https://github.com/FreddyVRetro/ISA-PicoMEM/tree/main/images<br />

See [Configuration files](Configuration-files.md) for the BIOS base address and other settings.

See [BIOS Setup usage](BIOS-Setup-usage.md) for the startup banner and Setup pages.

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