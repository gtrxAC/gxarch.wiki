# Examples
* [hello.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/hello.gxs) is a well documented hello world which shows how to call standard library routines.
* [arrows.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/arrows.gxs) shows how to create a moving player character and get user input.
* [template.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/template.gxs) shows a basic program structure and can be used as a base for your own programs.
* [mouse.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/mouse.gxs) shows how to read mouse variables.
* [cps.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/cps.gxs) is a simple game with buttons that change the game's state.

# `if` statement
```asm
; Assuming the condition you want to check is in register %1.
; You can change the number after "cj" to change the condition register.

; "myifstmt" and "afterifstmt" must have unique names because they are labels.
; Tip: use descriptive labels to make your code more readable, e.g. `drawplayer`
;      if the next thing you're going to do is drawing the player

    ; do stuff that changes %1
    ; ...
    cj %1 myifstmt
    jmp afterifstmt

myifstmt:
    ; do stuff if condition passed
    ; ...

afterifstmt:
    ; this gets run after the if statement, regardless of condition
    ; ...
```

# `if` statement (using subroutines)
```asm
; Assuming the condition you want to check is in register %1.

    ; do stuff that changes %1
    ; ...
    cjs %1 myifstmt
    ; this gets run after the if statement, regardless of condition
    ; ...
    ; use jump instructions as guards to make sure you don't go inside the if statement again!

myifstmt:
    ; do stuff if condition passed
    ; ...
```

# `if/else` statement
```asm
; assuming the condition you want to check is in register %1
; "myifstmt", "myelsestmt" and "afterifstmt" must have unique names

    ; do stuff that changes %1
    ; ...
    cj %1 myifstmt
    jmp myelsestmt

myifstmt:
    ; do stuff if condition passed
    ; ...
    jmp afterifstmt

myelsestmt:
    ; do stuff if condition didn't pass
    ; ...

afterifstmt:
    ; this gets run after the if statement, regardless of condition
    ; ...
```

# `for` loop
```asm
; Assuming the following registers (you can change these):
; %0 = iterator
; %1 = maximum iteration
; %2 = increment (step)

    ; set initial values for iterator, maximum and increment
    ; ...
myloop:
    ; do stuff with iterator
    ; ...

    add %0 %2 %0
    .ltj %0 %1 myloop
```

# Two-dimensional `for` loop
Useful for drawing tile maps.
```asm
; Assuming the following registers (you can change these):
; %0 = first iterator
; %1 = second iterator
; %2 = maximum iteration for first
; %3 = maximum iterator for second
; %4 = increment for first
; %5 = increment for second

    ; set initial values for first iterator and both maximums/increments
    ; ...
myloop1:
    ; set initial value for second iterator
    ; this needs to be reset for every iteration of the first loop
    ; for example `set %1 0`
    ; ...
myloop2:
    ; do stuff with iterators
    ; ...

    add %1 %5 %1
    .ltj %1 %3 myloop2

    add %0 %4 %0
    .ltj %0 %2 myloop1
```

# Register management
In most gxarch [examples](https://github.com/gtrxAC/gxarch/tree/main/examples) as well as the [standard library](https://github.com/gtrxAC/gxarch/tree/main/std), the following convention is used for managing registers:
* `%0 - %3`: immediates, set to a constant value which is only used for a few instructions, then they can be safely overwritten
* `%4 - %19`: general purpose
* `%20 - %28`: subroutines and their parameters/return values, their usage should be explained in comments around the subroutine
* `%29`: [macros](https://github.com/gtrxAC/gxarch/wiki/Macros), should not be used for anything else
* `%30 - %31`: used internally for result high byte and division remainder, should not be used for anything else

You should clearly divide your code into segments to make sure you're not reading from registers that have been overwritten by some other code, or overwriting registers when their values are still being used. Remember to use comments!