# PicoMEM DOS Drivers

## PMINIT : Initialisation and configuration tool.

I will regularly update the tools to add init fonctions when DOS is Booted.<br />

To enable the Key Shortcut: (Left Shift + Ctrl + F1 for information and F2 For A: Floppy change)<br />
PMINIT /k

/adlib x - Enable/Disable the Adlib output (0:Off 1:On)<br />
/cms x - Enable/Disable the CMS output (0:Off 1:220 x:Port)<br />
/tdy x - Enable/Disable the Tandy output (0:Off 1:2C0 x:Port)<br />
/mmb x - Enable/Disable the Tandy output (0:Off 1:300 x:Port)<br />
/j x - Enable/Disable the Joystick (0:Off 1:On)<br />
/diag - Start in Diagnostic Mode<br />

## PMMOUSE : Mouse Driver

PMMOUSE is the PicoMEM Mouse driver, it is a modified version of CTMouse.
There is no need to enter any port and IRQ, everything is detected automatically.

## PMEMM : EMS Driver

PMEMM is the EMS Driver, a modified LTEMM Driver supporting the EMS Ports detection and test, plus 4Mb of EMS.<br />

You need to add it in CONFIG.SYS, like this :<br />
DEVICE=PMEMM.EXE /n<br />

/n means no RAM Test.<br />
The Driver is able to detect the PicoMEM, the EMS Port and Address.<br />
Then, /p and /i parameters are not needed.<br />

## USE!UMBS : UMB RAM Driver

If you want to experiment with UMB, to extend the RAM above the 640Kb, you can go through this Vogons forum subject:<br />
https://forum.vcfed.org/index.php?threads/loading-dos-high-on-a-xt.32320/

## PM2000 : Network Packet Driver

As the PicoMEM is ne2000 compatible, PM2000 is exactly the same driver as the ne2000 With parameters auto detection (IRQ and Port)<br />
Then, unlike ne2000.exe, it does not load the driver if the ne2000 is not detected.<br />


## PMDFS.EXE : Use USB and SD disk under DOS<br />

This driver will map the MicroSD and one USB dongle as "FileShare / Network redirector" type drive.<br />
Using this driver, you can hotplug, copy files from an USB, and store whatever you want to the MicroSD directly, even edit the PicoMEM Config files.<br />

This driver is derivated from the etherDFS driver by Mateusz Viste<br />

Usage: pmdfs rdrv-ldrv [rdrv2-ldrv2 ...] [options]<br />
       pmdfs /u<br />
    rdrv is S for SD, U for USB<br />

Options:<br />
/q      quiet mode (print nothing if loaded/unloaded successfully)<br />
/u      unload PMDFS from memory\<br />

Example: pmdfs S-D U-E<br />
> will map the SD to D and USB to E<br />

**Use PMDFS3 for DOS 3.2 to 3.31 and PMDFS for DOS 4 and more.**<br />

Warning : This driver can't be used if the PicoMEM BIOS is not loaded.<br />

## ASTCLOCK.COM : PicoMEM RTC emulation<br />

The PicoMEM added the first AST 6 Pack board RTC emulation.<br />

ASTCLOCK can set the DOS date to the PicoMEM time and can update it if kept resident.<br />

Usage : ASTCLOCK /R  (/R for resident)<br />

**WARNING :** The PicoMEM RTC initially set the date to May 22 2025 and stay saved only if th ePicoMEM is kept powered on, via the USB port.<br />
Time is saved after a PC soft reboot.<br />
