## Definition
This variable is responsible for representing the current resolution mode. The variable is of type `uint32_t`. The data may take on the following values:

- 0: Ingame, in 640x480 mode.
- 1: Main menu, in 800x600 mode.
- 2: Ingame, in 800x600 mode (1.07 and above).
- 3: Unused and unfinished. Ingame, in 1344x700 mode (1.07 and above).

The address can be found by changing resolution accordingly and scanning for the corresponding values. The address type is confirmed to exist in 1.07 and above.

## Screenshots
The following 1.09D screenshot shows the use of this variable as a `uint32_t`.
![D2GFX_ResolutionMode](https://user-images.githubusercontent.com/26683324/54873398-b5130f80-4d92-11e9-8c09-1306ab71cf3d.PNG)
