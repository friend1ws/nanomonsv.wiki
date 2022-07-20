# Tutorial: using nanomonsv to obtain somatic structural variation

## Preparation

### System requirements

 - CPU: 8vCPUs
 - Memory: (ToDo)GByte RAM
 - Free space: (ToDo)

### Download reference files

Use the following command to download the reference.

```
mkdir -p $PWD/reference
wget https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta \
  -O $PWD/reference/Homo_sapiens_assembly38.fasta
wget https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta.fai \
  -O $PWD/reference/Homo_sapiens_assembly38.fasta.fai
```

### Tumor and matched control data

The Oxford Nanopore Sequencing data used in the bioRxiv paper is available through the public sequence repository service (BioProject ID: PRJDB10898):

 - tumor: [COLO829](https://www.ncbi.nlm.nih.gov/sra/DRX248304%5Baccn%5D)
 - control: [COLO829BL](https://www.ncbi.nlm.nih.gov/sra/DRX248305%5Baccn%5D)

[SRA-toolkit](https://github.com/ncbi/sra-tools) is a set of tools for working with data registered in the SRA.

Use the following command to download sequence data.

COLO829
```
mkdir -p $PWD/fastq/COLO829
docker run -t --rm -v $PWD:/work:rw ncbi/sra-tools:3.0.0 fasterq-dump -e 8 -O /work/fastq/COLO829 DRR258589
```

COLO829BL
```
mkdir -p $PWD/fastq/COLO829BL
docker run -t --rm -v $PWD:/work:rw ncbi/sra-tools:3.0.0 fasterq-dump -e 8 -O /work/fastq/COLO829BL DRR258590
```

Next, alignment with minimap2 and sorting with samtools.

COLO829
```
mkdir -p $PWD/bam/COLO829/
docker run -t --rm -v $PWD:/work:rw aokad/minimap2:2.17 sh -c \
  "minimap2 -ax map-ont -t 8 -p 0.1 /work/reference/Homo_sapiens_assembly38.fasta /work/fastq/COLO829/ \
  | samtools view -Shb > /work/bam/COLO829/COLO829.unsorted.bam && \
  samtools sort -@ 8 -m 2G /work/bam/COLO829/COLO829.unsorted.bam -o /work/bam/COLO829/COLO829.bam && \
  samtools index /work/bam/COLO829/COLO829.bam"
```

COLO829BL
```
mkdir -p $PWD/bam/COLO829BL/
docker run -t --rm -v $PWD:/work:rw aokad/minimap2:2.17 sh -c \
  "minimap2 -ax map-ont -t 8 -p 0.1 /work/reference/Homo_sapiens_assembly38.fasta /work/fastq/COLO829BL/ \
  | samtools view -Shb > /work/bam/COLO829BL/COLO829BL.unsorted.bam && \
  samtools sort -@ 8 -m 2G /work/bam/COLO829BL/COLO829BL.unsorted.bam -o /work/bam/COLO829BL/COLO829BL.bam && \
  samtools index /work/bam/COLO829BL/COLO829BL.bam"
```

Remove temporary files.
```
rm -r $PWD/fastq/
rm $PWD/bam/COLO829/COLO829.unsorted.bam
rm $PWD/bam/COLO829BL/COLO829BL.unsorted.bam
```

### Control panel

We prepared a control panel that has been created using the 30 Nanopore sequencing data from the Human Pangenome Reference Consortium, which you can download by the following command:
```
mkdir -p $PWD/control_panel
wget https://ncc-gap-pub.s3.ap-northeast-1.amazonaws.com/nanomonsv/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control.tar.gz -O $PWD/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control.tar.gz
```

This control panel is made by aligning 30 Nanopore sequencing data to the GRCh38 reference genome (obtained from here) with minimap2 version 2.24. When you use these control panels and publish, do not forget to credit to HPRC!

## parse stage

This step parses all the supporting reads of putative somatic SVs.

COLO829
```
docker run -t --rm -v $PWD:/work:rw friend1ws/nanomonsv:v0.5.0 \
  nanomonsv parse \
    /work/bam/COLO829.bam \
    /work/output/COLO829/COLO829
```

COLO829BL
```
docker run -t --rm -v $PWD:/work:rw friend1ws/nanomonsv:v0.5.0 \
  nanomonsv parse \
    /work/bam/COLO829BL.bam \
    /work/output/COLO829BL/COLO829BL
```

After successful completion, you will find supporting reads stratified by deletions, insertions, and rearrangements: 

```
$PWD/output/
    |- COLO829/
    |   |- COLO829.deletion.sorted.bed.gz
    |   |- COLO829.insertion.sorted.bed.gz
    |   |- COLO829.rearrangement.sorted.bedpe.gz
    |   |- COLO829.bp_info.sorted.bed.gz
    |   |- COLO829.bp_info.sorted.bed.gz.tbi
    |
    |- COLO829BL/
        |- COLO829BL.deletion.sorted.bed.gz
        |- {output_prefix}.insertion.sorted.bed.gz
        |- {output_prefix}.rearrangement.sorted.bedpe.gz
        |- {output_prefix}.bp_info.sorted.bed.gz
        |- {output_prefix}.bp_info.sorted.bed.gz.tbi
```

## get stage

This step gets the SV result from the parsed supporting reads data obtained above.

```
docker run -t --rm -v $PWD:/work:rw friend1ws/nanomonsv:v0.5.0 \
  nanomonsv \
    get \
    /work/output/COLO829/COLO829 \
    /work/bam/COLO829.bam \
    /work/reference/Homo_sapiens_assembly38.fasta \
    --control_prefix /work/output/COLO829BL/COLO829BL \
    --control_bam /work/output/COLO829BL/COLO829BL.bam \
    --processes 8 \
    --single_bnd \
    --use_racon \
    --control_panel_prefix /work/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control
```

After successful execution, you will be able to find the result file names as `$PWD/output/COLO829/COLO829.nanomonsv.result.txt`.
