JSMESS/JSMAME runs very well.... as long as you have a ridiculously fast system and the emulation is ridiculously fast as well (hundreds of percentage points faster than the original system).

It's a lot better than it used to be; the Colecovision emulation in JSMESS ran at 14% when it first got working - now it generally hits 100% on almost any system. But if the emulation is just a few times faster than the original, the chances of the JSMESS version being just a little too slow is pretty high.

This is an attempt to begin to understand where speed can be gained. Since JSMESS is an emscripten-compiled version of a program, there are some possibilities of gaps and missed opportunities that could be improved.

* **JSMESS runs in a single core.** It's not likely to be changed, between the way Javascript and most browsers work. So unless something changes externally, JSMESS is only as fast as one core of a machine.