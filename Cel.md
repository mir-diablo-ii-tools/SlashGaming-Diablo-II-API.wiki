The struct represents a single frame of a [CelFile](CelFile).

## Definition
In all versions of the game, `Cel` is defined as the following:
```C
struct Cel {
  undefined4 unknown_0x00;
  int32_t width;
  int32_t height;
  int32_t offset_x;
  int32_t offset_y;
};
```

## Screenshots
The following 1.00 screenshot shows the individual members of `Cel` and the place in the code that can be used to determine the member order.
![Cel_01_(1.00).PNG](Cel_01_(1.00).PNG)

The following 1.14D screenshot shows that the struct has not changed since its introduction, even to version 1.14D.
![Cel_02_(1.14D).PNG](Cel_02_(1.14D).PNG)
