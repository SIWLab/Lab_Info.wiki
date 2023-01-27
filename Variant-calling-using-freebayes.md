[Freebayes](https://github.com/freebayes/freebayes) is a haplotype-based bayesian variant caller. In its most simple form the only input required is a reference fasta file and one or more .bam files aligned to the same reference; the output is a .vcf file containing a list of SNPs/indels for each sample. Running freebayes on a small number of samples can be quite quick depending on genome size, coverage, repeat content, etc. Obtaining a gvcf (all sites in the genome, including invariant ones) is more time consuming. It can be parallelized to speed things up considerably. See the documentation or enter `freebayes --help` in the terminal for more details. 

```
## basic example
freebayes -f ref.fa aln.bam >var.vcf
## with more parameters

