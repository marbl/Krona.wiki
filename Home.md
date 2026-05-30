# <img src="http://marbl.github.io/Krona/img/logo.png" width="189" height="59">

Krona allows hierarchical data to be explored with zooming, multi-layered pie charts. Krona charts can be created using an [Excel template](https://github.com/marbl/Krona/wiki/ExcelTemplate) or [KronaTools](https://github.com/marbl/Krona/wiki/KronaTools), which includes support for several bioinformatics tools and raw data formats. The interactive charts are self-contained and can be viewed with any modern web browser (see [Browser support](Browser-support)).

<a href="http://marbl.github.io/Krona/img/screen_mgrast.png"><img src="http://marbl.github.io/Krona/img/thumb_mgrast.png" width="210" height="167"/></a>
<a href="http://marbl.github.io/Krona/img/screen_phymmbl.png"><img src="http://marbl.github.io/Krona/img/thumb_phymmbl.png" width="210" height="167"/></a>

**[Downloads](../releases)**
&bull;
**[Help](Help)**
&bull;
**[Feedback](../issues)**

## Publication
* [Ondov BD, Bergman NH, and Phillippy AM. Interactive metagenomic visualization in a Web browser. BMC Bioinformatics. 2011 Sep 30; 12(1):385.](http://www.ncbi.nlm.nih.gov/pubmed/21961884)

## Examples
* Miscellaneous
    * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Nutrition facts](http://marbl.github.io/Krona/examples/xml.krona.html) for granola
    * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Disk usage](http://marbl.github.io/Krona/examples/du.krona.html) for a folder 
* Metagenomics
    * [RDP](http://rdp.cme.msu.edu/) classification of 16s reads from <i>Moving pictures of the human microbiome</i> \[[Caporaso et al.](http://www.ncbi.nlm.nih.gov/pubmed/21624126)]
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Taxonomic abundance](http://marbl.github.io/Krona/examples/rdp.krona.html) of skin microbiome samples for 4 consecutive days, with optional coloring by classification confidence
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Comparison of taxonomic abundance](http://marbl.github.io/Krona/examples/rdp.comp.krona.html?color=true) in skin microbiome samples from two individuals on the same day, with optional coloring by RDP Library Comparison significance values
    * [PhymmBL](http://www.cbcb.umd.edu/software/phymm/) classification of MetaHIT human gut sample MH0072 \[[Qin et al.](http://www.ncbi.nlm.nih.gov/pubmed/20203603)]
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Taxonomic abundance](http://marbl.github.io/Krona/examples/phymmbl.krona.html?collapse=false&color=true&key=false), colored by classification confidence
    * [METAREP](http://jcvi.org/metarep/) vertical profile of South Pacific Gyre bacterioplankton \[[Pham et al.](http://www.ncbi.nlm.nih.gov/pubmed/18494796)]
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Taxonomic abundance](http://marbl.github.io/Krona/examples/metarep-blast.krona.html), based on BLAST hits
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Functional abundance](http://marbl.github.io/Krona/examples/metarep-ec.krona.html), based on EC (Enzyme Commission) numbers of annotations 
    * [MG-RAST](http://metagenomics.nmpdr.org/) classification of acid mine drainage biofilm metagenomes \[[Tyson et al.](http://www.ncbi.nlm.nih.gov/pubmed/14961025?dopt=Abstract&holding=npg)]
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Taxonomic abundance](http://marbl.github.io/Krona/examples/mg-rast.krona.html)
        * ![o](http://marbl.github.io/Krona/img/favicon16.png) [Functional abundance](http://marbl.github.io/Krona/examples/mg-rast.func.krona.html)

## Tools that use Krona
* [PhyloSift](http://phylosift.wordpress.com/) - phylogeny-driven metagenomic classification and comparision
* [metAMOS](https://github.com/treangen/metAMOS/wiki) - metagenomic assembly and classification pipeline
* [MGTAXA](http://mgtaxa.jcvi.org/) - metagenomic classification server
* [Metavir](http://metavir-meb.univ-bpclermont.fr/) - viral metagenomic annotation server
* [PhymmBL](http://www.cbcb.umd.edu/software/phymm/) - metagenomic classification
* [MG-RAST](http://metagenomics.anl.gov/metagenomics.cgi?page=Home) - metagenomics analysis server
* [BacDive](https://bacdive.dsmz.de/isolation-sources) - bacterial isolation source search
* [Prophane](https://prophane.de/) - metaproteomics analysis pipeline
* [TRANA](https://github.com/genomic-medicine-sweden/TRANA) - 16S (and soon ITS) metagenomics pipeline

## Features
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