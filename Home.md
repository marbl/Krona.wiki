<table style="width:100%">
 <tr>
  <td>
<img src="http://marbl.github.io/Krona/img/logo.png"/>
  </td>
 </tr>
 <tr>
  <td>
Krona allows hierarchical data to be explored with zoomable pie charts. Krona charts can be created using an <a href="https://sourceforge.net/p/krona/wiki/ExcelTemplate/">Excel template</a> or <a href="https://sourceforge.net/p/krona/wiki/KronaTools/">KronaTools</a>, which includes support for several bioinformatics tools and raw data formats. The charts can be viewed with a recent version of any major web browser (see <a href="https://sourceforge.net/p/krona/wiki/Browser%20support">Browser support</a>).
  </td>
 </tr>
 <tr>
  <td>
   <a href="http://krona.sourceforge.net/img/screen_mgrast.png"><img style="border:solid black 1px" src="http://krona.sourceforge.net/img/thumb_mgrast.png"/></a>
   <a href="http://krona.sourceforge.net/img/screen_phymmbl.png"><img style="border:solid black 1px" src="http://krona.sourceforge.net/img/thumb_phymmbl.png"/></a>
  </td>
 </tr>
</table>

####Publication####
* [Ondov BD, Bergman NH, and Phillippy AM. Interactive metagenomic visualization in a Web browser. BMC Bioinformatics. 2011 Sep 30; 12(1):385.](http://www.ncbi.nlm.nih.gov/pubmed/21961884)

####Examples####
* Miscellaneous
    * ![o](http://krona.sourceforge.net/img/favicon16.png) [Nutrition facts](http://krona.sourceforge.net/examples/xml.krona.html) for granola
    * ![o](http://krona.sourceforge.net/img/favicon16.png) [Disk usage](http://krona.sourceforge.net/examples/du.krona.html) for a folder 
* Metagenomics
    * [RDP](http://rdp.cme.msu.edu/) classification of 16s reads from <i>Moving pictures of the human microbiome</i> \[[Caporaso et al.](http://www.ncbi.nlm.nih.gov/pubmed/21624126)]
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Taxonomic abundance](http://krona.sourceforge.net/examples/rdp.krona.html) of skin microbiome samples for 4 consecutive days, with optional coloring by classification confidence
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Comparison of taxonomic abundance](http://krona.sourceforge.net/examples/rdp.comp.krona.html) in skin microbiome samples from two individuals on the same day, with optional coloring by RDP Library Comparison significance values
    * [PhymmBL](http://www.cbcb.umd.edu/software/phymm/) classification of MetaHIT human gut sample MH0072 \[[Qin et al.](http://www.ncbi.nlm.nih.gov/pubmed/20203603)]
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Taxonomic abundance](http://krona.sourceforge.net/examples/phymmbl.krona.html?collapse=false&color=true&key=false), colored by classification confidence
    * [METAREP](http://jcvi.org/metarep/) vertical profile of South Pacific Gyre bacterioplankton \[[Pham et al.](http://www.ncbi.nlm.nih.gov/pubmed/18494796)]
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Taxonomic abundance](http://krona.sourceforge.net/examples/metarep-blast.krona.html), based on BLAST hits
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Functional abundance](http://krona.sourceforge.net/examples/metarep-ec.krona.html), based on EC (Enzyme Commission) numbers of annotations 
    * [MG-RAST](http://metagenomics.nmpdr.org/) classification of acid mine drainage biofilm metagenomes \[[Tyson et al.](http://www.ncbi.nlm.nih.gov/pubmed/14961025?dopt=Abstract&holding=npg)]
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Taxonomic abundance](http://krona.sourceforge.net/examples/mg-rast.krona.html)
        * ![o](http://krona.sourceforge.net/img/favicon16.png) [Functional abundance](http://krona.sourceforge.net/examples/mg-rast.func.krona.html)

####Tools that use Krona####
* [PhyloSift](http://phylosift.wordpress.com/) - phylogeny-driven metagenomic classification and comparision
* [metAMOS](https://github.com/treangen/metAMOS/wiki) - metagenomic assembly and classification pipeline
* [MGTAXA](http://mgtaxa.jcvi.org/) - metagenomic classification server
* [Metavir](http://metavir-meb.univ-bpclermont.fr/) - viral metagenomic annotation server
* [PhymmBL](http://www.cbcb.umd.edu/software/phymm/) - metagenomic classification
* [MG-RAST](http://metagenomics.anl.gov/metagenomics.cgi?page=Home) - metagenomics analysis server

####Features####
* **Animation**
    * Krona uses HTML5 to create animated transitions when zooming in and out.
* **Portability**
    * Krona charts are explored with web browsers, so no installation is necessary to view them.
    * Since Krona charts use HTML5, they will work without plugins using any modern browser and on any operating system.
    * Each Krona chart is contained in a single file, making them easy to share.
* **Flexibility**
    * Krona can create charts from XML, and charts can contain custom HTML with links to other pages.  This allows straightforward integration with custom applications.
    * The use of web technologies makes it easy to include Krona charts in existing web pages.
    * Krona can render SVG snapshots for printing or publication.

####Help####
* [Browsing Krona charts](Browsing Krona charts)
* Creating Krona charts
    * [KronaTools](KronaTools) - a set of scripts to create Krona charts from several Bioinformatics tools as well as from text and XML files.
    * [ExcelTemplate](ExcelTemplate) - allows Windows and Mac users to create charts from custom data within Microsoft Excel (Excel 2011 required for Mac).
* [Discussion](https://sourceforge.net/p/krona/discussion/help/)
* [How to cite](How to cite)

####[Updates](https://sourceforge.net/p/krona/blog/)####