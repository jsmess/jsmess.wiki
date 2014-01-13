Hi! Thanks for your interest in JSMESS!

We recently saw the success of [our beta site demos](http://jsmess.textfiles.com/demos.html) and the [Internet Archive Historical Software Collection](https://archive.org/details/historicalsoftware) launch, and now we're working on a few new things:
* **Improving sound support.**  Sound works now, for some definition of "works," and will continue to improve.
* **Improving keyboard, keyboard mapping, and device support.**  Joysticks sometimes work!  We're also working on improving keymaps (see [[How to fix keyboard mappings]] if you'd like to help with that), and supporting things like save states, disk swaps, or uploaded disk images.
* **Supporting better "normal" uses.**  Right now, you have to be pretty technically savvy to get a custom system deployed on your own web site; it should be as easy as a YouTube video embed.

You can follow our progress in [our GitHub issues queue](https://github.com/jsmess/jsmess/issues).

Drop in to our IRC channel at [#jsmess@irc.efnet.org](irc://irc.efnet.org/jsmess) if you'd like to learn more about upcoming work, or if you're a savvy emulation or JavaScript developer and would like to contribute.

***

## I'd like to build and deploy a JSMESS system myself

Okay!  JSMESS now tracks the latest versions of MESS, starting with 0.151.  You'll need to be pretty technically savvy: "git" and "Content-Encoding" shouldn't be alien terms.  (If they are, you might be better linking to the demos on [our beta site](http://jsmess.textfiles.com), or holding out a bit.)

* To get up and running with JSMESS 0.151+, follow [[How to build and test JSMESS 0.151]].

Once you have a system compiling, you'll have HTML and a `messloader.js` loader suitable for testing, but not really for deployment.  You'll want to have `messloader.js` use the `.js.gz` version of the JSMESS code, for example, and that means setting your web server up to properly deploy gzipped content.  Feel free to stop by IRC, but 0.151 isn't in a state where you can non-technically roll out your own builds.

***

## Other pages:
* [Who's who](wiki/Who's-who)