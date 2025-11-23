## Quick Start: How to use CMake in Windows/Ubuntu?
1. Install CMake
- Windows install via [Link](https://cmake.org/download/)
- Ubuntu `apt-get install CMake`
2. Create the project (workspace) folder with `hello.cpp`
3. Create the `CMakeLists.txt`
4. Generate the build system and specifiy the build path: `cmake -S . -B build`
5. Build: `cmake --build .\build`
6. Run cd `.\build\Debug`, run `.\hello.exe` (Windows) or `.\hello` (Ubuntu)
7. Manual remove generated build files rm `-r .\build\` 