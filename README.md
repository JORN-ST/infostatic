# infostatic

A small C99 static-library scaffold built with CMake. The current interface declares image-format identifiers (`BMP`, `JPG`, `PNG`) and drawing-command structures for rectangles and triangles.

The repository currently provides declarations and a global command object; it does not contain image encoders or a complete drawing implementation.

## Build

Requirements: CMake 3.0 or newer and a C compiler.

```sh
cmake -S . -B build
cmake --build build
```
