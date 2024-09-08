# CONFIG.TXT


This file contains parameters that will override the PICOMEM.CFG (BIOS) settings

**Parameters list :**<br />

**BIOS xxxx** > Configure the BIOS Base Address example, "BIOS C800"<br />
BIOS 0 will disable the PicoMEM BIOS emulation but still keep the PicoMEM ports (2A0-2A3) active.<br />

**PREBOOT** > When Present, this will force the BIOS to start when the Option ROM is executed.

This allow to start the setup even if the PC BIOS redirect the BootStrap interrupt after the PicoMEM Init (for Book8088 For example)<br />
This parameter may not work in some machines, as the BIOS is not totally initialized at the begining. (Missing Keyboard or timer init)<br />

**Warning:** The config.txt is supported from the may 28 firmware version.

# WIFI.TXT

The file need to contain the Wifi SSID in the first line, then the Password (in clear) in the second line.<br />
Place the file in the SD card root directory.