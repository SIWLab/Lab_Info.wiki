## Why do we want to age the insertions of LTRs?

LTR-RTs are a case where we can exploit biology to provide insight into larger processes. LTR-RTs are a class of retrotransposon with long terminal repeats, which are identical upon insertion at the beginning and end of the TE's sequence. Over time, mutations accumulate in these terminal repeats, roughly following a molecular clock. This allows us to more or less count the differences between the two LTRs of a LTR-RT, and calculate the time (in generations ago) it was inserted. If we do this for all LTR-RTs in a genome, we get a distribution of insertion times, and shifts in this distribution can tell us about the history of TE activity and/or selective pressures against TEs in our favourite species or between species.

## The general steps

I'll go through the steps and why we do them, following the methods of [Hu et al. 2011](https://www.nature.com/ng/journal/v43/n5/full/ng.807.html#an1) and [Slotte et al. 2013](http://www.nature.com/ng/journal/v45/n7/full/ng.2669.html).

The pipeline is fairly simple: find the LTR-RTs, get the sequence of the LTR pairs for each element, locally align the pairs to each other, trim the hanging ends, count the differences and calculate the date. The detailed steps are as follows

#### Obtaining the LTR-RTs

Luckily there's a bit of software that does this for us, with high accuracy: [LTRharvest](http://www.zbh.uni-hamburg.de/fileadmin/gi/LTRharvest/ltrharvestman.pdf), which you'll need to have installed the [GenomeTools package](http://genometools.org/tools/gt_ltrharvest.html) to use.

LTRharvest works in two steps. The first is to generate a series of lookup tables which it uses to run the meat of the program. You can run this with 
```
gt suffixerator -db <path-to-fasta> -indexname <name-of-species> -tis -suf -lcp -des -sds -dna
```
