Here are all the options as of [version 1.0.7](https://github.com/mooreryan/ZetaHunter/releases/tag/v1.0.7).

```
  Options:
  -i, --inaln=<s+>                             Input alignment(s)
  -o, --outdir=<s>                             Directory for output
  -t, --threads=<i>                            Number of processors to use (default: 2)
  -d, --db-otu-info=<s>                        Database OTU info file name (default: /Users/moorer/projects/ZetaHunter/assets/db_otu_info.txt)
  -m, --mask=<s>                               Fasta file with the mask (default: /Users/moorer/projects/ZetaHunter/assets/mask.fa.gz)
  -b, --db-seqs=<s>                            Fasta file with aligned DB seqs (default: /Users/moorer/projects/ZetaHunter/assets/db_seqs.fa.gz)
  -r, --mothur=<s>                             The mothur executable (default: /Users/moorer/projects/ZetaHunter/bin/mac/mothur)
  -s, --sortmerna=<s>                          The SortMeRNA executable (default: /Users/moorer/projects/ZetaHunter/bin/mac/sortmerna)
  -n, --indexdb-rna=<s>                        The SortMeRNA idnexdb_rna executable (default: /Users/moorer/projects/ZetaHunter/bin/mac/indexdb_rna)
  -c, --cluster-method=<s>                     Either furthest, average, or nearest (default: average)
  -u, --otu-percent=<i>                        OTU similarity percentage (default: 97)
  -k, --check-chimeras, --no-check-chimeras    Flag to check chimeras (default: true)
  -a, --base=<s>                               Base name for output files (default: ZH_2018_07_15_13_29)
  -e, --debug                                  Debug mode, don't delete tmp files or clean up the working dir (the out dir will be empty)
  -v, --version                                Print version and exit
  -h, --help                                   Show this message
```

## Detailed info

### --inaln

These are fasta files output from SINA aligner.  See [this wiki page](https://github.com/mooreryan/ZetaHunter/wiki/Input-files) for more information.

### --outdir

All ZetaHunter output will be in the folder specified here.

### --threads

Some parts of ZetaHunter can take advantage of multiple CPUs.  For those steps, specify the number of processors to use with this option.

### --db-otu-info

This file will have info about the sequence in ZH's gold database.  If you wanted to use ZH for something other than Zetaproteobacteria (e.g., OP3...see [here](https://github.com/mooreryan/ZetaHunter_examples)), you would need to make this file yourself and specify it with this argument.

### --mask

The mask used by ZH.  It is a fasta file with an alignment, but instead of nucleotides, it has a `*` character indicating columns of the alignment to be included in the mask.  We provide one of these for Zetaproteobacteria classification.