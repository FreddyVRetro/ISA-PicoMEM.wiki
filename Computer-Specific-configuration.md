# How to use the PicoMEM with existing HDD ?

**With a Legacy HDD (XTA, Filecard, IDE)**
When an existing Legacy HDD is present, it will be put as HDD0.
If you want to add a PicoMEM disk image, place it as HDD1.
The PicoMEM Will boot only on the HDD0. 
Then, if the computer disk is not bootable, it is not possible to Boot the machine on a disk.

**With an XTIDE**
You need to place the XTIDE BIOS (ROM Address) Before the PicoMEM BIOS.
Then, it is recommended to place the XTIDE in C800, then the PicoMEM in D000.
You can configure any disk you want (3 max) and the XTIDE will place its Disk after the PicoMEM ones.
You also need to disable the "Use PicoMEM Boot code" to allow the XTIDE to Start.
Then, it is not possible to have a PicoMEM Image and Boot on an XTIDE Disk.

# How to use the PicoMEM with the Book8088 ?

To allow the PicoMEM to Start, the PicoMEM BIOS setup must start before the XTIDE BIOS
To do this, a special configuration was designed : 
Add PREBOOT in the config.txt file in the uSD home directory. (Not implemented in April 24 Firmware)

For a Boof 8088 with VGA :
It is recommended to add BIOS C800 to place the PicoMEM BIOS at the begining of the extension ROM Address Space.

EMS : Select the port 388, default port (368) will not work.
