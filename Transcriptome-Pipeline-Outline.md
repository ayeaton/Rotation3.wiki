**I started with BAM files**

BAM files are binary versions of SAM files. SAM files are tab delimited files that store nucleotide sequence alignments. 
BAM files should be sorted and indexed. The index file for BAM files have the same name as the BAM file, but end in .BAI. 
samtools is a program that deals with SAM and BAM files. 

**I created a bed file that had the genomic locations of Alu**

**I used Zuojian's pipeline to extract reads that mapped to the regions in the bed file above**
