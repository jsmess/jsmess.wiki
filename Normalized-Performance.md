It's hard to accurately track performance of JSMESS because
* MESS performance changes
* Browser performance changes
* Emscripten performance changes
* etc.

So, we use other JS tests to provide a normalization.

You will need to run the [Kraken benchmark](http://krakenbenchmark.mozilla.org/), the [SunSpider benchmark](http://www.webkit.org/perf/sunspider/sunspider.html) and the [Octane benchmark](https://developers.google.com/octane/) first, in the same browser you will run the JSMESS tests.  Run each one, one at a time, don't load up a bunch of background tabs and come back later.  They need to be foreground tabs, with nothing else going on on your machine, for the most accurate results.

For the JSMESS tests, run the following: TBD

Copy and paste the empty row in this table to add your results.

<table>
<thead>
<tr>
<td>Name</td><td>Platform</td><td>Browser</td><td>Kraken 1.1</td><td>SunSpider 1.0.2</td><td>Octane 2.0</td><td>0.142 Smurfs</td><td>0.151 Smurfs</td>
</tr>
</thead>
<tbody>

<tr> <td>Vitorio</td> <td>Mac OS X 10.8.5</td> <td>Chrome 30.0.1599.101</td> <td>1469.8ms +/- 1.7%</td> <td>157.2ms +/- 0.7%</td> <td>20169</td> <td>~100%</td> <td>~50%</td> </tr>


<!-- Copy and paste this empty row for yours

<tr> <td>YOUR NAME</td> <td>PLATFORM</td> <td>BROWSER</td> <td>KRAKEN</td> <td>SUNSPIDER</td> <td>OCTANE</td> <td>0.142 SMURFS</td> <td>0.151 SMURFS</td> </tr>

End of the empty row -->
</tbody>
</table>