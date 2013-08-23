[[Adding a New System]] doesn't really tell you much, except that a new system needs three files:
* `make/systems/systemname.mak`
* `mess/src/mess/systemname.lst`
* `mess/src/mess/systemname.mak`

The first one has your MESS commandline in it, at the very least.  To figure this out, run the platform you want to build a makefile for in a full version of MESS.  This means you need one or more zip files with the BIOS/ROMs, and at least one game disk/ROM.  Whatever GUI you're using, or if you're doing it on the commandline, it's passing MESS some command-line parameters.  Write those down, put them in that file, along with the BIOS filename or names.  See the other files in that directory for examples.

The second one has the list of systems that the makefile will support.  Usually, this will be just one name, whatever MESS calls the system (e.g. `a800` for the Atari 800).  Some MESS code supports more than one system in the same file if they're similar, like the `a800` actually also supports the `a5200`.  Let's do just one name for now.  (See the other files in that directory for examples.)

The third one is the hard part. This is the list of the files and dependencies that MESS needs to build that system.  Figuring this out is currently trial-and-error: you find and read the source code file (`atari.c` or whatever) for the system to find the dependencies it talks about, you root around in `mess/src/mess/mess.mak` to find the `CPU` and `DRVLIBS` and bits that support those dependencies, and then you build it and see what breaks.  (See the other files in that directory for examples.)

For example:
> so I popped open cat.c (in my case) and looked at all the #include statements which tend to refer emulated hardware systems that that code needs to include for it to work

> compiling the native version would complain about other dependencies being missing

> sometimes those things wouldn't have their own files, and were part of a larger file, like M680x0 or something, for M68000

> and then once the native version started up without complaints, I started on the JS version

You'll want to follow the build process from [[How to build and test JSMESS]] for each system you want to try: build the native version first, and when it works, then build the JavaScript version.

There are hints that there may be an easier method: http://www.ionpool.net/arcade/mame/tiny_compile.html

Jason Scott took that and wrote up [[Crazy Makefiles I Have known]] which goes into detail about some of his helper scripts which may assist in this process, and his experience using them.

Good luck!