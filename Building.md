In this guide we build the mod.io NDLL needed to add mod.io functionality into Haxe projects. The NDLL acts as a "glue code" between C and Haxe, you write your functions on C and then you can call them on Haxe by using Haxe's [C Foreign Functions Interface](http://old.haxe.org/doc/cpp/ffi). You build the NDLL just like any other shared library on your C++ compiler. Use the corresponding command to build it.

# Prerequisites

1. **Haxe**: make sure you have installed the latest version of [Haxe](https://haxe.org/download/). 
2. **hxcpp**: after installing haxe install `hxcpp` library by typing `haxelib install hxcpp` on your terminal.

# Compiling the NDLL

## Visual Studio on Windows

Tested on *Visual Studio 15 2017*, should work on newer versions too. You will need to install the *Visual Studio C++ Redistributable* beforehand.

Run the following in the `x86 Native Tools Command prompt`:

```bash
ExamplesBuildWindows.bat
```

The ndll is now located at `bin/modioWrapperWindows_x86.ndll`.

## G++ on Linux

```bash
sh LinuxBuild64bits.sh
```

The ndll is now located at `bin/modioWrapperLinux_x64.ndll`.

## Clang on Mac OS

```bash
sh MacOsBuild.sh
```

The ndll is now located at `bin/modioWrapperMacOS.ndll`.