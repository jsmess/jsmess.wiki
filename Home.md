## Javascript Mess

Compilation Instructions, such as they are at the moment:

 * Get [Emscripten](https://github.com/kripken/emscripten) and follow the [getting started](https://github.com/kripken/emscripten/wiki/Getting-started) directions.
    * get llvm and clang SVN rev 139974 (per azakai|2)
    * Build llvm+clang with `configure --enable-optimized --disable-assertions` to make a non-debug compiler, otherwise it will take nigh on forever to compile MESS/MAME.
    * Build v8 by doing `scons d8` - using console=readline (or possibly snapshot=on or visibility=default) seems to break emscripten's compilation ability
    * (currently not using spidermonkey at all)
 * Cleanly compile MESS, using the arguments you intend to use for the emscripten version
 * Change the makefile to point to your copy of emscripten:

~~~~
AR=/Users/devesine/Source/personal/jsmess/emscripten/tools/emmaken.py 
CXX=/Users/devesine/Source/personal/jsmess/emscripten/tools/emmakenxx.py 
LD=/Users/devesine/Source/personal/jsmess/emscripten/tools/emmakenxx.py 
CC=/Users/devesine/Source/personal/jsmess/emscripten/tools/emmaken.py
~~~~

 * After you have started compiling MESS and run into an error regarding lli, copy the tools from the clean native compilation into the emscripten directory - for example, `cp ../mess-orig/obj/osdmini/messtiny64/build/* obj/osdmini/messtiny/build/` if you are building with `make TARGET=mess SUBTARGET=tiny`
 * full recompile commands that I'm using: `make clean; find . -name \*.a.bc -o -name \*.o -delete; make clean; make TARGET=mess SUBTARGET=tiny;   cp ../mess-orig/obj/osdmini/messtiny64/build/* obj/osdmini/messtiny/build/; make TARGET=mess SUBTARGET=tiny`