Want to add a compatibility report to this list? Please [open an issue](https://github.com/polpo/picogus/issues/new).

Key:
🟢 - Perfect
⚠️ - Works with issues
🛑 - Does not work at all


# Sound Blaster

Sound Blaster to be released on the October/November Firmware

## Demos

| Status | Name | Notes |
|---|---|---|
| 🛑 | 2nd Reality | Fail to init the Sound Card |
| 🛑 | Magic Biniou / Eclipse | No sound |
| 🛑 | Solstice | Crash at SB Init (MIDAS) |

## Trackers

| Status | Name | Notes |
|---|---|---|

## Music players

| Status | Name | Notes |
|---|---|---|
| 🟢 | Mod Master XT | Sound crackling at 13KHz and 44.1KHz, Not working on Slow PC |

## Games

Test done on a Pentium 75.
Sound Blaster is done via DMA emulation. This require to use one interrupt to do 2 actions.
Then, lot of games autodetection fail. For example, Sierra games fail to detect, but it is possible to patch them....
Due to its emulation nature, Sound Does not work if EMM386 is loaded.
Sometimes, a game fail to init SB and crash the sound, so, other games will fail after it.

| Status | Name | Notes |
|---|---|---|
| 🛑 | Alien Breed | Crash at setup test |
| ⚠️ | Alien Carnage | Need to force SB in the game menu |
| 🟢 | Batman Forever (MILES) | Digital Ok No music ? |
| ⚠️ | Biomenace /Apogee | Not sure if there is Digital sound|
| 🟢 | Comanche | |
| 🟢 | Day of the Tentacle | |
| 🟢 | Death Rally | |
| 🟢 | Descent | |
| 🟢 | Doom | V1.9 and don't use EMM386  |
| 🟢 | Doom II |  |
| 🛑 | Dune | Adlib Ok, Digital not detected |
| 🟢 | Dune 2 | |
| 🟢 | Duke Nukem 3D | | 
| 🛑 | Dyna Blaster | Music Ok, Sound PC Speaker|
| ⚠️ | Epic Pinball | Problem of music tempo |
| 🛑 | Earthworm Jim (DSIK) | No sound |
| 🟢 | Flying Tigers (DSIK) | |
| 🟢 | Heretic | |
| 🟢 | Hexen | |
| 🟢 | Hocus Pocus | |
| 🟢 | Jazz Jackrabbit | |
| 🛑 | LBA | Crash at the begining  |
| 🛑 | Lemmings 2 | No digital sound |
| 🟢 | One Must Fall |  |
| ⚠️ | Pinball Fantasies | Play too fast, work with Covox |
| 🟢 | Quake |  |
| 🛑 | Raptor: Call of the Shadows | SB detection problem |
| 🟢 | Rise Of The Triad | |
| 🛑 | Sierra Games | Most of the Sierra games using a .DRV fail (detection problem) |
| 🟢 | Warcraft I & II | |

# Tandy 3-Voice

# CMS/Game Blaster