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

Single breakend SVs could be identified even using short-read sequencing data (e.g., by [GRIDSS2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02423-x)). However, we believe that long-read sequences could be 


# How nanomonsv identifies single breakend SVs?



