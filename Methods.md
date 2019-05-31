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
Binning of the assembly were made using Metabat2 and found 27 bins that were considered to be different taxa for the rest of the research. Bins were quality checked and modified using CheckM, which produced slightly improved levels of completeness and contamination. Bins 3, 23, 12, 19, and 5 had a high level of completeness with a minimal or no amount of contamination after the modification (see table 1.). 3 bins were identified as archaea and these were ignored in later steps. Bins with less satisfying levels of completeness and contamination were not excluded from later steps, however they enjoyed less focus of interests in the interpretation of the results.\

## Modified bin quality:

| Bin Id | Marker lineage | # genomes | # markers | # marker sets | 0 | 1 | 2 | 3 | 4 | 5+ | Completeness | Contamination | Strain heterogeneity |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  modified_binning_3 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 3 | 138 | 1 | 0 | 0 | 0 | 97.63 | 1.15 | 0.00 |
|  modified_binning_23 | c__Gammaproteobacteria (UID4274) | 112 | 577 | 287 | 69 | 504 | 4 | 0 | 0 | 0 | 95.78 | 1.05 | 0.00 |
|  modified_binning_12 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 19 | 128 | 0 | 0 | 0 | 0 | 82.42 | 0.00 | 0.00 |
|  modified_binning_19 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 25 | 159 | 4 | 0 | 0 | 0 | 81.52 | 2.56 | 0.00 |
|  modified_binning_5 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 35 | 112 | 0 | 0 | 0 | 0 | 77.63 | 0.00 | 0.00 |
|  modified_binning_22 | k__Bacteria (UID1453) | 901 | 171 | 117 | 10 | 151 | 10 | 0 | 0 | 0 | 94.36 | 3.56 | 30.00 |
|  modified_binning_20 | k__Bacteria (UID1453) | 901 | 171 | 117 | 65 | 103 | 3 | 0 | 0 | 0 | 55.75 | 1.38 | 0.00 |
|  modified_binning_11 | p__Cyanobacteria (UID2143) | 129 | 472 | 368 | 325 | 146 | 1 | 0 | 0 | 0 | 28.03 | 0.03 | 0.00 |
|  modified_binning_10 | k__Bacteria (UID2565) | 2921 | 140 | 85 | 116 | 24 | 0 | 0 | 0 | 0 | 14.05 | 0.00 | 0.00 |         
|  modified_binning_4 | k__Bacteria (UID1453) | 901 | 171 | 117 | 67 | 101 | 3 | 0 | 0 | 0 | 58.78 | 1.79 | 33.33 |
|  modified_binning26 | o__Actinomycetales (UID1590) | 562 | 286 | 170 | 169 | 104 | 10 | 3 | 0 | 0 | 36.18 | 3.79 | 21.05 |
|  modified_binning9 | k__Bacteria (UID3187) | 2258 | 188 | 117 | 43 | 81 | 62 | 2 | 0 | 0 | 74.90 | 39.93 | 13.24 |
|  modified_binning7 | k__Archaea (UID2) | 207 | 145 | 103 | 22 | 47 | 41 | 24 | 9 | 2 | 82.45 | 77.48 | 35.42 |
|  modified_binning_6 | k__Archaea (UID2) | 207 | 149 | 107 | 132 | 17 | 0 | 0 | 0 | 0 | 14.02 | 0.00 | 0.00 |
|  modified_binning16 | k__Archaea (UID2) | 207 | 149 | 107 | 40 | 50 | 53 | 6 | 0 | 0 | 71.18 | 41.13 | 54.93 | 
|  modified_binning_8 | k__Bacteria (UID3187) | 2258 | 190 | 119 | 97 | 92 | 1 | 0 | 0 | 0 | 50.73 | 0.84 | 100.00 |         
|  modified_binning1 | k__Bacteria (UID2565) | 2921 | 142 | 87 | 25 | 90 | 27 | 0 | 0 | 0 | 80.75 | 23.20 | 88.89 |
|  modified_binning_18 | o__Actinomycetales (UID1663) | 488 | 310 | 185 | 79 | 227 | 4 | 0 | 0 | 0 | 72.49 | 1.13 | 100.00 |         
|  modified_binning_27 | k__Bacteria (UID2495) | 2993 | 147 | 91 | 25 | 118 | 4 | 0 | 0 | 0 | 75.72 | 1.40 | 75.00 |
|  modified_binning_21 | c__Gammaproteobacteria (UID4267) | 119 | 544 | 284 | 272 | 270 | 2 | 0 | 0 | 0 | 52.56 | 0.53 | 100.00 |         
|  modified_binning_15 | k__Bacteria (UID1453) | 901 | 171 | 117 | 88 | 74 | 9 | 0 | 0 | 0 | 50.85 | 6.84 | 66.67 |
|  modified_binning_2 | p__Euryarchaeota (UID3) | 148 | 188 | 125 | 42 | 144 | 2 | 0 | 0 | 0 | 71.60 | 1.60 | 50.00 |
|  modified_binning_24 | p__Actinobacteria (UID1454) | 732 | 199 | 116 | 60 | 136 | 3 | 0 | 0 | 0 | 61.77 | 0.63 | 66.67 |
|  modified_binning_17 | f__Rhodobacteraceae (UID3340) | 84 | 568 | 330 | 217 | 345 | 6 | 0 | 0 | 0 | 58.19 | 1.36 | 50.00 |
|  modified_binning14 | root (UID1) | 5656 | 56 | 24 | 0 | 0 | 0 | 3 | 1 | 52 | 100.00 | 579.51 | 5.57 |
|  modified_binning13 | root (UID1) | 5656 | 56 | 24 | 0 | 1 | 13 | 33 | 8 | 1 | 100.00 | 184.55 | 54.71 |
|  modified_binning_25 | root (UID1) | 5656 | 56 | 24 | 56 | 0 | 0 | 0 | 0 | 0 | 0.00 | 0.00 | 0.00 |

# Annotation
The modified binnings were annotated using Prokka using parameters `--addgenes --metagenome`. Many regions were identified as proteins, albeit their true identity could not be revealed and were labeled as 'Hypothetical proteins'. These could be proteins that were not yet revealed by research and therefore are unknown to biology, or their full information were lost during sequencing or assembly. Perhaps more elaborate tools or manual curation could reveal their identity.\
Prokka managed to identify 115000 gene reads over all bins, ~4175 of which were unique genes.

# RNA Mapping and counting
RNA reads were not trimmed initially, so they were quality checked with FastQC and trimmed using Trimmomatic, improving their quality scores significantly. Then both RNA reads then were individually aligned to all the DNA bins using BWA. The alignments were counted using htseq with parameters `-f bam -r pos -t CDS -i ID --stranded=no`. This showed RNA expressions per each bin per each site the RNA samples were taken from.

# Phylogenic analysis and taxonomy assignment
The bins were put into a tree of life of bacteria using Phylophlan. Then, using a python script subtrees of the bins and their neighboring taxa were separated (several trees contained more than 1 bin, or in other words similar bins were clustered together by the script). The same script renamed the nodes of known species to their appropriate taxonomic levels (species / genus / family / order). This way I was able to manually assign a taxonomy level for each bin based on a consensus of the taxonomy of sister clades.

# Combining everything together
Finally using a custom python script saved the annotated genes, the RNA counts for both sites and the bins ID in the form of a csv file (counts_both.csv). This csv file was used for later analysis that can be viewed in the [Results page](https://github.com/oboforty/ngom/wiki/Results).