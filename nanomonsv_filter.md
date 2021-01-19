# How to filter nanomonsv results

## Quickstart

We have prepared the [in-house script](https://github.com/friend1ws/nanomonsv/blob/master/misc/post_filter.py) for performing the post-filtering process. 

Usage of this script can be seen as follows:
```
$ python3 misc/post_filter.py -h
```

Try with the [example data](https://www.biorxiv.org/content/10.1101/2020.07.22.214262v1):
```
python3 misc/post_filter.py tests/data/example/COLO829.nanomonsv.result.txt COLO829.nanomonsv.result.filt.txt {path_to_GRCh38_reference_genome}
```

In fact, one of the most effective ways is to remove insertions and deletions confined in simple repeat regions.
For that, the user needs to prepare the bgziped and tabixed simple repeat bed file as follows:
```
wget http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/simpleRepeat.txt.gz   
zcat simpleRepeat.txt.gz | cut -f 2-4 | sort -k1,1 -k2,2n -k3,3n > simpleRepeat.bed   
bgzip -c simpleRepeat.bed > simpleRepeat.bed.gz
tabix -p bed simpleRepeat.bed.gz 
```
Then, 
```
python3 misc/post_filter.py tests/data/example/COLO829.nanomonsv.result.txt COLO829.nanomonsv.result.filt.txt {path_to_GRCh38_reference_genome} --simple_repeat_bed simpleRepeat.bed.gz
```
This will label many records for putative false positives.


## The rationale for filtering

nanomonsv in its current form generates many possible duplicated SVs and possible false positives.
Here, we describe the source of duplicates and false positives we are aware of. In the future, some of these patterns will be removed as standard in nanomonsv.

1. Apparent rearrangements that are in fact the same as the insertion in the other record.

   In this case, the breakpoints of the two structural variations share the same chromosomes and directions, and the positions are close together. These are probabily in fact the same SV, but coming from the different source of supporting read clusters (e.g., cluster consisting of soft-clipping reads, or cluster consisting of deletion represented by CIGAR string). In this case, we remove one of the SVs by the following rules in order of priority from the top:

   - The one with the smaller number of supporting reads.
   - The one with the smaller size of inserted sequences.
   - The one whose first breakpoint coordinate is smaller.
   - The one whose second breakpoint coordinate is smaller. 

2. When two insertions are close together

   In this case, the two insertions are in fact coming from the same insertion. Sometimes, the alignment tool can split the insertion into two parts. In many cases, nanomonsv can remove the split insertion in the later filtering step. However, occasionally, it seems that nanomonsv sometimes calls both the genuine insertion and the part of the split insertion. Therefore, we filter one insertion (whose insert sequence length is shorter) when two insertions that are in close proximity are called.

3. 
