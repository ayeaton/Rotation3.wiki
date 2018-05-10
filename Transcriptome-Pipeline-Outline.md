**I started with BAM files**

BAM files are binary versions of SAM files. SAM files are tab delimited files that store nucleotide sequence alignments. 
BAM files should be sorted and indexed. The index file for BAM files have the same name as the BAM file, but end in .BAI. 
samtools is a program that deals with SAM and BAM files. 

**I created a bed file that had the genomic locations of Alu**

**I used Zuojian's pipeline to extract reads that mapped to the regions in the bed file above**

```bash
module load samtools
module load java/1.8
module load jre/1.8

bamf=$1
pathbam=$2 ###whole path with no '/' at the end
reg=$3 ###bed file 
pathreg=$4 ####whole path to bed file with no '/' at the end
threshmis=4 ###suggested by Zuojian

sortbampre=${bamf/%.bam/.sort}
samtools sort $pathbam/$bamf $pathbam/$sortbampre
if [ $? == 0 ]; then
	java -classpath sam-1.112.jar:. ExtractSubsetOfRNAseqBAMBasedOnBedFile $pathbam $pathreg $sortbampre.bam $reg $threshmis
	if [ $? == 0 ]; then
		rm -rf $pathbam/$sortbampre.bam
	else 
  	echo 'failed-run'
	fi
else 
  echo 'failed-run'
fi
```
The output is ***.sorted.bam

**Take these ***.sorted.bam files and convert them to fast q files**

```bash
sampleprefix=$(echo $bamfile | rev | cut -d'/' -f1 | rev)
samtools fastq $bamfile > $outputfolder/$sampleprefix.fastq
```

