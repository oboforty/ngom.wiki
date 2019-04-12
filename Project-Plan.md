# Description
This project is attempting to reconstruct the assembly and analysis done in the paper **Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”** [1].

## Data description
We will be working on the original sequenced data, that was done by Illumina HiSeq 2000 over six lanes in the nGom zone. The raw data available for the project consists of raw short reads of DNA and RNA. The assembly and binning will be, however, reproduced by this project.

* 100 BP, paired-end reads
* 180 BP insert size.

The data consists of 413,094,662 reads [1]. The dataset was provided to us by courtesy of 


## Storage and Coding standards
Directory naming pattern:
[program_used]/{out|data}/[type_or_name]_date/file
Files reside inside a data/ or out/ directories, which are inputs and outputs of the programs, respectively. Each output directory contains a versions.txt file which maps a commit message or version of the software/program that produced the data.

Types of directories: csv, phy, conf, src, csv, data, databin, _dev


# Project planning: 01/04 to 20/05
The methods were chosen to follow the original paper's methods as closely as possible. 


## 1. Preprocessing the data and pre-analysis
*(week 1)*

### 1.1 Looking at and poking the data

### 1.2 Quality check & Trimming
An analysis in **FastQC** will be done to check the quality of the reads. The trimming will be done by Trimmomatic [14], trying with equivalent parameters from Scythe [6] and Sickle [7], which were used in the paper for trimming. The DNA reads are already trimmed, but a FastQC quality check will be done on them. Once FastQC confirms a high-enough quality, the parameters for Trimmomatic will be saved and I'll move on to the assembly of the DNA reads.

Automated DNA sequencers occasionally produce poor quality reads, particularly near the sequencing primer site, and toward the end of longer sequence runs. [2][3][5]



## 2. Assembly
**MegaHit** [15] ( De Bruijn Graph assembly) will be used for assembly. 

* The original assembly was done using IDBA-UD [10] at SuperMikeII cluster in Louisiana State University with 1TB RAM and 40-cores.
* Uppsala University's UPPMAX <<??>> cluster has ... etc

**settings:** `-mink 65 -maxk 105 -step 10 -pre_correction -seed_kmer 55`
The same settigns will be used for MegaHit as well.

Assemblies will be compared with the results of the paper. The number and length of contigs will be compared with the contigs described in the paper:

### 2.2 Check lengths and numbers
"The primary assembly utilized all reads and produced 28,080 contigs 3 kbp totaling 217,715,956 bp. Of these, 303 contigs were over 50 kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp"

## 2. Binning

### 2.1 Binning
**Metabat** [16] will be used for binning.

### 2.2. Quality check of binning
**CheckM** [] will be used to check the quality of the binning process. **GC content** will be measured over all samples and will be compared with identified species/groups + will be compared to the overall GC content of the assembled reads.

### 2.3 Annotation
**Prokka** [17] will be used for annotating prokaryote genes. Prokka is an automated tool that identifies genes and annotates them using BLAST lookups. Unidentified genes or parts will be investigated, extra BLAST lookups will be done.
**getorf** [] will be also used to find gene parts. 

### 2.4 Annotation and binning quality check
Finally, **GC content** analysis will be done for each identified gene to see if they change a lot. The results will be judged based on biological evidence (e.g. if GC is not supposed to change within genes in the same group, then it indicates a re-run of the binning process).

### 2.5* Additional quality check
If needed, **Quast**/**MetaQuast** will be used for further quality check.

A quick and simple check (similar to the one done with assemblies) with length and number will be compared to the papers' results:
"Binning produced 76 genomes, of which 20 genomes were assigned to lineages with uncultivated representatives using CheckM, ribosomal protein trees, and 16S rRNA gene sequences (below)"


## 3. RNA Mapping


## 4. Phylogeny
**BWA** [] will be used for alignment. 
**Phyloplhan** will be used for phylogeny construction. If possible, phylogeny will be compared with evolutionary evidence.

## 5. Extra analysis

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

[14] http://www.usadellab.org/cms/?page=trimmomatic

[15] https://github.com/voutcn/megahit

[16] 