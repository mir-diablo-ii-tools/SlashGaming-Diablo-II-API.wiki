The struct represents a Diablo II Cel File when loaded into memory.

## Definition
In all versions of the game, `CelFile` is defined as the following:
```C
struct CelFile {
  uint32_t version;
  undefined4 unknown_0x04[0x10 - 0x04];
  uint32_t num_directions;
  uint32_t num_frames;
  Cel cels[VARIABLE_SIZE];
};
```

The member `cels` has variable size depending on the size of the loaded Diablo II Cel File.

## Screenshots
The following 1.00 screenshot shows the individual members of `CelFile` and the place in the code that can be used to determine the member order.
![CelFile_01_(1.00).PNG](CelFile_01_(1.00).PNG)

The following 1.14D screenshot shows that the struct has not changed since its introduction, even to version 1.14D.
![CelFile_02_(1.14D).PNG](CelFile_02_(1.14D).PNG)
