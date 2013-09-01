Say you want a makefile for the Tandy Color Computer, with a system name of `coco`.

[[Adding a New System]] doesn't really tell you much, except that a new system needs three files:
* `make/systems/coco.mak`
* `mess/src/mess/coco.lst`
* `mess/src/mess/coco.mak`

The first one has your MESS commandline in it, at the very least.  To figure this out, run the platform you want to build a makefile for in a full version of MESS.  This means you need one or more zip files with the BIOS/ROMs, and at least one game disk/ROM.  Whatever GUI you're using, or if you're doing it on the commandline, it's passing MESS some command-line parameters.  Write those down, put them in that file, along with the BIOS filename or names.  See the other files in that directory for examples.

The second one has the list of systems that the makefile will support.  Usually, this will be just one name, whatever MESS calls the system (e.g. `a800` for the Atari 800).  Some MESS code supports more than one system in the same file if they're similar, like the `a800` actually also supports the `a5200`.  Let's do just one name for now.  (See the other files in that directory for examples.)

The third one used to be hard, but it's gotten a lot easier recently.  Copy `mess/src/mess/template.mak` to `mess/src/mess/coco.mak`.  That's your blank makefile template.

Change directories into `helpers` and run:

    ./fulldeps.sh coco

It will show its status while it churns:

    1 dependencies...
    Resolving 180 references...
    24 dependencies...
    Resolving 1467 references...
    46 dependencies...
    Resolving 1690 references...
    51 dependencies...
    Resolving 1840 references...
    51 dependencies...

And then it will give you its best guess of what to include in your makefile:

    $(EMUOBJ)/cpu/hd6309/6309dasm.o
    $(EMUOBJ)/cpu/hd6309/hd6309.o
    $(EMUOBJ)/cpu/m6809/6809dasm.o
    $(EMUOBJ)/cpu/m6809/m6809.o
    $(EMUOBJ)/machine/6821pia.o
    $(EMUOBJ)/machine/msm6242.o
    $(EMUOBJ)/machine/ram.o
    $(EMUOBJ)/machine/wd17xx.o
    $(EMUOBJ)/sound/ay8910.o
    $(EMUOBJ)/sound/dac.o
    $(EMUOBJ)/sound/wave.o
    $(OBJ)/lib/formats/ap_dsk35.o
    $(OBJ)/lib/formats/basicdsk.o
    $(OBJ)/lib/formats/cassimg.o
    $(OBJ)/lib/formats/coco_cas.o
    $(OBJ)/lib/formats/coco_dsk.o
    $(OBJ)/lib/formats/cqm_dsk.o
    $(OBJ)/lib/formats/d88_dsk.o
    $(OBJ)/lib/formats/dsk_dsk.o
    $(OBJ)/lib/formats/fdi_dsk.o
    $(OBJ)/lib/formats/flopimg.o
    $(OBJ)/lib/formats/imageutl.o
    $(OBJ)/lib/formats/imd_dsk.o
    $(OBJ)/lib/formats/ioprocs.o
    $(OBJ)/lib/formats/td0_dsk.o
    $(OBJ)/lib/formats/wavfile.o
    $(MESS_DEVICES)/appldriv.o
    $(MESS_DEVICES)/coco_232.o
    $(MESS_DEVICES)/coco_fdc.o
    $(MESS_DEVICES)/coco_pak.o
    $(MESS_DEVICES)/coco_vhd.o
    $(MESS_DEVICES)/cococart.o
    $(MESS_DEVICES)/orch90.o
    $(MESS_DEVICES)/sonydriv.o
    $(MESS_DRIVERS)/coco.o
    $(MESS_FORMATS)/cocopak.o
    $(MESS_MACHINE)/6551.o
    $(MESS_MACHINE)/6883sam.o
    $(MESS_MACHINE)/coco.o
    $(MESS_MACHINE)/ds1315.o
    $(MESS_MACHINE)/serial.o
    $(MESS_VIDEO)/coco.o
    $(MESS_VIDEO)/coco3.o
    $(MESS_VIDEO)/coco6847.o

Put all of that in your DRVLIBS section, following the format `DRVLIBS +=` and then whatever that path was, one for each line.

Now, the CPU and sound systems require makefile variables to trigger everything they need. See the `$(EMUOBJ)/cpu` paths? Search `helpers/cpulist.txt` for those two chips and you'll find you need to add:

    CPUS += HD6309
    CPUS += M6809

See the `$(EMUOBJ)/sound` paths? Search `helpers/soundlist.txt` and you'll find matches:

    SOUNDS += AY8910

That's it, try compiling it, native first:

    make SYSTEM=coco NATIVE_DEBUG=1

It'll crash out, complaining about `coco3.lh`. `.lh` files are layout files. They're included via makefile dependencies. Search `mess/src/mess/mess.mak` for `coco3.lh` and you'll find:

    $(MESS_DRIVERS)/coco.o:         $(MESS_LAYOUT)/coco3.lh

Add that in, just as it is, above your DRVLIBS stack, and recompile.

Having trouble with it failing at the same spot, or not recompiling at all? Clean out your make attempt:

    make clean; rm -rf mess/obj/sdl/messcoco64/

Make sure the last part of that path is appropriate for whatever the platform is you're building. I actually do this between every build attempt.

And then, in theory, it'll work and you'll be done.  Follow the directions in [[How to build and test JSMESS]] for the JS compilation testing instructions once your native build works.