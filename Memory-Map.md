* `0x0000 - 0xEFFF` Shared ROM/RAM
  * ROM is loaded at `0x0000`.
  * The first two bytes of ROM indicate the entry point address.

* `0xF000 - 0xFEFF` Save RAM
  * The contents of SRAM are saved to a file when exiting.
  * Must be enabled by setting the SRAM toggle `0xFF01` to 1.
  * If disabled, this is just part of ROM/RAM.

* `0xFF00 - 0xFFFF` Reserved
  * Reserved memory locations can be written to, but cannot be executed as code.
  * `0xFF01` Mouse X position
  * `0xFF02` Mouse Y position
  * `0xFF03` Is left mouse button pressed? 1 = yes, 0 = no
  * `0xFF04` Is right mouse button pressed?
  * `0xFF05` SRAM toggle
  * `0xFF06` Random number