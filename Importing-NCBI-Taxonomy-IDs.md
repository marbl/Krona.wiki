Many bioinformatics tools provide classifications based on the [NCBI Taxonomy](http://www.ncbi.nlm.nih.gov/taxonomy). These classifications can be imported via tab-separated files listing taxonomy IDs.

Example file:

    #queryID  #taxID  #score
    query1    9606    0.9
    query2    9534    0.8


&nbsp;
Example import:

    ktImportTaxonomy sample1.tsv sample2.tsv

&nbsp;
The three columns, by default, are query-ID, taxonomy-ID, and score (optional), but these can be changed using `-t`, `-s`, and `-m`. Commented lines (starting with `#`) will be ignored. Run `ktImportTaxonomy` with no input to see full usage information.