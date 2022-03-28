The gxarch assembler has three different types of variables. Variables can be global (accessible from anywhere within that program, after it has been defined) or local to a block scope inside braces `{ ... }`. They can be shadowed, so if two variables of the same name exist, one is global and one is local to the current scope, the local one is always used inside that scope. Variables of different types cannot be mixed together, so for example an instruction that wants a register cannot receive a value.

## Values
Single byte (8-bit, 0 to 255) values used to represent constants.

### `dat <value>, <value>, ...`
Adds bytes to the final program. Each `value` can be a number or a variable containing a value. Each value must be separated by a comma.

### `val <name> <value>`
Sets a variable called `name` to a value of `value`.

## Addresses
Two-byte (16-bit, 0 to 65535) values used to represent memory addresses or larger constants.

### `datl <address>, <address>, ...`
Adds addresses to the final program. Similar to `dat`. Used for specifying the entry point of a program.

### `addr <name> <value>`
Similar to `val` but for addresses.

## Registers
Single byte (8-bit, but only 5 are used, 0 to 31) values used to represent registers. 

### `reg <name> <register>`
Sets a variable called `name` to a register value of `register`. This can be used to create something similar to local variables in higher level languages.

```asm
reg first %4
reg second %5
add first second first
```
is the same as
```asm
add %4 %5 %4
```