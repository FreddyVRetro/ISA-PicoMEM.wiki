

## Main Menu

The Main Menu display the detected System (Before upgrade) RAM, and the Detected Hardware IRQ.

* Fast Boot : Reduce the Wait time for the BIOS Setup and Boot when On

## Memory Menu

<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_RAM.jpg" align="middle" height=40% width=40% ></a>

In this Menu, you can visualize the Memory present in the PC (Conventional (DOS), ROM, UMB) and the reserved/ROM part.
The PC Memory is divided in Segment (Block of 64Kb of Memory), and the PicoMEM can extend it in Block of 16Kb.

As the PicoMEM is a 8Bit ISA Card, it can see only 1Mb of Memory, then 16 Segment in total (0 to F)

The only way to extend the Memory with a 1Mb capable board is one of these 3 Method:
- Extend the [Conventionnal Memory](https://en.wikipedia.org/wiki/Conventional_memory) (The 640Kb zone from Segment 0 to 9) Up to 640Kb or 736Kb.
- Add UMA/UMB [(Upper Memory Area)](https://en.wikipedia.org/wiki/Upper_memory_area) on free zone in Segment A to E.
- Add EMS [(Expanded Memory)](https://en.wikipedia.org/wiki/Expanded_memory): This is a type of Memory using 16Kb windows that can be mapped anywhere in a larger Memory. EMS Use the Segment D or E.



## Disk Menu:
<a href="url"><img src="https://github.com/FreddyVRetro/ISA-PicoMEM/blob/main/jpg/BIOS_DISK.jpg" align="middle" height=40% width=40% ></a>


! Can Work only if the MicroSD is inserted and Detected.

## Advanced

## Other Infos

The PicoMEM BIOS Still contains some menu/Item not Active :


Memory:
- ROM File not implemented yet.

Disk:
- Boot HDD Number not implemented Yet

Advanced:
- SD Speed and PSRAM Speed are not active, they will allow to adjust the respective devices clock frequency to adapt to different components.

