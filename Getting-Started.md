Instead of building the wrapper yourself, you can download precompiled binares on the [releases tab](https://github.com/Turupawn/modioHaxe/releases/). Once you have done that, follow this steps:
1. Place the corresponing `.dll`, `.so` or `.dylib` next to your executable. They are located in the `Libs/` directory.
2. Again, place the corresponding `.ndll` next to your executable. They are located in the `NDLLs/` directory.
3. Import the `ModioWrapper.hx` file it in your Haxe project.

Once this is done, you can call all the static functions under the `ModioWrapper` class. See the [Main.hx](https://github.com/Turupawn/modioHaxe/blob/master/src/Main.hx) example for details and the [wiki](https://github.com/Turupawn/modioHaxe/wiki) for the list of implemented functions so far.

## OpenFL

In case you are using OpenFL, take a look at the OpenFL [installation tutorial](https://github.com/Turupawn/modioOpenFLExample#openfl-integration) and [examples](https://github.com/Turupawn/modioOpenFLExample/tree/master/Source).