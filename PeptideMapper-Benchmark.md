For the following benchmark, we are using an Intel(R) Xeon(R) 2.80GHz quad core desktop computer with 16GB RAM. Remark that only one core is used for the performance tests, since the task of mapping independent peptides against a proteome is embarrassingly parallel where the computation time can almost be devided by the number of used cores.

## Datasets and Properties ##

Yeast:
  * size: 6721 Proteins, 3025143 AAs
  * fixed modifications:
  * variable modifications:
  * fragment tolerance: 0.02Da

Mouse:
  * size: 16813 Proteins, 9474758 AAs
  * fixed modifications: Cabamidomethylation of C
  * variable modifications:
  * fragment tolerance: 0.02Da

Human:
  * size: 20207 Proteins, 11326153 AAs
  * fixed modifications: Cabamidomethylation of C, Oxydation of M
  * variable modifications:
  * fragment tolerance: 0.02Da

Metaproteomics [1]:
  * size: 83721 Proteins, 13851427 AAs
  * fixed modifications: Cabamidomethylation of C, Oxydation of M, Acetylation of K
  * variable modifications: Acetylation of peptide N-term, Pyrolidone from Q, Pyrolidone from E
  * fragment tolerance: 0.5Da

All UniProt Proteomes:
  * size: 551705 Proteins, 197114987 AAs
  * fixed modifications: Cabamidomethylation of C, Oxydation of M
  * variable modifications: Acetylation of K
  * fragment tolerance: 0.02Da


## Results ##
| Data sets peptides      | 1k [s] | 10k [s] | 100k [s] | 1M [s] |
| ------------- |:------:| :-----:| :-----:| :-----:|
| Yeast | 0.041 | 0.206 | 1.385 | 12.018 | 7.028 |
| Mouse | 0.057 |0.313 | 2.291 |19.49 |
| Human | 0.056 | 0.403 | 2.297 | 21.35 | \\
| Metagenomics | 0.058 | 0.262 | 2.094 | 17.71 | \\
| All Proteomes | 0.119 | 0.643 | 6.270 | 62.20 | \\

[1] [Crappé et al: Nucleic Acids Research. 2014.](http://nar.oxfordjournals.org/content/43/5/e29.long)