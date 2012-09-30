Want to contribute to JSMESS? Here are some general areas that we would appreciate help with.

Also, be sure to drop into the IRC channel [#jsmess@irc.efnet.org](irc://irc.efnet.org/jsmess) to chat with us!

SDL Support in Emscripten
-------------------------
We currently instruct MESS to use SDL 1.2 to write things to the browser window. Newer versions of MESS use SDL 1.3/2.0. Emscripten currently only supports a subset of these libraries, and apparently these functions are not well tested ([see their ``library_sdl.js`` file](https://github.com/kripken/emscripten/blob/master/src/library_sdl.js)).

It would be great to have someone on board who is interested in porting SDL functions to JavaScript, and getting them pushed into Emscripten.

It would also be cool to get the ``libsdl`` testsuite hooked up to Emscripten in a repository somewhere so we can track its progress / problem areas. :)

Testing Other Platforms
-----------------------
[Add a new system as a target to our Makefile](Adding-a-New-System), and test if it works / doesn't work. Why doesn't it work? Try to address the problem in a way that minimizes changes to the MESS source.