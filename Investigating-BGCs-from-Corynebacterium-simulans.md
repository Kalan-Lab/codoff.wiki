# Investigating multiple BGCs from *Corynebacterium simulans*

Here, we will take a closer look at the testing dataset included as part of codoff. What is the isolate *Corynebacterium simulans* PES1 and why is it the test dataset anyway? 

This genome features a BGC we investigated in depth for the [*lsa*BGC manuscript](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000988) for evidence of horizontal transfer across multiple skin-associated *Corynebacterium* species. Check out Figure 3 and the related text for more information. Essentially, the non-ribosomal peptide synthetase from this BGC was highly similar between diverse genomes from different species and was flanked by transposons.

If you haven't already, first uncompress the testing dataset: 

```bash
tar -zxvf Csimulans_Data.tar.gz
```

Then, unlike the `run_tests.sh` script, we can directly just invoke `antismash_codoff` to run `codoff` on all BGCs predicted for this genome.

```bash
antismash_codoff -a Coryne_simulans_PES1/ -o Coryne_simulans_PES1_antiSMASH_Results/
```

This will take a bit to run, but using cached codon-usage counts for individual genes, should be faster than running codoff individually for each BGC.

Afterwards we can quickly get the "Discordance Percentile" for each BGC via `grep "Discordance" Coryne_simulans_PES1_antiSMASH_Results/*`. This should display the following:

```
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region001.txt:Discordance Percentile	4.03
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region002.txt:Discordance Percentile	77.64
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region003.txt:Discordance Percentile	40.0
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region004.txt:Discordance Percentile	17.12
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region005.txt:Discordance Percentile	7.6
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region006.txt:Discordance Percentile	87.26
Coryne_simulans_PES1_antiSMASH_Results/NZ_CP014634.1.region007.txt:Discordance Percentile	95.01
```

Can you guess which BGC might correspond to the transposon embedded NRPS from the lsaBGC manuscript? If you guessed the first one with the lowest Discordance Percentile you will be correct. Only 4% of genomic regions of similar size to this BGC have codon usage profiles more discordant to the background genome than this region. In this case, it supports our presumption that this BGC is horizontally transferred; however, for other gene clusters, such a signal could simply indicate the gene cluster has regulatory differences to the rest of the genome (e.g. it might be infrequently expressed/translated).

<!--
*Legacy for previous showcase for versions <=1.2.2.*

# Examples of inferring codon usage differences for the crt operon in a chromosomal and plasmid context

Uncompress the example inputs (trimmed down to save space) from this git repo for Staphylococcus warneri st. 413:

```bash
# within codoff git repo
tar -zxvf Sw_LK413.tar.gz
```

or run it antiSMASH for yourself to get the real life experience

```bash
# Download assembly for Staphylococcus warneri st. LK413 / p3-SID855
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/025/145/625/GCF_025145625.2_ASM2514562v2/GCF_025145625.2_ASM2514562v2_genomic.fna.gz
gunzip GCF_025145625.2_ASM2514562v2_genomic.fna.gz

# Run antiSMASH in environment with antiSMASH available (not a part of codoff conda environment!) or run it on
# their convenient web-server and afterwards download & uncompress the results. Link to antiSMASH webserver:
# https://antismash.secondarymetabolites.org/
antismash --genefinding-tool prodigal --output-dir Sw_LK413 --output-basename LK413 --minimal GCF_025145625.2_ASM2514562v2_genomic.fna
```

Now run codoff, first providing the chromosome embedded _crt_ instance as the focal gene cluster of interest and after the plasmid
embedded _crt_ instance as the focal gene cluster:

```bash
# run codoff for crt (BGC encoding for staphyloxanthin) found in chromosome:
codoff -f Sw_LK413/NZ_JALXLO020000001.1.region001.gbk -g Sw_LK413/LK413.gbk -o crt_in_chromosome.txt

# run codoff for crt (BGC encoding for staphyloxanthin) found in plasmid:
codoff -f Sw_LK413/NZ_JALXLO020000002.1.region001.gbk -g Sw_LK413/LK413.gbk -o crt_in_plasmid.txt
```

The `crt_in_chromsome.txt` should contain the following results:

```
Empirical P-value	0.230000
Cosine Distance	0.004000
Spearman_Rho	0.989000
Codons	AAA, AAC, AAG, AAT, ACA, ACC, ACG, ACT, AGA, AGC, AGG, AGT, ATA, ATC, ATG, ATT, CAA, CAC, CAG, CAT, CCA, CCC, CCG, CCT, CGA, CGC, CGG, CGT, CTA, CTC, CTG, CTT, GAA, GAC, GAG, GAT, GCA, GCC, GCG, GCT, GGA, GGC, GGG, GGT, GTA, GTC, GTG, GTT, TAA, TAC, TAG, TAT, TCA, TCC, TCG, TCT, TGA, TGC, TGG, TGT, TTA, TTC, TTG, TTT
Focal Region Codon Frequencies	768, 178, 158, 507, 381, 42, 124, 200, 146, 55, 11, 195, 236, 238, 354, 654, 522, 59, 56, 229, 250, 24, 40, 148, 56, 33, 3, 133, 124, 42, 32, 140, 629, 171, 107, 581, 420, 81, 133, 298, 192, 131, 64, 503, 323, 135, 150, 331, 34, 108, 9, 402, 271, 29, 31, 159, 3, 13, 120, 74, 692, 192, 136, 405
Background Genome Codon Frequencies	43824, 9285, 8580, 31551, 20161, 2457, 5549, 12786, 9313, 3054, 703, 12462, 13197, 11998, 18709, 35717, 28244, 3360, 3013, 13872, 11636, 935, 1883, 8646, 3218, 1693, 248, 9275, 6537, 1976, 1215, 7724, 40947, 9119, 6862, 33984, 20076, 3810, 5235, 15247, 10203, 6350, 2843, 24522, 17227, 5605, 6841, 17741, 1822, 5458, 343, 21929, 14672, 1550, 1929, 10604, 228, 808, 5314, 3430, 40801, 9128, 6797, 22231
```

The `crt_in_plasmid.txt` should contain the following results:

```
Empirical P-value	0.042000
Cosine Distance	0.021000
Spearman_Rho	0.967000
Codons	AAA, AAC, AAG, AAT, ACA, ACC, ACG, ACT, AGA, AGC, AGG, AGT, ATA, ATC, ATG, ATT, CAA, CAC, CAG, CAT, CCA, CCC, CCG, CCT, CGA, CGC, CGG, CGT, CTA, CTC, CTG, CTT, GAA, GAC, GAG, GAT, GCA, GCC, GCG, GCT, GGA, GGC, GGG, GGT, GTA, GTC, GTG, GTT, TAA, TAC, TAG, TAT, TCA, TCC, TCG, TCT, TGA, TGC, TGG, TGT, TTA, TTC, TTG, TTT
Focal Region Codon Frequencies	425, 74, 102, 337, 138, 16, 47, 93, 74, 32, 17, 125, 172, 60, 167, 240, 213, 32, 34, 133, 80, 14, 17, 80, 25, 12, 1, 53, 48, 16, 18, 56, 240, 67, 75, 279, 130, 23, 51, 122, 94, 66, 14, 172, 126, 57, 68, 144, 11, 58, 5, 223, 103, 17, 14, 102, 6, 8, 60, 27, 274, 56, 75, 197
Background Genome Codon Frequencies	44167, 9389, 8636, 31721, 20404, 2483, 5626, 12893, 9385, 3077, 697, 12532, 13261, 12176, 18896, 36131, 28553, 3387, 3035, 13968, 11806, 945, 1906, 8714, 3249, 1714, 250, 9355, 6613, 2002, 1229, 7808, 41336, 9223, 6894, 34286, 20366, 3868, 5317, 15423, 10301, 6415, 2893, 24853, 17424, 5683, 6923, 17928, 1845, 5508, 347, 22108, 14840, 1562, 1946, 10661, 225, 813, 5374, 3477, 41219, 9264, 6858, 22439
```

So we see the cosine distance between the BGC codon usage profile and the background genome is higher in the plasmid instance of crt (which we describe in our manuscript on lsaBGC to correspond to a more recently acquired version of GCF_6) than for the chromosome instance of crt. Further, through calculating an empirical P-value, we see the chances of observing as large a disagreement in the codon distribution of the plasmid BGC to the expected genome-wide distribution is <0.05 which is not the case for the chromosomal BGC. 

> [!NOTE]
> 0.05 is a common cutoff for P-value's to deem significance suggesting that the codon usage frequencies for the focal region significantly differ from the background genome. If you are investigating a series of focal regions and their individual P-values, it might be important to further perform multiple testing correction, using approaches like FDR. 
-->