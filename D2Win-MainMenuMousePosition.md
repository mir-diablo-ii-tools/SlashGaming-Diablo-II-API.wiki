## Definition
The variables are based on the position of the mouse cursor relative to the game window, with one representing the x-position, and the other representing the y-position. These values change in both the main menu and ingame, despite their names. However, these data values are only accessed by the game in the main menu. The variables are both of type `int32_t`.

The addresses can be located by repeatedly moving the mouse cursor to the upper left corner of the screen and scanning for values less than 240, and then moving the cursor to the lower right corner and scanning for values greater than 240.

## Screenshots
The following 1.00 screenshot confirms that they are both `int32_t`.
![D2Win_MousePosition](https://user-images.githubusercontent.com/26683324/54887727-76915980-4e53-11e9-806b-b32f85479f9a.PNG)
