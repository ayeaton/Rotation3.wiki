### Background

I will not be using this pipeline in the end, because of complications with Alu transcription. Active Alu elements are transcribed by RNA pol III. Alu can be found in gene regions and be transcribed by RNA Pol II as part of a longer mRNA and not be retro-transcriptionally active. This pipeline measures all Alu elements at the mRNA level. That would be troublesome, because not all of what I measure is truly retro-transpositionally active. I will use a method published by Giorgio Dieci instead. 


Giorgio Dieci has actually created a pipeline to deal with this issue for Alu elements. He has written several papers on it, [here](http://www.mdpi.com/2311-553X/3/1/15), and [here](https://www.ncbi.nlm.nih.gov/pubmed/25550429). I have looked for code relating to his newest method (2017), but I can't find it. I found that he, his collaborator on the 2014 paper, and others, are actively working on a project to study [pan-cancer alu expression](https://www.researchgate.net/project/Pan-Cancer-analysis-of-Alu-retrotransposon-expression). 

I decided to drop the idea of studying Alu as the main focus for my rotation because there is a whole group working on it, and they have a more advanced method now, and the proteomics wouldn't really confer any advantage to a study that I did. 

However, after I saw one of Xuya's talks about her work with LINE1, I became intrigued again, so I will try to use Giorgio Dieci's 2014 method to look at Alu expression in Breast versus Ovarian cancer. Xuya showed that in the transcriptome space, LINE1 ORF1 and ORF2 were at relatively equal levels in Breast. However, in Ovarian, there were significantly more LINE1 ORF2 detected than ORF1. ( If I remember correctly) . This made me question whether there might be an increase in SINE (Alu) activity in Ovarian versus Breast. Alu hijacks LINE1 ORF2 machinery but not ORF1. Though if I remember correctly, in the proteomic space, more ORF2 was detected in breast than in Ovarian. David attributed that to deeper proteomics done on the Breast than in Ovarian. Anyways, I have decided to look at Alu really quickly. That pipeline is on a different page. 

## These are all Xuya Wang's scripts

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
The output is *.sorted.bam

**Take these .sorted.bam files and convert them to fast q files**

```bash
sampleprefix=$(echo $bamfile | rev | cut -d'/' -f1 | rev)
samtools fastq $bamfile > $outputfolder/$sampleprefix.fastq
```

**I will be using STAR to align the reads, so I created an index file for the Alu reads**

```bash
module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=$1
line1_fasta=/ifs/home/ay1392/ROT3/aluY.fa
line1_gtf=/ifs/home/ay1392/ROT3/aluY.gtf

$toolpath/STAR --runMode genomeGenerate --genomeDir $star_index_path --genomeFastaFiles $line1_fasta --sjdbOverhang 100 --sjdbGTFfile $line1_gtf --runThreadN 8
```

**Get splice junctions of the Alu**

Alu doesn't have any protein coding mRNA, but it has functional regions that I annotated as exons. 

```bash
module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/data/proteomics/projects/Anna/Retrotransp-transcription/star_ind/AluY/star_ind
sample=$1
path=$2
fastq=$3
outputpath=$4

$toolpath/STAR --genomeDir $star_index_path --readFilesIn $fastq --runThreadN 4 --outFilterMultimapScoreRange 1 --outFilterMultimapNmax 20 --outFilterMismatchNmax 10 --alignIntronMax 500000 --alignMatesGapMax 1000000 --sjdbScore 2 --alignSJDBoverhangMin 1 --genomeLoad NoSharedMemory --readFilesCommand cat --outFilterMatchNminOverLread 0.33 --outFilterScoreMinOverLread 0.33 --sjdbOverhang 100 --outSAMstrandField intronMotif --outSAMtype None --outSAMmode None  --outFileNamePrefix $outputpath
```

**Generate genome from the Alu**

```bash
module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/data/proteomics/projects/Anna/Retrotransp-transcription/star_ind/AluY/star_ind
sample=$1
path=$2
outputpath=$3
reference=/ifs/data/proteomics/projects/Xuya/TCGA_RNASeq/bowtie2_line1_index/genome.fa

$toolpath/STAR --runMode genomeGenerate --genomeDir $outputpath --genomeFastaFiles $reference --sjdbOverhang 100 --runThreadN 2 --sjdbFileChrStartEnd $path/REALIGN.BAM.L1Hs.noSplicing.Star/$1/$1.SJ.out.tab
```


**Map to genome**

```bash
module load star/2.4.5a
toolpath=/local/apps/star/2.4.5a/bin/Linux_x86_64
star_index_path=/ifs/data/proteomics/projects/Anna/Retrotransp-transcription/star_ind/AluY/star_ind
sample=$1
path=$2
outputpath=$3
fastq=$4

$toolpath/STAR --genomeDir $outputpath --readFilesIn $fastq --runThreadN 2 --outFilterMultimapScoreRange 1 --outFilterMultimapNmax 20 --outFilterMismatchNmax 1 --alignIntronMax 500000 --alignMatesGapMax 1000000 --sjdbScore 2 --alignSJDBoverhangMin 1 --genomeLoad NoSharedMemory --limitBAMsortRAM 0 --readFilesCommand cat --outFilterMatchNminOverLread 0.33 --outFilterScoreMinOverLread 0.33 --sjdbOverhang 100 --outSAMstrandField intronMotif --outSAMattributes NH HI NM MD AS XS --outSAMunmapped Within --outSAMtype BAM SortedByCoordinate --outSAMheaderHD @HD VN:1.4 --outFileNamePrefix $outputpath/$sample.

```

**Count transcripts that aligned**

```bash
module load samtools
module load igenomes
inputbam=$1  ##input bam is the realigned LINE1 BAM
path=$2
gtf=/ifs/home/ay1392/ROT3/aluY.gtf

samtools view -F 4 $inputbam | htseq-count -m intersection-nonempty -i gene_id -r pos -s no - $gtf >$path/HTSeqCount_line1/$sample.line1.htseq.counts
echo $sample
```