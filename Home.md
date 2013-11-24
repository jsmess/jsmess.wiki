Hi! Thanks for your interest in JSMESS!

We recently saw the success of [our beta site demos](http://jsmess.textfiles.com/demos.html) and the [Internet Archive Historical Software Collection](https://archive.org/details/historicalsoftware) launch, and now we're working on a few new things:
* **Updating JSMESS to a more recent version of MESS.**  We launched with a two-year old version of MESS; this will mean better and faster emulation for many systems. _We're coming along nicely with this._
* **Improving sound support.**  This will mean some tweaking of both MESS and emscripten, most likely
* **Improving keyboard, keyboard mapping, and device support.**  This will mean virtual keyboards in some cases, keymap files in others (see [[How to fix keyboard mappings]] if you'd like to help with that), and supporting things like save states, disk swaps, or uploaded disk images.
* **Supporting better "normal" uses.**  Right now, you have to be pretty technically savvy to get a custom system deployed on your own web site; it should be as easy as a YouTube video embed.

You can follow our progress in [our GitHub issues queue](https://github.com/jsmess/jsmess/issues).  We've closed out most of the 0.142-specific issues to focus on the new build.  People are actively working on most of current issues, but we'd love more help.

Drop in to our IRC channel at [#jsmess@irc.efnet.org](irc://irc.efnet.org/jsmess) if you'd like to learn more about upcoming work, or if you're a savvy emulation or JavaScript developer and would like to contribute.

***

## I'd like to build and deploy a JSMESS system myself

Okay!  Right now, you can load up and deploy the same version of JSMESS ("1.0" aka 0.142) we launched on the demo site and the IA HSC.  You'll need to be pretty technically savvy: "git" and "Content-Encoding" shouldn't be alien terms.  (If they are, you might be better linking to the demos on [our beta site](http://jsmess.textfiles.com), or holding out a bit.)

* To get up and running with JSMESS 0.142, follow [[How to build and test JSMESS 0.142]].
* Then, to get your favorite old system compiling, follow [[How to write a new 0.142 makefile]].

Once you have a system compiling, you'll have HTML and a `messloader.js` loader suitable for testing, but not really for deployment.  You'll want to have `messloader.js` use the `.js.gz` version of the JSMESS code, for example, and that means setting your web server up to properly deploy gzipped content.  Feel free to stop by IRC, but 0.142 isn't in a state where you can non-technically roll out your own builds.

***

## Other pages:
* 0.142-specific
  * [[Development Areas]]
  * [Git Branch Info](wiki/git-care-and-feeding)
  * [Creating an HTML template](wiki/template-guide)
  * [[Extracting dependencies in 0.142]]
* [Who's who](wiki/Who's-who)