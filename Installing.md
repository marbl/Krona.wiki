To install Krona Tools, unpack the archive, <code>cd</code> to the resulting directory on a command line, and run <code>./install.pl</code>.  If installing to <code>/usr/local</code> (the default), root privileges will be needed (use <code>"sudo ./install.pl"</code> in OS X).

#####Options for <code>install.pl</code>:#####

* "<code>--prefix &lt;path&gt;</code>" - scripts will be installed in the <code>bin</code> directory within this path.  The default is <code>/usr/local/</code>. If the <code>bin</code> directory in this path is not already in the PATH environment variable, it will have to be added.
* "<code>--taxonomy &lt;path&gt;</code>" - taxonomy files will be stored in this directory when <code>updateTaxonomy.sh</code> is run.  The default is <code>taxonomy/</code> within the unpacked Krona Tools directory. If the taxonomy database was installed in a previous version of Krona Tools, it can be reused by moving it to the to new Krona Tools folder or by pointing to it with this option.

#####Taxonomy database#####

Some tools rely on NCBI taxonomy:

- `ktClassifyBLAST`
- `ktGetTaxIDFromGI`
- `ktImportBLAST`
- `ktImportMETAREP-BLAST`
- `ktImportTaxonomy`

To use these tools, <code>updateTaxonomy.sh</code> must be run after installing. This will install the local taxonomy database, which uses about 4 GB of space and requires an additional 12 GB of scratch space during installation.  It can also be run later to keep the local database up to date with NCBI.

* [curl](http://curl.haxx.se), which is included in OS X and most Linux distributions, is required for automatic downloads.
* To install the taxonomy database in a location other than the one used during installation (see <code>install.pl</code> options above), the full path to the custom directory can be given as an argument to <code>updateTaxonomy.sh</code> (e.g. <code>./updateTaxonomy.sh /path/to/taxonomy</code>). The custom taxonomy can then be used during import by specifying <code>-tax /path/to/taxonomy</code> to the import command being used.
* For installations with no internet connection:
    1. Download these files from [ftp://ftp.ncbi.nih.gov/pub/taxonomy](ftp://ftp.ncbi.nih.gov/pub/taxonomy):
        * <code>[gi_taxid_nucl.dmp.gz](ftp://ftp.ncbi.nih.gov/pub/taxonomy/gi_taxid_nucl.dmp.gz)</code>
        * <code>[gi_taxid_prot.dmp.gz](ftp://ftp.ncbi.nih.gov/pub/taxonomy/gi_taxid_prot.dmp.gz)</code>
        * <code>[taxdump.tar.gz](ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz)</code>
    * Transfer the files to the <code>taxonomy</code> folder in the standalone KronaTools installation.
    * Run "<code>./updateTaxonomy.sh --local</code>".