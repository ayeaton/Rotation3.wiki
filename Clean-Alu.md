The purpose of this project was to detect the retrotransposon Alu. 

Here is what I [did:](../tree/master/alu_pipeline)

First, I gathered the necessary data. 

* The RNA-seq data from TCGA. I received the Ovarian and Breast data from Xuya. The data corresponded to samples used in the CPTAC study. I also downloaded 15 paired tumor and normal samples (total of 30 samples). 
* The gtf files and the fasta files were downloaded from UCSC

Second, I created a gtf file containing both the genes from hg38, as well as Alu from hg38. Alu positions for hg38 were found using repeat masker. I just downloaded the final output from UCSC genome browser. I will find links and files later. Don't forget.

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

Then I [sorted the bam files](../tree/master/alu_pipeline/sort_bam.sh)

I checked how long the reads were out of curiosity.
```
samtools view test.bam | awk '{print length($10)}' | head -1000 | sort -u

```

They were 75 bp long. It would have been nice if they were longer, but what are you going to do. 

These samples were thankfully both sequenced with paired end reads. I converted the sorted [bam files to fastq files](../tree/master/alu_pipeline/bamtofastq.sh). 

Then I start aligning using STAR. I align using 2-pass mapping. The first pass is to collect the splice junctions found, maybe there are novel ones. Then the second pass is to map using those found splice junctions. 
So first, I create a [star index](../tree/master/alu_pipeline/create_index1.sh). Then I [align using that index](../tree/master/alu_pipeline/create_index1.sh). For every sample, there is a file with the splice junctions found. I concatenate all of these files into one, and use it in the [creation of the next index](../tree/master/alu_pipeline/create_index2.sh). Then, I [align using this index](../tree/master/alu_pipeline/align2.sh). The outputs are aligned bam files for each sample. 

Before I go into the Alu specific portion of the pipeline, let me write about the parameters used in the star alignment. 

These are the parameters I used:
```
toolpath/STAR --genomeDir $star_index_path --readFilesIn /ifs/home/ay1392/ROT3/fastq/$fastq --runThreadN 4 --outFilterMultimapScoreRange 1 --outFilterMultimapNmax 10 \
        --outFilterMismatchNmax 10 --alignIntronMax 500000 --alignMatesGapMax 1000000 --sjdbScore 2 --alignSJDBoverhangMin 1 \
        --genomeLoad NoSharedMemory --readFilesCommand cat --outFilterMatchNminOverLread 0.66 --outFilterScoreMinOverLread 0.6 \
        --runRNGseed 777 --outMultimapperOrder Random --outSAMmultNmax 1 
        --sjdbOverhang 100 --outSAMstrandField intronMotif --outSAMtype None --outSAMmode None  --outFileNamePrefix $outputpath

```
