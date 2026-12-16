# CS171 Homework 5

The complete submission archive is `CS171-HW5-Li-Yanlong-2024533023.zip`. It contains the C++ source, scene configurations, and the assignment report PDF with rendered figures.

To build and render from the extracted `submission_ready` directory using CMake and Ninja:

```powershell
cmake -S Coding -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
Set-Location build
.\volrend.exe ..\Coding\configs\fw_porous_surf.txt
```

Use `fw_genus2.txt` or `fw_wineglass.txt` to render the other supplied scenes.
