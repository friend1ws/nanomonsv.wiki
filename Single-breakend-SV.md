# What's is Single breakend SV?

Usually, structural variations (SVs) are those in which the coordinate and directions of two breakpoints are identified. 
However, there are repeat sequences (such as LINE1, telomere, and centromere sequences), for which references have not been well established. 
When the breakpoints of SVs are in these regions, they are not well represented by the current reference genomes (e.g., GRCh38).

In order to represent some of these SVs, we propose a class of SVs, which we call single breakend SVs and added nanomonsv a novel function to identify them. Single breakend SVs are characterized by the chromosome (Chr), coordinate (Pos), and direction (Dir) of one breakpoint, as well as the contig sequence beyond the breakpoint (Contig). The example of single breakend SVs (minimal essential representation without any annotations) are as follows: 
```
Chr    Pos       Dir       Contig
chr1    150776209       +       TGAATGGAATAATCATTGAACGGAATCGTTTCCATCCGATGATGATTCCATTCGATTCCGTTCAATGATTATTCCATTCGAGTCCATTCGA
chr15   26802064        -       CATTCCCTTCTATTCAACTCGGAATGATTCCATTCCATTCCATTCCATTCCATTCCATTCCATTCCATTCCATTTCGTTCCATTCCATTCT
chr21   41639140        -       AATGAAGCGGGTAAACGGCGGGAGTAACTATGACTCTCTTAAGGTAGCCAAATGCCTCGTCATCTAATTAGTGAGCGCATGAATGGATGAA
chr6    154151473       +       TTCCATTCCATTAAATTTCATTCCATTCCATTCCATTCCTTCCATTTCATTCAACATCCATTCCACTCCAGTCCATTCCATTCGTGTCCAT
```

Single breakend SVs could be identified even using short-read sequencing data (e.g., by [GRIDSS2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02423-x)). 
However, it would be possible to obtain a longer contig sequence beyond the breakpoint, 
thus enabling a more precise understanding of the features SVs.


# Algorithm for detecting and classifying single breakend SVs in nanomonsv?

## Detecting single breakend SVs

![Detection_SBND](https://user-images.githubusercontent.com/2521979/217396765-fa6c5703-83df-4f04-b546-ed3599bd5018.png)

Single breakend SV module for nanomonsv consists of the following four steps. 
1. Parsing: the reads putatively supporting single breakend SVs are extracted from both tumor and matched control BAM files using soft clipping information in the CIGAR strings. 
1. Clustering: the reads from the tumor sample that presumably support the same single breakend SVs are clustered. The candidates are removed if apparent supporting reads are detected in the matched control sample (or non-matched control panel samples when they are available). 
1. Refinement: Gather the soft-clipped part of the reads with 100bp margins inside the breakpoints and generate an error-corrected consensus sequence by two round iterations of all-vs-all alignment by [minimap2](https://github.com/lh3/minimap2) and polishing with [racon](https://github.com/isovic/racon). Then, aligning the consensus sequence to those around the possible breakpoint regions by Smith-Waterman algorithm, we detect single base resolution breakpoints and the consensus sequence after the breakpoint. 
1. Validation: From the breakpoint determined in the previous step and the error-corrected consensus sequence after the breakpoint, we generate the “putative SV segment sequence.” Then, the reads around the breakpoint of putative single breakend SVs are classified into “variant supporting read” or “reference read” for both tumor and matched control. Finally, candidate SVs with >=3 variants supporting reads in the tumor and no variant supporting reads in the matched control sample are kept as the final single breakend SVs. See the Method section for detail. 

## Classification of single breakend SVs
![Classification_SBND](https://user-images.githubusercontent.com/2521979/217397777-ff88b1ef-7b7c-4e26-9587-4c9fce11365b.png)

After removing SVs that share a breakpoint with SVs already detected via Canonical SV module, SVs are basically classified by integrating the alignment of contig sequences to the human reference genome (HG) and the annotation results by RepeatMasker (RM). The right panel shows the typical pattern of an alignment to HG and an annotation result by RM of the contig for each category. L1HS stands for the human LINE-1 (L1) element L1 Homo sapiens (L1Hs).


# How to detect and classify single breakend SVs using nanomonsv?

For identification of single breakend SVs, please add `--single_bnd` and `--use_racon` options in the get function.
Please see the [tutorial page](Tutorial#get-stage) for the example.


