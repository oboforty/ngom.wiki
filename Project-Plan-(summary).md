# Preparation
1. **FastQC:** check quality of DNA & RNA
2. **Trimmomatic:** trim RNA (&  FastQC check)
3. Combine reads of DNA

# Assembly and binning
1. **Megahit:** assembly (PE with combined)
2. **Metaquast:** assembly quality check
3. **Metabat2:** binning
4. **CheckM:** quality check and modification of binnings

# Taxonomy & Phylogenetic reconstruction
1. **search_16S:** identify 16S rna-genes in binnings
2. **BLAST:** identify taxonomy based on 16S
3. **PhyloPhlAn:** identify taxonomy based on binnings
4. consensus between 16S method and PhyloPhlAn method

# Annotation
1. **Prokka:** to annotate