Build demo:
```
cmake -S . -B build -G Ninja
cmake --build build
```

To point CMake directly:
`cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=/Users/.../dev/NES/llvm-mos`

Cool, the `.nes` file in `/build` works in MesenCE.