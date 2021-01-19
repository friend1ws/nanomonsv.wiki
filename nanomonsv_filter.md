# How to filter nanomonsv results

nanomonsv in its current form generate many possible duplicated SVs and possible false positives.
Here, we describe the source of duplicates and false positives we are aware of and provide how to use our in-house script for marking them. Some of these 

## Apparent rearrangements that are in fact the same as the insertion in the other record.


## When two insertions are close together

In this case, the two insertions are in fact coming from the same insertion. Sometimes, the alignment tool can split the insertion into two parts. In many cases, nanomonsv can remove the split insertion in the later filtering step. However, occasionally, it seems that nanomonsv sometimes calls both the genuine insertion and the part of the split insertion. Therefore, we recommend to filter one insertion (whose insert sequence length is shorter) when two insertions that are in close proximity are called.

3. 
