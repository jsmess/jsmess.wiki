This page document's JSMESS's status. What works? What doesn't? That kind of thing.

System Status
-------------
<table>
  <tr>
    <th>System</th>
    <th>Status</th>
    <th>Latest Demo</th>
    <th>Comments</th>
  </tr>
  <tr>
    <td>Atari 800</td>
    <td>Compiles</td>
    <td><a href="http://nintendud.net/jsmess/a800/">Link</a></td>
    <td>Does not run. Also, apparently two of the required BIOS files do not have a good dump available.</td>
  </tr>
  <tr>
    <td>Apple 2C</td>
    <td>Makefile exists</td>
    <td>N/A</td>
    <td>Compilation difficulties. <a href="https://github.com/jsmess/jsmess/commit/15a7ebf29987c48ef7fe1441d8fc23b43c38c173">See this commit message for details.</a></td>
  </tr>
  <tr>
    <td>Atari 2600</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/atari2600/">Link</a></td>
    <td>Runs at about 5-10% speed.</td>
  </tr>
  <tr>
    <td>Commodore 64</td>
    <td>Compiles</td>
    <td>N/A</td>
    <td>Does not run properly.</td>
  </tr>
  <tr>
    <td>Channel F</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/channelf/">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>Colecovision</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/coleco/">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>IBM5150</td>
    <td>Compiles; doesn't work</td>
    <td><a href="http://nintendud.net/jsmess/ibm5150/">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>Odyssey 2</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/odyssey2/">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>Commodore PET 2001</td>
    <td>Does not work; displays array of green @ symbols</td>
    <td><a href="http://nintendud.net/jsmess/pet2001/">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>TI-99/4</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/ti99_4/household_budget_management">Link</a></td>
    <td></td>
  </tr>
  <tr>
    <td>TRS80</td>
    <td>Works</td>
    <td><a href="http://nintendud.net/jsmess/trs80l2">Link</a></td>
    <td>I couldn't find many things that worked in it (MESS issue). :(</td>
  </tr>
</table>

Emscripten Usage
----------------
[Due to an Emscripten bug](https://github.com/kripken/emscripten/issues/596), we are not using Emscripten's relooper algorithm yet. Once this works, it should provide us with a nice speedboost.