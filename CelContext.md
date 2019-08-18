The struct represents a context for which a [CelFile](CelFile) [frame](Cel) could be used. This is commonly used to pass a [CelFile](CelFile) with parameters for various function calls.

## Definition
### 1.00
```C
/* sizeof: 0x48 */
struct CelContext {
  /* 0x00 */ undefined4 unknown_0x00;
  /* 0x04 */ CelFile* cel_file;
  /* 0x08 */ uint32_t frame;
  /* 0x0C */ uint32_t direction;
  /* 0x10 */ undefined unknown_0x10[0x48 - 0x10];
};
```

### 1.12A
```C
/* sizeof: 0x48 */
struct CelContext_1_12A {
  /* 0x00 */ undefined unknown_0x00[0x38 - 0x00];
  /* 0x38 */ uint32_t direction;
  /* 0x3C */ CelFile* cel_file;
  /* 0x40 */ uint32_t frame;
  /* 0x44 */ undefined unknown_0x44[0x48 - 0x44];
};
```

### 1.13C - 1.14D
```C
/* sizeof: 0x48 */ struct CelContext_1_13C {
  /* 0x00 */ uint32_t frame;
  /* 0x04 */ undefined unknown_0x04[0x34 - 0x04];
  /* 0x34 */ CelFile* cel_file;
  /* 0x38 */ undefined unknown_0x38[0x40 - 0x38];
  /* 0x40 */ uint32_t direction;
  /* 0x44 */ undefined unknown_0x44[0x48 - 0x44];
};
```

## Screenshots
The following 1.00 screenshot shows the individual members of `CelContext` and the place in the code that can be used to determine the member order.
![CelContext_01_(1.00).PNG](CelContext_01_(1.00).PNG)

The following 1.10 screenshot shows that the struct has not changed since its introduction, even to version 1.10.
![CelContext_02_(1.10).PNG](CelContext_02_(1.10).PNG)

The following 1.12A screenshot shows the struct's member order.
![CelContext_03_(1.12A).PNG](CelContext_03_(1.12A).PNG)

The following 1.13D screenshot shows the struct's member order.
![CelContext_04_(1.13D).PNG](CelContext_04_(1.13D).PNG)

The following 1.14C screenshot shows that the struct is the same as the one in 1.13C.
![CelContext_05_(1.14C).PNG](CelContext_05_(1.14C).PNG)

The following 1.14D screenshot shows that the struct is the same as the one in 1.13C.
![CelContext_06_(1.14D).PNG](CelContext_06_(1.14D).PNG)
