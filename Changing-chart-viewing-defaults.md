The way a Krona chart appears each time it is loaded can be changed by passing HTML GET variables when linking to a chart.

The following variables are currently supported:

* collapse=&lt;true | false&gt;
    * Collapse redundant wedges.
    * Default: true
* color=&lt;true | false&gt;
    * Use a custom color scheme if one is defined in the chart.
    * Default: false
* key=&lt;true | false&gt;
    * Show the key to small wedges in the lower right.
    * Default: true

Example:

* [http://krona.sourceforge.net/examples/phymmbl.krona.html?collapse=false&color=true&key=false](http://krona.sourceforge.net/examples/phymmbl.krona.html?collapse=false&color=true&key=false)
