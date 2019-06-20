To install KronaTools, unpack the archive, <code>cd</code> to the resulting directory on a command line, and run <code>./install.pl</code>.  If installing to <code>/usr/local</code> (the default), root privileges will be needed (use <code>"sudo ./install.pl"</code> in OS X).

#### Options for <code>install.pl</code>: ####

* "<code>--prefix &lt;path&gt;</code>" - scripts will be installed in the <code>bin</code> directory within this path. The default is <code>/usr/local/</code>.
* "<code>--taxonomy &lt;path&gt;</code>" - taxonomy files will be stored in this directory when <code>updateTaxonomy.sh</code> or <code>updateAccessions.sh</code> is run.  The default is <code>taxonomy/</code> within the unpacked KronaTools directory. If the taxonomy database was installed in a previous version of Krona Tools, it can be reused by moving it to the to new KronaTools folder or by pointing to it with this option.

#### Taxonomy database ####

Some tools rely on NCBI taxonomy:

- `ktClassifyBLAST`
- `ktGetLCA`
- `ktGetTaxInfo`
- `ktImportBLAST`
- `ktImportMETAREP-BLAST`
- `ktImportTaxonomy`

To use these tools, <code>updateTaxonomy.sh</code> must be run after installing. This will install the local taxonomy database, which uses less than 100Mb of disk space and should take a few minutes or less to run.  It can also be run later to keep the local database up to date with NCBI.

#### Accession database ####

Additionally, some tools rely on accession-to-taxonomyID lookups:

- `ktClassifyBLAST`
- `ktGetTaxIDFromAcc`
- `ktImportBLAST`

To use these tools, <code>updateAccessions.sh</code> must be run after installing. This will install the local accession-to-taxonomyID database, which uses about 16 GB of disk space and an additional 16 GB of scratch space during installation (at the time of this writing; it is always growing) and takes minutes or up to an hour to run.  It can also be run later to keep the local database up to date with NCBI.

#### Notes for database updates ####

* [curl](http://curl.haxx.se), which is included in OS X and most Linux distributions, is required for automatic downloads.
* To install the taxonomy database in a location other than the one used during installation (see <code>install.pl</code> options above), the full path to the custom directory can be given as an argument to <code>updateTaxonomy.sh</code> or <code>updateAccessions.sh</code> (e.g. <code>./updateTaxonomy.sh /path/to/taxonomy</code>). The custom taxonomy can then be used during import by specifying <code>-tax /path/to/taxonomy</code> to the import command being used.
* For installations with **no internet** connection:
    1. Retrieve the necessary source files from NCBI
        * Automatic download
            1. Download and untar KronaTools on an internet-connected computer
            (running `install.pl` is not necessary).
            * Run `./updateTaxonomy.sh --only-fetch`. The files will be downloaded to
            `KronaTools/taxonomy`.
            * If accession lookups are needed, also run `./updateAccessions.sh --only-fetch`.
        * OR Manual download
            * Taxonomy
                * [`taxdump.tar.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz)
            * Accessions (place in `<KronaTools>/taxonomy/accession2taxid/`)
                * [`dead_nucl.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/dead_nucl.accession2taxid.gz)
                * [`dead_prot.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/dead_prot.accession2taxid.gz)
                * [`dead_wgs.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/dead_wgs.accession2taxid.gz)
                * [`nucl_est.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_est.accession2taxid.gz)
                * [`nucl_gb.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz)
                * [`nucl_gss.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gss.accession2taxid.gz)
                * [`nucl_wgs.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_wgs.accession2taxid.gz)
                * [`prot.accession2taxid.gz`](ftp://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/prot.accession2taxid.gz)
    2. Transfer the source files from the internet-connected computer to the
    `KronaTools/taxonomy` directory on the target computer.
    3. On the target computer, run `./updateTaxonomy.sh --only-build`
    4. If accession lookups are needed, run `./updateAccessions.sh --only-build`.