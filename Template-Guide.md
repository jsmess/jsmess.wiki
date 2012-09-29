At the moment, we have support for a single template for each system. To create a new template for a new system, follow the guide below.

1. Make a directory in ``./templates`` with the name of the system. This should match its Makefile target. Place all of your template's files into this folder.
2. Make an HTML file called ``index.html``. Have it reference a JavaScript file called ``messloader.js`` that handles interfacing with MESS.
3. Inside ``messloader.js``, the following substrings will be replaced at compile time:
   * ``MESS_SRC``: This will be replaced with the JavaScript file that contains MESS and the embedded game.
   * ``GAME_NAME``: This will be replaced with the name of the game.
   * ``GAME_FILE``: This will be replaced with the filename of the game.

If you need any more variables for your template, let someone know (or add them to the makefile! :) ).