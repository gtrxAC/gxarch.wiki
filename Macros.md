Macros use register `%29` as a temporary register, so avoid using `%29` in your programs if you want to use macros. You can see all macros and create your own in [macros.js](https://github.com/gtrxAC/gxarch/blob/main/macros.js).

### `.include <file>`
Pastes the contents of `file` into this file. The directory is relative to where the assembler is located. Very similar to C's `#include`.

### `.ltj <reg1> <reg2> <addr>`
### `.gtj <reg1> <reg2> <addr>`
### `.eqj <reg1> <reg2> <addr>`
Jumps to `addr` if `reg1` is less than/greater than/equal to `reg2`.

### `.ltjs <reg1> <reg2> <addr>`
### `.gtjs <reg1> <reg2> <addr>`
### `.eqjs <reg1> <reg2> <addr>`
Same as above, but calls a subroutine instead of just jumping.

### `.keyj <val> <addr>`
Jumps to `addr` if the keycode `val` is pressed.

### `.keyjs <val> <addr>`
Calls the subroutine at `addr` if the keycode `val` is pressed.

### `.mov <reg1> <reg2>`
Moves the value at `reg1` to `reg2`.