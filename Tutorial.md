# Tutorial: using nanomonsv to obtain somatic structural variation

## Preparation

### Tumor and matched control data

1. SRA からシーケンスデータをダウンロード

まず、サンプルシーケンスデータを準備します。

今回は Sequence Read Archives (SRA) に登録されている以下プロジェクトのデータをダウンロードして使用します。

プロジェクト: https://www.ncbi.nlm.nih.gov/bioproject/PRJDB10898

 - [COLO829 (RunID: DRR258589, file size: 55.4GByte)](https://www.ncbi.nlm.nih.gov/sra?LinkName=biosample_sra&from_uid=17049460)
 - [COLO829BL (RunID: DRR258590, file size: 49.7GByte)](https://www.ncbi.nlm.nih.gov/sra?LinkName=biosample_sra&from_uid=17049461)

SRA に登録されているデータを扱うために [SRA-toolkit](https://github.com/ncbi/sra-tools) というツール群を使用します。

今回はDocker imageを使用して、シーケンスデータをダウンロードします。

その他インストール方法は以下を参照してください。
https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit

docker の場合は以下のコマンドを使用します。
```
mkdir $PWD/fastq/DRR258589
docker run -t --rm -v $PWD/fastq:/fastq:rw ncbi/sra-tools:3.0.0 fasterq-dump -e 2 -p -O /fastq DRR258589

mkdir $PWD/fastq/DRR258590
docker run -t --rm -v $PWD/fastq:/fastq:rw ncbi/sra-tools:3.0.0 fasterq-dump -e 2 -p -O /fastq DRR258590
```

singularity の場合は以下のコマンドを使用します。
```
mkdir $PWD/image
singularity pull $PWD/image/sra-tools_3.0.0.sif docker://ncbi/sra-tools:3.0.0

mkdir $PWD/fastq/DRR258589
singularity exec $PWD/image/sra-tools_3.0.0.sif fasterq-dump -e 6 -p -O $PWD/fastq DRR258589

mkdir $PWD/fastq/DRR258590
singularity exec $PWD/image/sra-tools_3.0.0.sif fasterq-dump -e 6 -p -O $PWD/fastq DRR258590
```

2. アラインメント

以下コマンドを使用してリファレンスをダウンロードします。

```
wget https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta -O $PWD/reference/Homo_sapiens_assembly38.fasta
wget https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta.fai -O $PWD/reference/Homo_sapiens_assembly38.fasta.fai
```

minimap2 によるアラインメントを行います。
```
singularity pull $PWD/image/nanomonsv_v0.5.0.sif docker://friend1ws/nanomonsv:v0.5.0

mkdir -p $PWD/bam/COLO829/
minimap2 -ax map-ont -t 8 -p 0.1 $PWD/reference/Homo_sapiens_assembly38.fasta $PWD/fastq/COLO829/ | samtools view -Shb > $PWD/bam/COLO829/COLO829.unsorted.bam
```

samtoolsによるソートを行います。
```
samtools sort -@ 8 -m 2G $PWD/bam/COLO829/COLO829.unsorted.bam -o $PWD/bam/COLO829/COLO829.bam
samtools index $PWD/bam/COLO829/COLO829.bam
```

不要ファイルを削除します。
```
rm $PWD/bam/COLO829/COLO829.unsorted.bam
rm -r $PWD/fastq/COLO829/
```

COLO829BL も同様にしてアラインメントしてください。


### Control panel

We prepared a control panel that has been created using the 30 Nanopore sequencing data from the Human Pangenome Reference Consortium, which you can download by the following command:
```
wget https://ncc-gap-pub.s3.ap-northeast-1.amazonaws.com/nanomonsv/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control.tar.gz -O $PWD/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control.tar.gz
```

This control panel is made by aligning 30 Nanopore sequencing data to the GRCh38 reference genome (obtained from here) with minimap2 version 2.24. When you use these control panels and publish, do not forget to credit to HPRC!

## parse stage

```
singularity pull $PWD/image/nanomonsv_v0.5.0.sif docker://friend1ws/nanomonsv:v0.5.0

singularity exec $PWD/image/nanomonsv_v0.5.0.sif \
  nanomonsv parse \
    $PWD/bam/COLO829.bam \
    $PWD/output/COLO829/COLO829

singularity exec $PWD/image/nanomonsv_v0.5.0.sif \
  nanomonsv parse \
    $PWD/bam/COLO829BL.bam \
    $PWD/output/COLO829BL/COLO829BL
```

## get stage

```
singularity exec $PWD/image/nanomonsv_v0.5.0.sif \
  nanomonsv \
    get \
    $PWD/output/COLO829/COLO829 \
    $PWD/bam/COLO829.bam \
    $PWD/reference/Homo_sapiens_assembly38.fasta \
    --control_prefix $PWD/output/COLO829BL/COLO829BL \
    --control_bam $PWD/output/COLO829BL/COLO829BL.bam \
    --processes 8 \
    --single_bnd \
    --use_racon \
    --control_panel_prefix $PWD/control_panel/hprc_year1_data_freeze_nanopore_minimap2_2_24_merge_control
```
