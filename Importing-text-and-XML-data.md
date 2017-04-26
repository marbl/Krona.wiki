NOTE: For script usage information, any script can be run without parameters.

# Text
* Use <code>ktImportText</code> to create a chart based on a text file that lists values and wedge hierarchies to add them to.  Each line should be an optional quantity (use <code>-q</code> if quantities are omitted) followed by  list of wedges to contribute to (starting from the highest level), separated by tabs.  If a hierarchy has more than one listing, the quantities will be added.
* [[Example text file | http://krona.sourceforge.net/examples/text.txt]]
* [[Example Krona chart | http://krona.sourceforge.net/examples/text.krona.html]]

# XML
* Further control over the chart can be gained by importing an XML file with <code>ktImportXML</code>.  This allows custom information about each node (wedge), including links, to be shown when the node is selected.  It also allows customized coloring of the chart.
* [[Krona 1.1 XML Specification | Krona 1.1 XML Specification]]
* [[Krona 2.0 XML Specification | Krona 2.0 XML Specification]]
* [[Example xml file | http://krona.sourceforge.net/examples/xml.txt]]
* [[Example Krona chart | http://krona.sourceforge.net/examples/xml.krona.html]]
