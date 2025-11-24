## Application to investigate BGCs from complete *Streptomyces* genomes

We used antiSMASH (v8.0.3) to profile 43,182 BGCs across 1,353 *Streptomyces* chromosomes labeled as complete on NCBI. Afterwards, codoff v1.2.3 was used to assess the Discordance Percentile of BGCs to their genomic contexts. Because research has shown BGCs are enriched on the tails of *Streptomyces* chromosomes (e.g. [Lorenzi et al. 2021](https://pubmed.ncbi.nlm.nih.gov/33749576/), [van Bergeijk and Terlouw et al. 2020](https://pubmed.ncbi.nlm.nih.gov/32483324/), and [Jørgensen et al. 2024](https://academic.oup.com/nar/article/52/13/7487/7697535)) and these regions can often undergo horizontal transfer (e.g. [Thibessard A, Leblond P. 2014.](https://link.springer.com/chapter/10.1007/978-3-642-41566-1_14), [Tidjani et al. 2019](https://journals.asm.org/doi/10.1128/mbio.01533-19), and [Lorenzi et al. 2021](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000525?crawler=true)), we looked at how the distribution of Discordance Percentile for BGCs changed as a factor of genome localization. Specifically, we regarded the center of complete linear *Streptomyces* chromosomes as their origin of replication (*this is a proxy - usually Streptomyces chromosomes are not split in half and symmetrical*) and measured the distance of BGCs to the scaffold center. 

A 2d-histogram of codoff Discordance Percentile vs distance to center of scaffold across all BGCs revealed that BGCs closer to the conserved center of chromosomes had more concordant codon usage to the genome-wide profile than BGCs further away (in the tails of the chromosomes). Given the findings from past studies referenced above, this result is thus in line with expectations.

<img alt="image" src="https://github.com/user-attachments/assets/41366727-59f5-49b1-aea0-133e05cfd2d5" />



