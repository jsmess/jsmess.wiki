> _**Hey, this page is super deprecated, now.  Please don't follow it.  See [[How to build and test JSMESS 0.142]] instead.**_

***

So, you want to build JSMESS? First, make sure you check out the [Prerequisites and Dependencies](Prerequisites-and-Dependencies) page.

Build Variables
---------------
You can pass the following variables along to ``make``:
* `SYSTEM`: Specifies the system you want to build. Check out the files in `make/systems` for the standardized system names.
* `NATIVE_DEBUG`: Set this to `1` to build the given system natively (for your computer) rather than for the web browser. Useful for debugging new systems!

Build Target
------------
The build target specifies which system is built. The following are the available build targets:

* Nothing: Builds the emulator for the system specified with the `SYSTEM` variable (e.g. `make SYSTEM=colecovision`).
* ``buildtools``: MESS uses a number of tools during the compilation process. This target builds these tools natively so they can be used during a JSMESS build.
* ``clean``: Cleans the installation directory.

Precautions
-----------
JSMESS will probably have issues building if there are spaces in the directory path to the JSMESS sources, or to any template/game/bios/etc.