# Preparation
1. **FastQC:** check quality of DNA & RNA
2. **Trimmomatic:** trim RNA (&  FastQC check)
3. Combine reads of DNA

# Assembly and binning
1. **Megahit:** assembly (PE with combined)
2. **Metaquast:** assembly quality check
3. **Metabat2:** binning
4. **CheckM:** quality check and modification of binnings

# Annotation & Phylogenetic reconstruction for taxonomy
Several attempts will be made here:
* **Prokka** will be used to annotate the genomes and **PhyloPhlAn**. Perhaps a **BLAST** on 16S and 18S will be made. (if they were identified by Prokka for most sequences).
* **BLAST** search will be done on all sequences of all binnings individually.
* **search_16S** and will be used for OTU picking and a **BLAST** search on 16S sequences will be tried to identify the species.
* **SortMeRNA** will be used for OTU picking

Finally a consensus of all successful methods will be made to reconstruct the taxonomies.

# Annotation
1. **Prokka:** to annotate