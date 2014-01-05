# CCE MC-1000

Tried using the MC-1000 emulation — http://jsmess.textfiles.com/messloader.html?module=mc1000&scale=2 — on the notebooks I have at home:

* MacBook Pro 13" — Mac OS X 10.9.1 — Safari 7.0.1
* Dell Vostro notebook — Windows 7 — Chrome 31.0.1650.63 m — ABNT-2 Brazilian keyboard (like this: http://img519.imageshack.us/img519/8261/teclado.jpg).

And in both I had keyboard mapping issues.

MC-1000's keyboard is this: ![http://www.ricbit.com/mundobizarro/brmc1000.1.png](http://www.ricbit.com/mundobizarro/brmc1000.1.png)
(Note, there's one mistake in this image. `SHIFT`+`S` gives "STEP", not "STOP".)

Some mappings (as defined in the MESS MC-1000 device source code) didn't work at all:

<table>
  <tr>
    <th>PC → MC-1000 key mapping</th>
    <th>Result in MacBook</th>
    <th>Keycode in MacBook</th>
    <th>Result in Vostro/ABNT-2</th>
    <th>Keycode in Vostro/ABNT-2</th>
  </tr>
  <tr>
    <td><tt>- _</tt> → <tt>- =</tt></td>
    <td>Nothing</td>
    <td>189</td>
    <td>Nothing</td>
    <td>189</td>
  </tr>
  <tr>
    <td><tt>= +</tt> → <tt>@</tt></td>
    <td>Nothing</td>
    <td>187</td>
    <td>Nothing</td>
    <td>187</td>
  </tr>
  <tr>
    <td><tt>[ {</tt> → <tt>↑</tt></td>
    <td>Nothing</td>
    <td>219</td>
    <td>Nothing</td>
    <td>221</td>
  </tr>
  <tr>
    <td><tt>; :</tt> → <tt>; +</tt></td>
    <td>Nothing</td>
    <td>186</td>
    <td><tt>/ ?</tt></td>
    <td>191</td>
  </tr>
  <tr>
    <td><tt>' "</tt> → <tt>: *</tt></td>
    <td>Nothing</td>
    <td>222</td>
    <td><tt>: *</tt> (OK!)</td>
    <td>192</td>
  </tr>
  <tr>
    <td><tt>/ ?</tt> → <tt>/ ?</tt></td>
    <td><tt>/ ?</tt> (OK!)</td>
    <td>191</td>
    <td>Nothing</td>
    <td>193</td>
  </tr>
</table>

Some mappings worked in unexpected locations:

<table>
  <tr>
    <th>PC key</th>
    <th>Result in MacBook</th>
    <th>Keycode in MacBook</th>
    <th>Result in Vostro/ABNT-2</th>
    <th>Keycode in Vostro/ABNT-2</th>
  </tr>
  <tr>
    <td><tt>Insert</tt></td>
    <td>N/A</td>
    <td>N/A</td>
    <td><tt>- =</tt></td>
    <td>45</td>
  </tr>
  <tr>
    <td><tt>Command ⌘</tt></td>
    <td><tt>↑</tt></td>
    <td>91</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><tt>Windows</tt></td>
    <td>N/A</td>
    <td>N/A</td>
    <td><tt>↑</tt></td>
    <td>91</td>
  </tr>
  <tr>
    <td><tt>` ~</tt></td>
    <td><tt>: *</tt></td>
    <td>192</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
</table>

------

Additional info on MC-1000 keyboard and its emulation in MESS:
* MC-1000 has no lowercase characters. So the combinations `SHIFT`+letter were used to fast-type some of the BASIC commands.
* `RETURN` = Enter/Return. `RUBOUT` = Backspace. `SHIFT`+`RESET` resets the MC-1000 (not currently implemented in the emulation) (`RESET` alone does nothing).
* `↑` is an ordinary character, and it is used in BASIC as the exponentiation operator. It was used in an old version of ASCII where today we have the `^` caracter.
* The emulation has a menu "Keyboard Mode" with two options: "Emulated" and "Natural". In "Emulated" mode we have a one-to-one mapping between PC and MC-1000 keys. `=` is used for `@`, `[` is used for `↑`, `SHIFT`+`2` gives `"`, `SHIFT`+`;` gives `+`. In "Natural" mode, you type observing the PC keyboard labels, and that is translated to the corresponding key combinations in MC-1000 keyboard. You type `SHIFT`+`2` to get `@` (it is translated to a MC-1000 `@` key press without `SHIFT`), you type `=` to get `=` (it is translated to a MC-1000 `-` key press with `SHIFT`) and so on.

------

> ensjo: "natural" mode is good for ordinary typing. the "emulated" may be required for some programs, where the position of the keys is meaningful.
> 
> vito: so it sounds like natural mode, maybe an on-screen button for SHIFT+RESET, and either on-screen buttons or defining the special BASIC shortcuts and showing an illustration for them, would be a reasonable way to go
> 
> ensjo: it seems so. but if one uses a tablet or similar device without keyboard, the "emulated" mode, showing a full (touchable) image of the original keyboard, seems fitter.
