The NDLL acts as a "glue code" between C and Haxe, you write your functions on C and then you can call them on Haxe by using Haxe's [C Foreign Functions Interface](http://old.haxe.org/doc/cpp/ffi). You build the NDLL just like any other shared library on your C++ compiler. Use the corresponding command to build it.

# Prerequisites

1. **Haxe**: make sure you have installed the latest version of [Haxe](https://haxe.org/download/). 
2. **hxcpp**: after installing haxe install `hxcpp` library by typing `haxelib install hxcpp` on your terminal.

# Compiling the NDLL

## Visual Studio on Windows

Note: This should work on *Visual Studio 15 2017* and newer versions. You will need to additionally install the *Visual Studio C++ Redistributable*.

```bash
cl /D_USRDLL /D_WINDLL ./src/modioWrapper.cpp ./src/modioWrapperCallbacks.cpp ./src/modioWrapperObjects.cpp lib/windows32/modio.lib /I include /link /DLL /OUT:./modioWrapperWindows_x86.ndll
```

This will generate the `modioWrapperWindows_x86.ndll`.

## G++ on Linux

```bash
g++ -L./lib/linux64 ./src/modioWrapper.cpp ./src/modioWrapperCallbacks.cpp ./src/modioWrapperObjects.cpp -shared -o ./modioWrapperLinux_x64.ndll -I./include -lmodio -fPIC -Wl,-rpath . -std=c++11
```

This will generate the `modioWrapperLinux_x64.ndll`.

## Clang on Mac OS

```bash
clang++ -shared -L./lib/macos -lmodio ./src/modioWrapper.cpp ./src/modioWrapperCallbacks.cpp ./src/modioWrapperObjects.cpp -o ./modioWrapperMacOS.ndll -I./include -std=c++11
```

This will generate the `modioWrapperMacOS.ndll`.

# Shell Scripts

`LinuxBuild64bits.sh`, `MacOSBuild.sh` and `VisualBuild32bits.bat` have been added to this repository to automate the building and testing process. You can use and adapt them to your own setup.