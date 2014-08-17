JSMESS/JSMAME runs very well.... as long as you have a ridiculously fast system and the emulation is ridiculously fast as well (hundreds of percentage points faster than the original system).

It's a lot better than it used to be; the Colecovision emulation in JSMESS ran at 14% when it first got working - now it generally hits 100% on almost any system. But if the emulation is just a few times faster than the original, the chances of the JSMESS version being just a little too slow is pretty high.

This is an attempt to begin to understand where speed can be gained. Since JSMESS is an emscripten-compiled version of a program, there are some possibilities of gaps and missed opportunities that could be improved.

* **JSMESS runs in a single core.** It's not likely to be changed, between the way Javascript and most browsers work. So unless something changes externally, JSMESS is only as fast as one core of a machine.
  * MESS/MAME has a basic multithreading option, [disabled by default](http://mamedev.emulab.it/haze/2013/10/05/mame-and-mt-multithread-public-service-announcement/).  If it was made more robust, it could be the basis for having the main JSMESS emulation done in a Web Worker, with the final blit handled separately.
  * Web Workers might also be a solution for efficiently running multiple instances of JSMESS on a single page/site.

* **JSMESS has some really really huge switch statements in it.** There's possible speed to be gained by dealing with the massive switch inside the JSMESS program. A programmer has come forward to look into a solution where this switch statement could be modified to run faster in browsers>
  * [Issue #74](https://github.com/jsmess/jsmess/issues/74) is an example of one solution for a different project; perhaps those learnings could apply to JSMESS.

* **JSMESS spends a lot of time in usleep().** This is in reflection to synchronizing frame drawing while letting the Browser breathe. (A better explanation of this is forthcoming.) Coming up with a method for using this downtime more efficiently will cause notable increase in speed.

* **WebGL and audio optimizations may improve performance.**
  * [Issue #45](https://github.com/jsmess/jsmess/issues/45) details the differences between MESS' native audio formats and Web Audio's.  Changing MESS may or may not improve Web Audio performance, but we won't know until someone digs into it and/or tries it.
  * [Issue #73](https://github.com/jsmess/jsmess/issues/73) is the same, for WebGL rendering v. the 2D canvas rendering currently used.

More to be added.