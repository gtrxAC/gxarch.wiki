# Default tileset
`assets/tileset.png` is used as the default tileset for programs which don't have their own tileset image. It only contains the default font, which is compatible with the `std/print.gxs` subroutine, with the parameters:

```
val PRINT_CHARSPERLINE 32  ; each line has 32 characters (128px total)
val PRINT_WIDTH 4          ; each character is 4 pixels wide
val PRINT_HEIGHT 8         ; and 8 pixels tall
.include std/print.gxs
```
There is also `assets/tileset2.png` which is fully compatible with the default tileset but has black borders around all characters to make them more visible with light backgrounds. It is not used by default but can be used as a base for custom tilesets. The [arrows](https://github.com/gtrxAC/gxarch/blob/main/examples/arrows.gxs) example uses it because the default tileset is hard to see with a green background.

`assets/tilesetv.png` is the same as the default tileset but it's made to work with variable width font printing using [std/printv.gxs](https://github.com/gtrxAC/gxarch/blob/main/std/printv.gxs). The [vfont](https://github.com/gtrxAC/gxarch/blob/main/examples/vfont.gxs) example uses it, that example also contains the character widths array needed to use the font. This tileset is also not used by default, but you can use it in your program by copying the tileset and renaming it to the same as your program, keeping the file extension.

# Custom tilesets
Using a custom tileset is recommended for anything other than a simple text-based program. The image can be up to 128 × 128 pixels and up to 16 colors (transparent counts as a color). It should be named the same as your program, in the same folder, but with `.png` file extension instead of `.gxa`.