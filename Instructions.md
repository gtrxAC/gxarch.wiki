Instructions can have three types of arguments:
* `reg`: Register. Most instructions operate on registers, load/store are used to access the main memory. Takes one byte.
* `val`: Immediate value. This is a value that is directly part of the instruction, and doesn't depend on registers/memory. Only `set` uses immediate values. Takes one byte.
* `addr`: Memory address. Takes two bytes, in little endian order.

### `nop` No operation
Does nothing.

### `set <reg> <val>` Set
Sets a register to an immediate value.

### `ld <reg> <addr>` Load
Loads a value from memory into a register.

### `ldi <reg1> <reg2>` Load indirect
1. Takes two bytes from registers `reg2` and `reg2 + 1`.
2. Using the bytes as a memory address, loads the value at that address into `reg1`.

### `st <reg> <addr>` Store
Stores the value in a register to a memory address.

### `sti <reg1> <reg2>` Store indirect
1. Takes two bytes from registers `reg2` and `reg2 + 1`.
2. Using the bytes as a memory address, stores the value in `reg1` into that address.

### `add <reg1> <reg2> <reg3>` Add
### `sub <reg1> <reg2> <reg3>` Subtract
### `mul <reg1> <reg2> <reg3>` Multiply
1. Adds/subtracts/multiplies two numbers in `reg1` and `reg2`.
2. Stores the low byte of the result into `reg3`.
3. Stores the high byte of the result into the `h` register (register 30).

### `div <reg1> <reg2> <reg3>` Divide
1. Divides the value in `reg1` by the value in `reg2`.
2. Stores the result in `reg3`.
3. Stores the division remainder into the `r` register (register 31).

### `and <reg1> <reg2> <reg3>` Bitwise AND
### `or <reg1> <reg2> <reg3>` Bitwise OR
### `xor <reg1> <reg2> <reg3>` Bitwise XOR
1. Performs a bitwise operation on the values in `reg1` and `reg2`.
2. Stores the result in `reg3`.

### `eq <reg1> <reg2> <reg3>` Equals
1. Checks if the values in `reg1` and `reg2` are equal.
2. Stores the result in `reg3`, 1 if equal, 0 if not equal.

### `lt <reg1> <reg2> <reg3>` Less than
### `gt <reg1> <reg2> <reg3>` Greater than
1. Checks if the value in `reg1` is less/greater than the value in `reg2`.
2. Stores the result in `reg3`, 1 if the condition is true, 0 if false.

### `jmp <addr>` Jump
Jumps to a memory address.

### `cj <reg> <addr>` Conditional jump
If the value in the register is not 0, jumps to the address.

### `js <addr>` Jump subroutine
Jumps to a memory address, `ret` can be used to return back.

### `cjs <reg> <addr>` Conditional jump subroutine
If the value in the register is not 0, jumps to the address.

### `ret` Return
Jumps back to the instruction after a `js` or `cjs`.

### `dw <reg1> <reg2> <reg3> <reg4>` Draw
`dw` and `at` work as a pair, `dw` takes a part of the tileset and `at` draws it on screen.
1. Sets the source X to the value in `reg1` and Y to the value in `reg2`.
2. Sets the width to `reg3` and height to `reg4`.

### `at <reg1> <reg2>`
1. Sets the destination X to the value in `reg1` and Y to the value in `reg2`.
2. Draws the source image on screen.

### `key <reg1> <reg2>` Key
1. Checks if the key code in `reg1` is pressed.
2. Stores the result into `reg2`, 1 if pressed, 0 if not.
* [`key.gxs`](https://github.com/gtrxAC/gxarch/blob/main/examples/key.gxs) shows how to scan the keyboard for the currently pressed key.
* [`arrows.gxs`](https://github.com/gtrxAC/gxarch/blob/main/examples/arrows.png) shows how to implement WASD/arrow key control in a game.

### `snd <reg1> <reg2> <reg3> <reg4>` Sound
Plays a sound.
* `reg1` contains the waveform type (0 = square, 1 = sawtooth, 2 = sine, 3 = noise). There are constants for these in [`std/common.gxs`](https://github.com/gtrxAC/gxarch/blob/main/std/common.gxs). Multiple sounds with different waveform types can be played at the same time (4 audio channels).
* `reg2` contains the frequency value, in currently unspecified units.
* `reg3` contains the sustain value (how long the sound is).
* `reg4` contains the decay value (how long the fade out is).
[`sfx.gxs`](https://github.com/gtrxAC/gxarch/blob/main/examples/sfx.gxs) is a good example for the `snd` instruction, you can use it to experiment with different values.

### `end` End frame
1. Draws a frame. The next frame will be cleared with black.
2. Checks for keyboard and mouse updates.
* If this instruction is not used, the window will freeze and must be force closed.