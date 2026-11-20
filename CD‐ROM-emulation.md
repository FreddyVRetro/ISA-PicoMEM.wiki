# Introduction

The PicoMEM 2 has emulated CD-ROM and CD Audio. These features are not available on PicoMEM 1.

It is based on the [yyzkevin](https://github.com/yyzkevin) [Panasonic/MKE](https://en.wikipedia.org/wiki/Panasonic_CD_interface) emulation added in the [Picogus](https://github.com/polpo/picogus/wiki/CD-ROM-Emulation)<br />

[El Torito](https://cdfs.com/cdfs-glos-el-torito.html) BIOS extension is also supported, allowing to Boot from CD or use `ELTORITO.SYS` [driver]<br />(https://gitlab.com/FreeDOS/drivers/eltorito/-/tree/master/BIN).

In El Torito mode, the PicoMEM transfer the data via the Shared RAM, for faster transfer.

It support both ISO and CUE/BIN files.<br />
CD ROM emulation does require only I/O port, no DMA or Interrupt is needed.

## CD Images

CD images needs to be stored under the "CDROM" folder in the MicroSD.<br />

Like the HDD images, the files names are limitted to 13 characters.<br />
.ISO and ,CUE files needs to be renamed if they are too long, but .BIN files must remain unchanged.<br />

CD image can be selected from the BIOS SETUP menu, or the OLED Front Panel.

## Enable the MKE CD interface

The MKE interface needs to be enabled in the BIOS Setup page, Disk sub menu.<br />
You can select its base port : `0x250` or `0x260`<br />

ElTorito interface is always active, then CD Boot and `ELTORITO.SYS` can work even if the MKE interface is disabled.<br />

# Boot from CD

[Vincent Besson](https://github.com/vibr77) added the support of CD Boot via the add of [El Torito](https://cdfs.com/cdfs-glos-el-torito.html) BIOS extension.<br />
It is then possible to boot from Windows 95 install CD for example by pressing "C" during the Boot.<br />

# DOS Drivers / install

The PicoMEM will use the default 250 base address.

**CD-ROM needs 2 drivers to be loaded:**<br />
The Hardware driver in the CONFIG.SYS<br />
Then CD Filesystem driver in autoexec.BAT<br />

Multiple CD driver can be load, then the DOS driver can use all of them and mount them on different drives.

## DOS CD DRIVERS ##

**CDMKE** is a driver provided by Creative Labs to use a Panasonic CD reader.

The driver si available [here](https://picog.us/drivers/cdmke.zip) (PicoGUS Site)<br />

Add this line in the CONFIG.SYS:<br />
`DEVICE=CDMKE.SYS /P:250 /Q`

This will create a storage device named `MSCD000` by default, using the port 250.

**ELTORITO** driver can be downloaded from [here](https://cdfs.com/cdfs-glos-el-torito.html)

No hardware resource is needed in this mode, as data transfer is done via BIOS calls.

Add this line in the CONFIG.SYS:
`DEVICE=ELTORITO.SYS`

## MSCDEX/SHSUCDX ##

**MSCDEX** is the DOS CD-ROM/DVD-ROM redirector driver, it is provided by default in DOS.

Add this command line in your AUTOEXEC.BAT:<br />
`MSCDEX /D:MSCD000`

Detailed MSCDEX parameters can be found here: https://www.computerhope.com/mscdex.htm<br />


**SHSUCDX** can also be used instead of **MSCDEX**, it can mount up to 10 Drives and use less memory.<br />
Download from [here](https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/repositories/1.4/html/en/base/shsucdx/20250410.1/index.html)

It is used the same way, adding this line in autoexec.bat:<br />
`SHSUCDX /D:MSCD001`

It can be used for 386 or more, the Driver `SHCDHD86` also exist for 8086/286.