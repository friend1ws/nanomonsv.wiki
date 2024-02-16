# Tutorial: using juncmut to obtain splicing junction associated variant

## Preparation

### System requirements

 - CPU: 8vCPUs
 - Memory: 12GByte RAM
 - Free space: 50GByte

### Pull singularity images

Use the following command to pull the required singularity images.

```
mkdir $PWD/image
singularity pull $PWD/image/star_0.3.0.sif docker://aokad/sra-toolkit:2.11.0
singularity pull $PWD/image/star_0.3.0.sif docker://gcatworkflow/star:0.3.0
singularity pull $PWD/image/juncmut_v0.5.5.sif docker://aokad/juncmut:v0.5.5
```

### Download reference files

Use the following command to download the reference.

```
mkdir $PWD/reference
wget https://storage.googleapis.com/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta \
  -O $PWD/reference/Homo_sapiens_assembly38.fasta
wget https://storage.googleapis.com/genomics-public-data/resources/broad/hg38/v0/Homo_sapiens_assembly38.fasta.fai \
  -O $PWD/reference/Homo_sapiens_assembly38.fasta.fai
```

Next, create STAR index file.

```
mkdir $PWD/reference/hg38/v0_star-2.7.9a_gencode-40
wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_40/GRCh37_mapping/gencode.v40lift37.annotation.gtf.gz
gzip -dv ./gencode.v40lift37.annotation.gtf.gz

STAR \
--runThreadN 8 \
--runMode genomeGenerate \
--genomeDir /path/to/reference/hg38/v0_star-2.7.9a_gencode-40 \
--genomeFastaFiles /path/to/reference/hg38/v0/Homo_sapiens_assembly38.fasta \
--sjdbGTFfile ./gencode.v40lift37.annotation.gtf \
--sjdbOverhang 100
```

### RNA data