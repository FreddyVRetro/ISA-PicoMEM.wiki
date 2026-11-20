# Wiki images and publishing

The copy-ready files are in [`github-upload`](github-upload/README.md). Copy the PNG files from its `jpg` folder into the ISA-PicoMEM repository's `jpg` folder, then update the GitHub Wiki with the pages in its `wiki` folder. The Wiki links already use the intended GitHub image URLs; those images will not appear there until the files are uploaded to the repository's `main` branch.

| Images | Wiki use |
|---|---|
| `wiki_pm2_boot_banner.png` | Startup banner and field descriptions |
| `wiki_pm2_setup_main.png`, `wiki_pm2_setup_memory.png`, `wiki_pm2_setup_disk.png` | Setup Main, Memory and Disk pages |
| `wiki_pm2_setup_audio.png`, `wiki_pm2_setup_other.png`, `wiki_pm2_setup_tools.png` | Setup Audio, Other and Tools pages |
| `wiki_pm2_panel_init.png`, `wiki_pm2_panel_home.png`, `wiki_pm2_panel_post_error.png` | Front-panel startup and POST examples |
| `wiki_pm2_panel_menu_floppy.png`, `wiki_pm2_panel_menu_cdrom.png` | Front-panel image-selection menus |
| `wiki_pm2_panel_image_list.png`, `wiki_pm2_panel_floppy_confirm.png`, `wiki_pm2_panel_cd_confirm.png` | OLED image browser, destination drive and CD confirmation |
| `wiki_pm2_panel_menu_audio.png`, `wiki_pm2_panel_cd_audio_playing.png` | Front-panel audio-CD controls |
| `wiki_pm2_panel_cd_audio_error.png` | OLED message when an image has no audio tracks |

These are rendered examples, not photographs. The names, firmware date and settings shown are examples; check the screens against the released firmware before publication. In particular, the Disk screen's older 13-character warning does not reflect the current limit for existing image files. The existing ISA-PicoMEM board photographs can still be reused; a labelled front-panel photograph would be useful when available.
