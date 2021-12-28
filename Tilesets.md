# Default tileset

`assets/tileset.png` is used as the default tileset for programs which don't have their own tileset image. It only contains the default font, which is compatible with the `std/print.gxs` subroutine, with the parameters:

```
val PRINT_CHARSPERLINE 32  ; each line has 32 characters (128px total)
val PRINT_WIDTH 4          ; each character is 4 pixels wide
val PRINT_HEIGHT 8         ; and 8 pixels tall
.include std/print.gxs
```
There is also `assets/tileset2.png` which is fully compatible with the default tileset but has black borders around all characters to make them more visible with light backgrounds. It is not used by default but can be used as a base for custom tilesets. The `arrows` example uses it because the default tileset is hard to see with a green background.

# Default tileset in gxvm.html
In the web version, a base64 encoded copy of tileset.png is included in the HTML file. To replace the default tileset, follow these steps:

1. [Base64 encode](https://www.base64-image.de/) your image and copy the result. It should look something like: `data:image/png;base64,iVBORw0KGgoAAA...`
2. Find the tileset definition. It should be around line 37. You can Ctrl + F for `img id="tileset2"` to find it.
3. Replace everything inside the quotation marks after `src=` with the new encoded image.

# Custom tilesets
Using a custom tileset is recommended for anything other than a simple text-based program. The image can be up to 128 × 128 pixels and up to 16 colors (transparent counts as a color). It should be named the same as your program, in the same folder, but with `.png` file extension instead of `.gxa`.

You don't need to Base64 encode a custom tileset for web, but if you want to contain everything in one HTML file, you can replace the default tileset following the steps shown above.