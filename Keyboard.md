Related example: [key.gxs](https://github.com/gtrxAC/gxarch/blob/main/examples/key.gxs)

Most keys in gxarch are made to match their ASCII equivalents, even some function keys.
* Escape: `0x1b`
* Backspace: `0x08`
* Tab: `0x09`
* Enter: `0x0a`
* Ctrl, Win, Alt: `0x11 - 0x13`
* F1 to F12: `0x80 - 0x8b`
* Up, left, down, right: `0x8c - 0x8f`

Uppercase/lowercase letters and symbols like `!"#%&/()` have their own separate keycodes in gxarch, which can be activated by pressing Shift with the appropriate key pressed. Shift and Caps Lock don't have their own keycodes.

You don't have to remember all of these keycodes, [common.gxs](https://github.com/gtrxAC/gxarch/blob/main/std/common.gxs) in the standard library has constants for them.