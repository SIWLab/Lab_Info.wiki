[STAR](https://github.com/alexdobin/STAR) is a very useful splice-aware alignment tool for RNA sequence data. It takes in sequencing reads in fastq format, aligns them to a reference genome in a 2-step process, and outputs a .sam or .bam file for downstream uses (e.g. expression analyses, variant calling, etc). The guide below is not comprehensive, do read through their main github page and relevant parts of the [documentation](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) before running! 

## Installation
STAR is fairly easy to install in your own directory. See the STAR [github](https://github.com/alexdobin/STAR).

Already installed in:
- `/ohta1/apps/STAR-master/bin/Linux_x86_64_static` - version STAR_2.5.2b (not the latest)
- `/ohta1/bianca.sacchi/bin/STAR-2.7.10a/bin/Linux_x86_64_static/STAR` - a more recent build

## Pre-processing steps
If your sequence data is fresh off the press, double check whether adapter trimming and quality control has been performed. FastQC is a fast and easy way to check your fastqs - more details on preprocessing [here](https://bioinformatics-core-shared-training.github.io/cruk-summer-school-2020/Introduction/Preprocessing/practicals/P1_Preprocessing.html). 

## Step 1: creating a genome index

This step only needs to be performed once per reference genome. It's a good idea to create a descriptive name for this directory to avoid mixing up different genome versions.
```
STAR --runThreadN 4 --runMode genomeGenerate \
--genomeDir /path/to/genome/directory \
--genomeFastaFiles /path/to/reference/fasta \
```
STAR only needs a fasta file for this step, however if you have a genome annotation in gtf format you can include it by adding `--sjdbGTFfile /path/to/gtf/file`. This is optional but can improve how splice junctions are handled. In current versions of STAR the gtf can be added later on in the mapping step instead.  

## Step 2: mapping reads to the reference genome
This step takes fastq files as input and outputs a .bam file. You can specify output as .sam but that takes up a lot of space and there's not much reason to do that. The example below each sample has a _R1.fastq.gaz file and a _R2.fastq.gz file,the reads in R1 are pairs of the reads in R2. Double check whether you have paired- or single-end data before starting.
```
STAR --genomeDir ${genome} \
--readFilesIn /ohta1/felix.beaudry/rawSequence/RNAseq/josh/pop/$i\R1_clean.fastq.gz \
/ohta1/felix.beaudry/rawSequence/RNAseq/josh/pop/$i\R2_clean.fastq.gz \
--readFilesCommand zcat \
--twopassMode Basic \
--twopass1readsN -1 \
--outFileNamePrefix ../data/star_hap1/${i}_hap1 \
--outSAMtype BAM SortedByCoordinate \
--runThreadN 16
```



