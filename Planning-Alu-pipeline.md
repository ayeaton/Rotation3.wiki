## 1. I created a gtf file containing both ALU and genes from hg38

```
#!/bin/bash
#$ -S /bin/bash

grep "AluY" repeats2.gtf > aluY.gtf
grep "AluYa5" repeats2.gtf > aluYa5.gtf
grep "AluYa8" repeats2.gtf > aluYa8.gtf
grep "AluYb8a" repeats2.gtf > aluYb8a.gtf
grep "AluSx" repeats2.gtf > aluSx.gtf
grep "AluSg" repeats2.gtf >aluSg.gtf

cat hg38_genes_ref2.gtf aluY.gtf aluYa5.gtf aluYa8.gtf aluYb8a.gtf aluSx.gtf aluSg.gtf > hg38_genes_Alu.gtf
```

## 2. I got the necessary fasta files

**I did this wrong initially. I only need hg38.fa**
The fasta files for each alu element was compiled from the consensus sequence from https://www.nature.com/articles/nrg798. 

I only used elements where I had both .fa and .gtf. 

aluY
aluYa5
aluYa8
aluSg
aluSx

## 3.  sort bam files 

```
#!/bin/bash
#$ -S /bin/bash

module load samtools
module load java/1.8
module load jre/1.8

bamf=TCGA-13-1482-01A-01R-1565-13_rnaseq.bam
pathbam=/ifs/data/proteomics/projects/Anna/Retrotransp-transcription/Ovarian/aluY/BAM 
pathout=/ifs/home/ay1392/ROT3/sortedBAM

sortbampre=${bamf/%.bam/.sort}
samtools sort $pathbam/$bamf $pathout/$sortbampre
```


## 4. convert sorted bams to fastq

```
#!/bin/bash
#$ -S /bin/bash

module load samtools

sampleprefix=$(echo $bamfile | rev | cut -d'/' -f1 | rev)
samtools fastq $bamfile > $outputfolder/$sampleprefix.fastq
```

## 5. Generate genome/index file in STAR

```
#!/bin/bash
#$ -S /bin/bash

module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/home/ay1392/ROT3/star

aluY_fasta=/ifs/home/ay1392/ROT3/aluY.fa
aluYa5_fasta=/ifs/home/ay1392/ROT3/aluYa5.fa
aluYa8_fasta=/ifs/home/ay1392/ROT3/aluYa8.fa
aluSg_fasta=/ifs/home/ay1392/ROT3/aluSg.fa
aluSx_fasta=/ifs/home/ay1392/ROT3/aluSx.fa
hg38_genome=/ifs/home/ay1392/ROT3/hg38_genome.fa

genes_alu_gtf=/ifs/home/ay1392/hg37_genes_Alu.gtf

$toolpath/STAR --runMode genomeGenerate --genomeDir $star_index_path --genomeFastaFiles "$hg38_genome" "$aluY_fasta" "$aluYa5_fasta" "$aluYa8_fasta" "$aluSg_fasta" "$aluSx_fasta"  --sjdbOverhang 100 --sjdbGTFfile "$genes_alu_gtf" --runThreadN 8
```

## 6. Align reads to this index

```
#!/bin/bash
#$ -S /bin/bash


module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/home/ay1392/ROT3/star
#sample=$1
path=/ifs/home/ay1392/ROT3/
fastq=$1
outputpath=/ifs/home/ay1392/ROT3/align_1.$fastq

$toolpath/STAR --genomeDir $star_index_path --readFilesIn /ifs/home/ay1392/ROT3/fastq/$fastq --runThreadN 4 --outFilterMultimapScoreRange 1 --outFilterMultimapNmax 20 \
        --outFilterMismatchNmax 10 --alignIntronMax 500000 --alignMatesGapMax 1000000 --sjdbScore 2 --alignSJDBoverhangMin 1 \
        --genomeLoad NoSharedMemory --readFilesCommand cat --outFilterMatchNminOverLread 0.33 --outFilterScoreMinOverLread 0.33 \
        --sjdbOverhang 100 --outSAMstrandField intronMotif --outSAMtype None --outSAMmode None  --outFileNamePrefix $outputpath
```

### Then concatenate the splice out puts

```
cat *SJ.out.tab > align_1_all_SJ.out.tab

```

## 7. Using splice junction information from step 6, concat and recreate an index 


```
#!/bin/bash
#$ -S /bin/bash

module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/home/ay1392/ROT3/star
path=/ifs/home/ay1392/ROT3/align_1_all_SJ.out.tab
outputpath=/ifs/home/ay1392/ROT3/star_2

aluY_fasta=/ifs/home/ay1392/ROT3/files_in_use/aluY.fa
aluYa5_fasta=/ifs/home/ay1392/ROT3/files_in_use/aluYa5.fa
aluYa8_fasta=/ifs/home/ay1392/ROT3/files_in_use/aluYa8.fa
aluSg_fasta=/ifs/home/ay1392/ROT3/files_in_use/aluSg.fa
aluSx_fasta=/ifs/home/ay1392/ROT3/files_in_use/aluSx.fa
hg38_genome=/ifs/home/ay1392/ROT3/files_in_use/hg38.fa

genes_alu_gtf=/ifs/home/ay1392/ROT3/files_in_use/hg38_genes_Alu.gtf

$toolpath/STAR --runMode genomeGenerate --genomeDir $outputpath --genomeFastaFiles "$hg38_genome" "$aluY_fasta" "$aluYa5_fasta" "$aluYa8_fasta" "$aluSg_fasta" "$aluSx_fasta"  --sjdbOverhang 100 \
        --runThreadN 2 --sjdbFileChrStartEnd $path
recreate_index.sh (END) 

```

## 8. Align read using this new index 

## 9. use HTSeq to quantify

## 10. for Alus that have more than some cutoff aligned, go to sitepro step in the cistrome pipeline on galaxy and determine if it should be kept or not. 

## 11. The output is the quantification of all annotated genes, and Alu that pass both thresholds