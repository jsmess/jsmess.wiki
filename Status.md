This page document's JSMESS's status. What works? What doesn't? That kind of thing.

System Status
-------------
This table should be a good indication of JSMESS's status. The "MESS Status" column specifies how well the system operates in MESS natively (not in the browser) on the version of MESS we are currently using for JSMESS.

Test results are from nintendud's computer, which is a 4 core Core i7-2600K clocked at 3.4GHz running Windows 8. It is likely that your performance will be constrained by your computer's clock speed, as JavaScript is single threaded.

If you know of a recent web browser for Windows that uses Webkit's JavaScript engine, JavaScriptCore, please let me know! Safari for Windows was discontinued. :-(

<table>
  <tr>
    <th>System</th>
    <th>MESS Status</th>
    <th>JSMESS Status</th>
    <th colspan="4">Performance in Various Browsers</th>
    <th>Demo</th>
    <th>Comments</th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th>Chrome</th>
    <th>IE10</th>
    <th>Firefox</th>
    <th>Opera</th>
    <th></th>
    <th></th>
  </tr>
  <tr>
      <td>Amstrad CPC464</td>
      <td>(canonical: OK)</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Apple 2C</td>
    <td>Works</td>
    <td>Makefile exists</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>N/A</td>
    <td>Compilation difficulties. <a href="https://github.com/jsmess/jsmess/commit/15a7ebf29987c48ef7fe1441d8fc23b43c38c173">See this commit message for details.</a></td>
  </tr>
  <tr>
    <td>Atari 2600</td>
    <td>Works</td>
    <td>Works</td>
    <td>25%</td>
    <td>15%</td>
    <td>7%</td>
    <td>17%</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/atari2600/">Link</a></td>
    <td>Sound only in Firefox, which may explain its slowness.</td>
  </tr>
  <tr>
    <td>Atari 800</td>
    <td>Some games work; sound works...</td>
    <td>Compiles, fails at runtime: Division by 0</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-22/a800/">Link</a></td>
    <td>Apparently two of the required BIOS files do not have a good dump available. Also, going into the "Input Options (this system)" menu options crashes the emulator natively...</td>
  </tr>
  <tr>
    <td>BBC Micro Model B</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Channel F</td>
    <td>Works</td>
    <td>Works</td>
    <td>85%</td>
    <td>100%</td>
    <td>80%</td>
    <td>N/A</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/channelf/">Link</a></td>
    <td>Opera claims that some array member called as a function is not a function, so it does not run the emulator. Sound only works in Firefox.</td>
  </tr>
  <tr>
    <td>Colecovision</td>
    <td>Works</td>
    <td>Works</td>
    <td>65%</td>
    <td>100%</td>
    <td>70%</td>
    <td>50%</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/colecovision/">Link</a></td>
    <td>Sound only works in Firefox.</td>
  </tr>
  <tr>
    <td>Radio Shack Color Computer</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Commodore 64</td>
    <td>Appears to work properly</td>
    <td>Compiles</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>N/A</td>
    <td>Does not run properly.</td>
  </tr>
  <tr>
    <td>Game Boy</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Genesis</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Homebrew Z80 Computer</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Intellivision</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>KIM-1</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Macintosh Plus</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Odyssey 2</td>
    <td>Works</td>
    <td>Works</td>
    <td>??</td>
    <td>??</td>
    <td>??</td>
    <td>??</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/odyssey2/">Link</a></td>
    <td>Can't determine % since it captures the keyboard; IE appears to be 100% again, others 80% or less. Sound only in Firefox.</td>
  </tr>
  <tr>
    <td>Osborne-1</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>Tandy 1000hx</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>ZX-80</td>
    <td>(canonical: OK)</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Not yet started.</td>
  </tr>
  <tr>
    <td>IBM5150</td>
    <td>Appears to work</td>
    <td>Compiles; doesn't work</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td><a href="http://nintendud.net/jsmess/ibm5150/">Link</a></td>
    <td></td>
  </tr>

  <tr>
    <td>Commodore PET 2001</td>
    <td>Appears to work; no sound.</td>
    <td>Does not work</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/pet2001/">Link</a></td>
    <td>In JSMESS, the emulator displays an array of green @ symbols</td>
  </tr>
  <tr>
    <td>TI-99/4</td>
    <td>Works</td>
    <td>Works</td>
    <td>??</td>
    <td>??</td>
    <td>??</td>
    <td>??</td>
    <td><a href="http://nintendud.net/jsmess/2013-01-19/ti99_4">Link</a></td>
    <td>Captures keyboard, can't get %; sound only works in Firefox. IE10 appears to be 100%.</td>
  </tr>
  <tr>
    <td>TRS80</td>
    <td>Works</td>
    <td>Works</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td><a href="http://nintendud.net/jsmess/trs80l2">Link</a></td>
    <td>I couldn't find many things that worked in it (MESS floppy drive emulation issue). :(</td>
  </tr>
</table>