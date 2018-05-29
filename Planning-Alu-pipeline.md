## 1. I created a gtf file containing both ALU and genes from hg37

repeats2.gtf was a gtf from repeat masker. hg37_genes_ref2.gtf is the hg37 gtf

```
#!/bin/bash
#$ -S /bin/bash

grep "AluY" repeats2.gtf > aluY.gtf
grep "AluYa5" repeats2.gtf > aluYa5.gtf
grep "AluYa8" repeats2.gtf > aluYa8.gtf
grep "AluYb8a" repeats2.gtf > aluYb8a.gtf
grep "AluSx" repeats2.gtf > aluSx.gtf
grep "AluSg" repeats2.gtf >aluSg.gtf

cat hg37_genes_ref2.gtf aluY.gtf aluYa5.gtf aluYa8.gtf aluYb8a.gtf aluSx.gtf aluSg.gtf > hg37_genes_Alu.gtf
```

## 2. I got the necessary fasta files

The fasta files for each alu element was compiled from the consensus sequence from that paper I had open yesterday but cant find right at this moment. I named the alu elements to match the GTF file names. 

I only used elements where I had both .fa and .gtf. 




## 2. Generate genome/index file in STAR

```

```

## sort bam files like in Xuya's pipeline

## 2. convert sorted bams to fastq

## 3. create index with all the Alus and the human genome

## 4. run the steps Xuya did but I dont quite understand

## 5. use HTSeq to quantify

## 6. for Alus that have more than some cutoff aligned, go to sitepro step in the cistrome pipeline on galaxy and determine if it should be kept or not. 

## 7. The output is the quantification of all annotated genes, and Alu that pass both thresholds