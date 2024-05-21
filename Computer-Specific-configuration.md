# How to use the PicoMEM with existing HDD ?

# How to use the PicoMEM with the Book8088 ?

To allow the PicoMEM to Start, the PicoMEM BIOS setup must start before the XTIDE BIOS
To do this, a special configuration was designed : 
Add PREBOOT in the config.txt file in the uSD home directory. (Not implemented in April 24 Firmware)

For a Boof 8088 with VGA :
It is recommended to add BIOS C800 to place the PicoMEM BIOS at the begining of the extension ROM Address Space.

EMS : Select the port 388, default port (368) will not work.
