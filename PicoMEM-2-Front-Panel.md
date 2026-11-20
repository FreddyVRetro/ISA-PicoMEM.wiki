# PicoMEM 2 front panel

The optional PicoMEM 2 front panel has an OLED display and buttons. It shows startup information and lets you change floppy and CD images while the computer is running. PicoMEM 1 does not have this front panel.

![PicoMEM front-panel startup screen](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_init.png)

![PicoMEM front-panel home screen](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_home.png)

These are rendered OLED screenshots, not photographs; the appearance and available menus may vary with the firmware.

## Buttons

| Button | Action |
|---|---|
| **NEXT** | Move to the next menu or list entry |
| **PREVIOUS** | Move to the previous menu or list entry |
| **SELECT** | Open a menu or choose an entry |
| **BACK** | Return to the previous screen |

Use **NEXT** and **PREVIOUS** from the home screen to browse the menus. The display dims after inactivity; pressing a button wakes it.

## Startup and POST codes

During startup, the display can show the PC BIOS POST codes sent to port **80h** and the PicoMEM POST codes sent to port **81h**. PC BIOS codes depend on your computer. PicoMEM codes show the progress of its own initialization.

For example, PicoMEM code **80** indicates a port error and **85** a boot failure. These are code values, not the port numbers.

![Example PicoMEM port-error display](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_post_error.png)

## Changing a floppy

![Floppy menu](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_menu_floppy.png)

Open **Floppy** with **SELECT**, browse the image list, and choose an image. Select the destination drive when prompted. The entry **-=None=-** ejects an image, folders appear in brackets, and `[..]` returns to the parent folder. Drive B: must already have an image configured before you swap it.

![OLED image browser showing a folder and a selected disk image](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_image_list.png)

![OLED destination selection with drive A selected](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_floppy_confirm.png)

## Changing a CD

![CD-ROM menu](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_menu_cdrom.png)

Open **CD-ROM**, choose an image or eject the current image, and confirm the choice. The CD device must be enabled in Setup using a free **MKE CD Port**. See [CD-ROM emulation](CD‐ROM-emulation.md) for image preparation and DOS drivers.

![OLED CD-ROM confirmation with Yes selected](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_cd_confirm.png)

## Audio CDs

![Audio CD menu](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_menu_audio.png)

The **Audio** menu can select and play tracks on a mounted audio CD image. **SELECT** pauses or resumes playback; **BACK** returns to the menu. Connect speakers to the PicoMEM audio output and ensure audio is enabled.

![Playing an audio CD track](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_cd_audio_playing.png)

If the mounted image has no audio tracks, the panel shows **No CD Audio**:

![OLED No CD Audio message](https://raw.githubusercontent.com/FreddyVRetro/ISA-PicoMEM/main/jpg/wiki_pm2_panel_cd_audio_error.png)

## Information and device messages

The **Info** menu shows card memory information on the panel. The panel can also briefly show messages when a sound device or USB game pad is started.
