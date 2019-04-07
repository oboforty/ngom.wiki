# Description
This project is attempting to reconstruct the assembly and analysis done in the paper **Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”** [1].

## Data description
We will be working on the original sequenced data, that was done by Illumina HiSeq 2000 over six lanes in the nGom zone. The raw data available for the project consists of raw short reads of DNA and RNA. The assembly and binning will be, however, reproduced by this project.

* 100 BP, paired-end reads
* 180 BP insert size.

The data consists of 413,094,662 reads [1]. The dataset was provided to us by courtesy of 

TODO: example, biopython pre-analysis

## Storage and Coding standards
Directory naming pattern:
[program_used]/{out|data}/[type_or_name]_date/file
Files reside inside a data/ or out/ directories, which are inputs and outputs of the programs, respectively. Each output directory contains a versions.txt file which maps a commit message or version of the software/program that produced the data.

Types of directories: csv, phy, conf, src, csv, data, databin, _dev

# Project planning: 01/04 to 20/05
The methods were chosen to follow the original paper's methods as closely as possible. 

## 1. Preprocessing the data and pre-analysis
*(week 1)*

### Looking at and poking the data

### Quality check & Trimming
An analysis in **FastQC** will be done to check the quality of the reads. The trimming will be done by **scythe** [6] for adapters [13] and **sickle** [7] for low quality reads. Two of the two RNA and two DNA reads are already trimmed, hopefully, FastQC will tell which ones are. 

Automated DNA sequencers occasionally produce poor quality reads, particularly near the sequencing primer site, and toward the end of longer sequence runs. [2][3][5]

Since DNA sequencers produce poor quality reads particularly near the sequencing primer site, and toward the end of longer sequence runs [4], a simple gene find will be done using **EMBOSS: getorf**. Then the poor quality sites will be compared to the locations of promoters. [9]


## 2. Assembly and binning
*week 1 and 2*

### Assembly
**IDBA-UD** [10] ( De Bruijn Graph assembly) will be used for assembly. 

* The original assembly was done at SuperMikeII cluster in Louisiana State University with 1TB RAM and 40-cores.
* Uppsala University's UPPMAX <<??>> cluster has ... etc

**settings:** `-mink 65 -maxk 105 -step 10 -pre_correction
-seed_kmer 55`


### Binning
The following text needs to be interpreted by a linguist specialized in alien civilizations:
```
Initial binning of the assembled fragments was performed using tetranucleotide frequency signatures using 5 kbp fragments of the contigs. Emergent self-organizing maps (ESOM) were
manually delineated and curated based on clusters within the map. The primary assembly utilized all
reads and produced 28,080 contigs
3 kbp totaling 217,715,956 bp. Of these, 303 contigs were over
50 kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp. Binning produced 76
genomes, of which 20 genomes were assigned to lineages with uncultivated representatives using
CheckM, ribosomal protein trees, and 16S rRNA gene sequences (below)
```

### Alternative
Alternatively, **Megahit** will be used for DNA assembly and **Metabat** will be used for binning.

TODO: Is RNA Assembly needed?? **Trinity**

## 3. Binning quality assessment
*week 2 and 3*
**CheckM** will be used for bin quality control and removal of i) contigs marked as outliers based on GC content / coding density / tetranucleotide frequency [11]. 

After the CheckM analysis, bins with >10% contamination will be filtered, nothing else! After the removal bins that still have >10% contamination level will be separated by comparative relative abundance of mean DNA read coverage by sample.

A second run of CheckM analysis will be done on the filtered sequences.

### Annotation
?

# Binning (version 300?)

## Ribosomal protein tree
Since in the paper they've assigned taxonomic groups using a phylogeny constructed over ribosomal sequences, we'll do that too.

- *Phylosift: 
- *BMGE: to trim 

## 4.

## 5. RNA Mapping
*week 4*
**BWA** [12] will be used for DNA & RNA mapping over the metagenomic/metatranscriptomic data. First, all sequences will be merged into a single FASTA file, then BWA will be used to map the reads to bins.

## 6. Phylogeny
*week 6*
No idea.

## 7. Extra analysis
*week 7*

No idea.

# References
[1] Metabolic Roles Of Uncultivated Bacterioplankton Lineages in the Northern Gulf Of Mexico "dead Zone"
J Thrash-Kiley Seitz-Brett Baker-Ben Temperton-Lauren Gillies-Nancy Rabalais-Bernard Henrissat-Olivia Mason - https://www.ncbi.nlm.nih.gov/pubmed/28900024

[2] https://sequencing.qcfail.com/software/fastqc/

[3] https://www.biostars.org/p/183668/

[4] http://www.genecodes.com/sequencher-features/sequence-trimming

[5] https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

[6] https://github.com/vsbuffalo/scythe

[7] https://github.com/najoshi/sickle

[8] https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html

[9] ORF http://bioweb.uwlax.edu/GenWeb/Molecular/Seq_Anal/Translation/translation.html

[10] https://i.cs.hku.hk/~alse/hkubrg/projects/idba_ud/

[11] https://www.mun.ca/biology/scarr/Tetranucleotide_Hypothesis.html

[12] 

[13] http://bioinformatics.cvr.ac.uk/blog/illumina-adapter-and-primer-sequences/