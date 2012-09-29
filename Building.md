So, you want to build JSMESS? First, make sure you check out the [Prerequisites and Dependencies](Prerequisites-and-Dependencies) page.

Build Variables
---------------
You can pass the following variables along to ``make``:
* ``GAME``: Specifies the game file to load into the emulator. It will look into
  the ``./games`` folder. Defaults to ``cosmofighter2.zip``.

Build Target
------------
The build target specifies which system is built. The following are the available build targets:

* ``colecovision``: Builds an emulator for ColecoVision. This is the default target.
* ``clean``: Cleans the installation directory.

Precautions
-----------
JSMESS will probably have issues building if there are spaces in the directory path to the JSMESS sources, or to any template/game/bios/etc.

1. Run ``make`` with whatever variables and target you want. Go and take a walk -- this takes a long time.
2. When you get back, you should have a friendly message on screen telling you where to look for the HTML file that launches your game.