* `0x0000 - 0xEFFF` Shared ROM/RAM
  * ROM is loaded at `0x0000`.
  * Make sure you only declare variables in memory locations outside the ROM (the ROM is not truly read-only, but changes to it are not saved, this allows for self modifying code).
  * The ROM should begin with a header:
    * `0x0000 - 0x0001` The entry point address of the program
    * `0x0002 - 0x0004` The RGB color values of the screen background color
    * `0x0005` Does the program use a save file (0 = no, 1 = yes)

* `0xF000 - 0xFEFF` Save RAM
  * The contents of SRAM are saved to a file when exiting.
  * Only enabled if the 6th byte of the ROM is non-zero (`0x0005`).
  * If disabled, this is just part of RAM.

* `0xFF00 - 0xFFFF` Reserved
  * Reserved memory locations can be written to, but cannot be executed as code.
  * Note: you should use the constants from [`common.gxs`](https://github.com/gtrxAC/gxarch/blob/main/std/common.gxs) instead of directly using the addresses.
  * `0xFF00` Mouse X position
  * `0xFF01` Mouse Y position
  * `0xFF02` Is the left mouse button pressed? 1 = yes, 0 = no
  * `0xFF03` Is the right mouse button pressed?
  * `0xFF04` Random number
  * Note: the following 4 addresses are only available if you include [`std/mouse.gxs`](https://github.com/gtrxAC/gxarch/blob/main/std/mouse.gxs) and call `updatemouse` every frame.
    * `0xFF05` How many frames has the left mouse button been pressed for?
    * `0xFF06` How many frames has the right mouse button been pressed for?
    * `0xFF07` Has the left mouse button been released this frame?
    * `0xFF08` Has the right mouse button been released this frame?