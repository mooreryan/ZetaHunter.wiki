ZetaHunter has a lot of output files.  Here is the basic directory structure.

![ZetaHunter output directory structure](https://github.com/mooreryan/ZetaHunter/blob/master/docs/figures/ZH_outputdir.png)

## OTU calls

### Final OTU calls

Final ZOTU calls for each sequence can be found in the file: `ZH_output/otu_calls/otu_calls.final.txt`. In this file, every sequence is listed with its sample number (`S#`), ZOTU call, percent of maximum entropy, percent of masked bases, and any flags. Sample numbers can be associated with the original file name using the `sample_id_to_fname.txt` file. 

Closed reference ZOTUs are indicated as `ZetaOtu#`. *De novo* classified OTUs are indicated as `NewZetaOtu#`, and are ordered by abundance. 

### Outgroups and other flags

The ZetaHunter database includes 23 out group sequences, with representatives from each class of the Proteobacteria, and one sequence each from Thermotogae and Aquificae. If a sequence is within 97% identity to an out group sequence in the ZetaHunter database, the OTU call is to that out group, and the flag `OG_GTE_97` is applied (**O**ut **G**roup **G**reater **T**han or **E**qual to **97** percent identity).

If a sequence is closest to an outgroup, but not within a 97% OTU, then it is still classified as a NewZetaOtu, but is given the flag `OG_LT_97` (LT = **L**ess **T**han). These sequences are likely non-Zetaproteobacteria, yet could be novel Zetaproteobacteria sequences at the base of the phylogenetic tree. 

Sequences covering less than 75% of the Zetaproteobacteria 16S rRNA entropy (e.g., approximately 75% of the base positions that contain information that separate ZOTUs) are given the `FRAGMENT` flag. Singletons and chimeras (as defined by UCHIME) are also flagged. A single sequence may have multiple flags.


