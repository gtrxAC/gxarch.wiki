Instructions can have three types of arguments:
* `reg`: Register. Most instructions operate on registers, load/store are used to access the main memory. Takes one byte.
* `val`: Immediate value. This is a value that is directly part of the instruction, and doesn't depend on registers/memory. Only `ld` uses immediate values. Takes one byte.
* `addr`: Memory address. Takes two bytes, in little endian order.

## `nop` No operation
Does nothing.

## `set <reg> <val>` Set
Sets a register to an immediate value.

## `ld <reg> <addr>` Load
Loads a value from memory into a register.

## `ldi <reg1> <reg2>` Load Indirect
1. Takes two bytes from registers `reg2` and `reg2 + 1`.
2. Using the bytes as a memory address, loads the value at that address into `reg1`.

## `st <reg> <addr>` Store
Stores the value in a register to a memory address.

## `sti <reg1> <reg2> Store Indirect
1. Takes two bytes from registers `reg2` and `reg2 + 1`.
2. Using the bytes as a memory address, stores the value in `reg1` into that address.

## `add <reg1> <reg2> <reg3>` Add
## `sub <reg1> <reg2> <reg3>` Subtract
## `mul <reg1> <reg2> <reg3>` Multiply
1. Adds/subtracts/multiplies two numbers at `reg1` and `reg2`.
2. Stores the low byte of the result into `reg3`.
3. Stores the high byte of the result into the `h` register (register 32).

## `div <reg1> <reg2> <reg3>` Divide
1. Divides the value in `reg1` by the value in `reg2`.
2. Stores the result in `reg3`.
3. Stores the division remainder into the `r` register (register 33).