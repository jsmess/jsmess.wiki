To add a new system to the JSMESS makefile, do the following:
* Create a new sub-makefile for the system with the filename ``./make/systemname.mak``. Add any system-specific Makefile variables to this file (e.g. if your system needs a BIOS file, set the BIOS makefile variable in this file to some standardized filename). If your system needs nothing special, make it a blank file.
* Create a template for the system in ``./templates/systemname``. [Check out this guide for information on how to make a template](template-guide).
* Make a target for the system in the main JSMESS Makefile. It should be as easy as ``systemname: $(OBJ_DIR)/$(HTML_OUTPUT)``
* Create a SUBTARGET Makefile and driver list for MESS in ``./mess/src/mess`` with the name ``systemname.mak`` and ``systemname.lst``. Check out the existing ColecoVision files for more information.

That should be it! Getting it to work, on the other hand...