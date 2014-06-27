**THIS IS NOW HEAVILY DEPRECATED. THE USE OF AUTOMATED SCRIPTS MEANS THAT MANY OF THESE "HAND TWEAKS" WILL NO LONGER WORK. (FOR EXAMPLE, LAYOUT IS NOW MAME_LAYOUT and MESS_LAYOUT.) SEE HOW THE CURRENT SCRIPTS GENERATE FILES FOR BETTER HINTS.**

Before you start, you need a full build of MESS that matches our JSMESS version: see [[Building MESS 0.142]].

First, open up `helpers/startmake.sh` and give it the path and filename to your full build of MESS.  It will need this to pull out command-line arguments.  All the other paths should be correct if you run it from within `helpers`.

Say you want to build the Atari 400, with a MESS system name of `a400`.  Put whatever BIOS files that system needs into `bios/a400.zip`.  Then, change directories into `helpers` and run:

    ./startmake.sh a400

It will show its status while it churns:

    Creating the a400 makefiles.
    a400 is part of atari400, along with:
     a400
     a400pal
     a800
     a800pal
     a1200xl
     a600xl
     a800xl
     a800xlp
     a65xe
     a65xea
     a130xe
     a800xe
     xegs
     a5200
    (building any of those should be very fast now)
    Blowing out ../make/systems/a400.mak...
    Creating the ../mess/src/mess/atari400.lst file.
    Creating the ../mess/src/mess/atari400.mak file.
    1 dependencies...
    Resolving 113 references...
    13 dependencies...
    Resolving 713 references...
    18 dependencies...
    Resolving 705 references...
    22 dependencies...
    Resolving 1073 references...
    30 dependencies...
    Resolving 1115 references...
    30 dependencies...
    
    You should check cpulist.txt for CPUS += lines for:
    m6502
    
    
    You may need to edit ../mess/src/mess/atari400.mak
    to add 'CPUS +=' lines, or to set up layout files.
    See the JSMESS wiki for more instructions.

Now, it's important to know that MESS bundles lots of similar systems into single sets of code.  So the `a400` system is actually part of the `atari400` code, along with those 13 other systems.  You'll get a JSMESS-specific makefile for the `a400`, but a shared MESS `atari400` makefile.  You'll compile that shared file once, and then building the other 13 systems will be nearly instantaneous.

Those makefiles it created for you are:
* `make/systems/a400.mak`: the system-specific JSMESS makefile, specifying cart/disk parameters, screen size, etc.
* `mess/src/mess/atari400.lst`: the shared list of MESS systems the code also supports (14 total in this case)
* `mess/src/mess/atari400.mak`: the shared MESS makefile for those 14 systems

That last one, `atari400.mak` is the only one you should need to tweak.

It also told you to "check `cpulist.txt`" for `CPUS +=` lines.  Search `helpers/cpulist.txt` and you'll find:

    # CPUS +=M6502        # Mostek 6502 and its many derivatives

Open up `mess/src/mess/atari400.mak` and add it under the `# CPUS +=` section.  (Don't forget to uncomment any lines you add.)

Now, try compiling it, native first:

    cd ..
    make SYSTEM=a400 NATIVE_DEBUG=1

In theory, it'll work, and create `mess/messa40064` which you can run and test.

Then, build the JS version:

    make SYSTEM=a400

That will put files in `build/atari400/a400`, which you can test per the instructions at the end of [[How to build and test JSMESS]].

If you then go back into helpers and run e.g. `./startmake.sh xegs` it will complete almost instantly, noting that `atari400.mak` already exists.

And then if you go back into the root jsmess directory and do `make SYSTEM=xegs NATIVE_DEBUG=1` it will also complete also instantly, as will `make SYSTEM=xegs` to build the JS version.

## Hey, something broke

Six obvious things can break.

### Cannot enlarge memory arrays in asm.js

This is the amount of memory the _original MESS code_ needs to run, not how much memory the emulated system uses or has. On some systems, it's more than the 16MB default. This number goes in `make/system/systemname.mak`, as one of the `EMCC_FLAGS`, and it needs to be a power of two, e.g.

    EMCC_FLAGS += -s TOTAL_MEMORY=33554432

for 32MB.  Cheat sheet: 64MB is 67108864, 128MB is 134217728, 256MB is 315621376.  Don't just blindly increase the number to 256MB! Increase it incrementally, as it affects the memory requirements of the JS, which means it affects who can actually load that page.

### I get compilation errors that mention the relooper, or compiler.js

This generally means the emscripten compiler ran out of memory. MESS is big!

If the error is like, `RangeError: Maximum call stack size exceeded`, NodeJS itself could be out of memory. You can increase that by editing your `~/.emscripten` file, and changing `NODE_JS` to something like:

    NODE_JS = [os.path.expanduser(os.getenv('NODE') or '/usr/bin/node'), '--stack_size=24576', '--max-old-space-size=4096']

If your NodeJS install is a recent version, you don't need to recompile it or anything; that will just work.

If the error mentions `Pointer_stringify` or `Assertion failed: OutputBuffer + Indenter` or otherwise talks about the relooper or `compiler.js`, try increasing how much space the relooper has to work with, with `RELOOPER_BUFFER_SIZE`. This number goes in `make/system/systemname.mak`, as one of the `EMCC_FLAGS`. It does **not** have to be a power of two.

    EMCC_FLAGS += -s RELOOPER_BUFFER_SIZE=33554432

for 32MB.  Cheat sheet: 64MB is 67108864, 96MB is 100663296, 128MB is 134217728, 256MB is 315621376.  Don't just blindly increase the number!  Increase it incrementally, as it affects the memory requirements of the compilation.

### My NATIVE_DEBUG=1 build didn't build

It probably did, the JSMESS makefile just fails out at the end for some reason the first time through, and then barfs a couple JS compilation commands out.  You should have a `mess/messsystem64` file, e.g. messa40064, or messcat64, etc.

### Layout files

If you crash out, complaining about `something.lh`: `.lh` files are layout files.  They're included via makefile dependencies.  Search `mess/src/mess/mess.mak` for `something.lh` and you'll find:

    $(MESS_DRIVERS)/something.o:         $(MESS_LAYOUT)/something.lh

Add that in, just as it is, above your `DRVLIBS` stack, and recompile.

### Missing a build tool

If you crash out with an error like,

    make[1]: *** No rule to make target 'jsmess/mess/obj/sdl/nativemame64/build/m68kmake',
    needed by 'obj/sdl/messcat/emu/cpu/m68000/m68kops.c'.  Stop.

it's because JSMESS' makefiles are a little broken.

Whatever system you're compiling needs a special program to help it along, and JSMESS isn't compiling that when it's supposed to, so you have to do it by hand.  Something like:

    clang -o mess/obj/sdl/nativemame64/build/m68kmake mess/src/emu/cpu/m68000/m68kmake.c

The first parameter is the destination (the "target") in the error, the second parameter is the source file; you'll have to look in the directory specified in the "needed by" part of the message to figure out what it is.

### I did what you said but it's throwing the same error

Having trouble with it failing at the same spot, or not recompiling at all?  Clean out your make attempt:

    make clean; rm -rf mess/obj/sdl/messa40064/

Make sure the last part of that path is appropriate for whatever the platform is you're building.  I actually do this between every build attempt.