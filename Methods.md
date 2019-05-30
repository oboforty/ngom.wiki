# Assembly
Both DNA samples were quality checked with FastQC and seemed to have a satisfactory level, which was expected because of the DNA being already trimmed beforehand. The paired DNA reads for both samples were merged and the assembly was done on the combined dataset. This was done, because I was only interested in finding the genes, and considered the two sites in NGOM area as one homologous one.\
Assembly of the combined paired-end DNA was done using Megahit with the following parameters: `--kmin-1pass --k-min 65 --k-max 105 --k-step 10`. Megahit tries assembly with an increasing length of kmers (65 to 105). The final contigs were quality checked using Metaquast.

An itermediate assembly was also done using each separate DNA samples. The below table shows statistics of both samples, as well as for the combined assembly:

| Result | In paper | Combined samples | Sum of samples | sample SRR4342129 | sample SRR4342133 |
|---|---|---|---|---|---|
| Contigs |   | 336,045 | 319,948 | 159,945 | 160,003 |
| Total assembly length | 217 Mbp | 278 Mbp  | 262 Mbp  | 118 Mbp | 143 Mbp |
| Contigs over 3kBP | 28080  | 9201 | 8642 | 3020 | 5622 |
| Contigs over 50kBP | 303 | 55 | 57 | 12 | 45 |
| Contigs over 100kBP | 72 | 11 | 14 | 2 | 12 |
| Max contig length | | 495 kbp | 256 kbp | 128 kbp | 173 kbp |

QUAST assembly result:

|  Genome | # fragments | Length, bp | # assemblies | Mean genome fraction, % | # misassembled blocks |
|---|---|---|---|---|---|
| Aminobacter sp. J41 | 113 | 4 234 633 | 1 | 0.007 | 0 |
| Chromatocurvus halotolerans | 45  | 3 910 325 | 1 | 0.031 | 2 |
| Coraliomargarita akajimensis DSM 45221  | 1 | 3 750 771 | 1 | 0.007 | 0 |
| Flavobacterium subsaxonicum WB 4.1-42 DSM 21790 | 19  | 4 638 566 | 1 | 0.01  | 0 |
| Gaiella occulta | 34  | 3 028 529 | 1 | 0.022 | 0 |
| Geoalkalibacter ferrihydriticus DSM 17813 | 23  | 3 839 692 | 1 | 0.009 | 0 |
| Gimesia maris | 125 | 7 777 997 | 1 | 0.002 | 0 |
| Ilumatobacter fluminis  | 1 | 4 775 416 | 1 | 0.048 | 2 |
| Ilumatobacter nonamiensis YM16-303  | 399 | 4 282 232 | 1 | 0.059 | 0 |
| Leisingera methylohalidivorans DSM 14336  | 3 | 4 650 996 | 1 | 0.232 | 3 |
| Luminiphilus syltensis NOR5-1B  | 1 | 3 261 541 | 1 | 0.164 | 4 |
| Nitrospina sp. SCGC AAA288-L16  | 136 | 2 077 614 | 1 | 0.055 | 0 |
| Oceanicola granulosus HTCC2516  | 9 | 4 053 139 | 1 | 0.079 | 0 |
| Planctomyces maris DSM 8797 | 125 | 7 777 997 | 1 | 0.002 | 0 |
| Psychroserpens sp. PAMC 27130 | 62  | 3 633 537 | 1 | 0.043 | 0 |
| Rhodobacteraceae bacterium HIMB11 | 34  | 3 098 747 | 1 | 0.179 | 4 |
| Shewanella amazonensis SB2B | 1 | 4 306 142 | 1 | 0.088 | 1 |
| Spongiibacter tropicus DSM 19543  | 7 | 3 947 342 | 1 | 0.006 | 0 |
| Synechococcus sp. KORDI-49  | 1 | 2 585 813 | 1 | 1.423 | 2 |
| Syntrophus aciditrophicus | 1 | 3 179 300 | 1 | 0.005 | 0 |
| Thioalkalivibrio thiocyanodenitrificans ARhD 1  | 3 | 3 746 647 | 1 | 0.025 | 0 |
| Vibrio proteolyticus NBRC 13287 | 50  | 4 745 539 | 1 | 0.061 | 1 |
| gamma proteobacterium SCGC AB-629-P17 | 70  | 1 424 092 | 1 | 0.44  | 1 |



# Binnings
Binning of the assembly were made using Metabat2 and found 27 bins that were considered to be different taxa for the rest of the research. Bins were quality checked and modified using CheckM, which produced slightly improved levels of completeness and contamination. Bins 3, 23, 12, 19, and 5 had a high level of completeness with a minimal or no amount of contamination after the modification (see table 1.). 3 bins were identified as archaea and these were ignored in later steps. Bins with less satisfying levels of completeness and contamination were not excluded from later steps, however they enjoyed less focus of interests in the interpretation of the results.

# Annotation
The modified binnings were annotated using Prokka using parameters `--addgenes --metagenome`. Many regions were identified as proteins, albeit their true identity could not be revealed and were labeled as 'Hypothetical proteins'. These could be proteins that were not yet revealed by research and therefore are unknown to biology, or their full information were lost during sequencing or assembly. Perhaps more elaborate tools or manual curation could reveal their identity.\
Prokka managed to identify 115000 gene reads over all bins, ~4175 of which were unique genes.

# RNA Mapping and counting
RNA reads were not trimmed initially, so they were quality checked with FastQC and trimmed using Trimmomatic, improving their quality scores significantly. Then both RNA reads then were individually aligned to all the DNA bins using BWA. The alignments were counted using htseq with parameters `-f bam -r pos -t CDS -i ID --stranded=no`. This showed RNA expressions per each bin per each site the RNA samples were taken from.

# Phylogenic analysis and taxonomy assignment
The bins were put into a tree of life of bacteria using Phylophlan. Then, using a python script subtrees of the bins and their neighboring taxa were separated (several trees contained more than 1 bin, or in other words similar bins were clustered together by the script). The same script renamed the nodes of known species to their appropriate taxonomic levels (species / genus / family / order). This way I was able to manually assign a taxonomy level for each bin based on a consensus of the taxonomy of sister clades.

# Combining everything together
Finally using a custom python script saved the annotated genes, the RNA counts for both sites and the bins ID in the form of a csv file (counts_both.csv). This csv file was used for later analysis that can be viewed in the [Results page](https://github.com/oboforty/ngom/wiki/Results).