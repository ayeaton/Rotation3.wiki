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

I did this wrong initially. I only need hg38.fa

## 3.  sort bam files 

The internet said always sort your bam files. 

I used this code:

samtools view test.bam | awk '{print length($10)}' | head -1000 | sort -u 

to get read length. it was 75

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

fastq are paired end reads.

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

$toolpath/STAR --genomeDir $star_index_path --readFilesIn /ifs/home/ay1392/ROT3/fastq/$fastq --runThreadN 4 --outFilterMultimapScoreRange 1 --outFilterMultimapNmax 10 \
        --outFilterMismatchNmax 10 --alignIntronMax 500000 --alignMatesGapMax 1000000 --sjdbScore 2 --alignSJDBoverhangMin 1 \
        --genomeLoad NoSharedMemory --readFilesCommand cat --outFilterMatchNminOverLread 0.66 --outFilterScoreMinOverLread 0.6 \
        --runRNGseed 777 --outMultimapperOrder Random --outSAMmultNmax 1 
        --sjdbOverhang 100 --outSAMstrandField intronMotif --outSAMtype None --outSAMmode None  --outFileNamePrefix $outputpath



```
--outFilterMultimapScoreRange
default: 1
int: the score range below the maximum score for multimapping alignments

--outFilterMultimapNmax
default: 10
int: read alignments will be output only if the read maps fewer than this value,
otherwise no alignments will be output

--outFilterMismatchNmax
default: 10
int: alignment will be output only if it has fewer mismatches than this value

--alignIntronMax
default: 0
maximum intron size, if 0, max intron size will be determined by
(2ˆwinBinNbits)*winAnchorDistNbins

--alignMatesGapMax
default: 0
maximum gap between two mates, if 0, max intron gap will be determined by
(2ˆwinBinNbits)*winAnchorDistNbins

--sjdbScore 2
int: extra alignment score for alignmets that cross database junctions

--alignSJDBoverhangMin
default: 3
int>0: minimum overhang (i.e. block size) for annotated (sjdb) spliced
alignments

--readFilesCommand
default: -
string(s): command line to execute for each of the input file. This command
should generate FASTA or FASTQ text and send it to stdout

--outFilterMatchNminOverLread
default: 0.66
float: outFilterMatchNmin normalized to read length (sum of mates’ lengths
for paired-end reads)

--outFilterScoreMinOverLread
default: 0.66
float: outFilterScoreMin normalized to read length (sum of mates’ lengths for
paired-end reads)

--sjdbOverhang
default: 0
int>=0: length of the donor/acceptor sequence on each side of the junctions,
ideally = (mate length - 1)
if =0, splice junction database is not used
sjdbScore 2
int: extra alignment score for alignmets that cross database junctions

--outSAMstrandField
default: None
string: Cufflinks-like strand field flag
None
not used
intronMotif
strand derived from the intron motif. Reads with inconsistent and/or
non-canonical introns are filtered out.

--runRNGseed
default: 777
int: random number generator seed.

-outMultimapperOrder
default: Old 2.4
string: order of multimapping alignments in the output files
Old 2.4
quasi-random order used before 2.5.0
Random
random order of alignments for each multi-mapper. Read mates
(pairs) are always adjacent, all alignment for each read stay together.
This option will become default in the future releases.

--outSAMmultNmax
default: -1
int: max number of multiple alignments for a read that will be output to the
SAM/BAM files.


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

hg38_genome=/ifs/home/ay1392/ROT3/files_in_use/hg38.fa

genes_alu_gtf=/ifs/home/ay1392/ROT3/files_in_use/hg38_genes_Alu.gtf

$toolpath/STAR --runMode genomeGenerate --genomeDir $outputpath --genomeFastaFiles "$hg38_genome" "$aluY_fasta" "$aluYa5_fasta" "$aluYa8_fasta" "$aluSg_fasta" "$aluSx_fasta"  --sjdbOverhang 100 \
        --runThreadN 2 --sjdbFileChrStartEnd $path
recreate_index.sh (END) 

```

## 8. Align read using this new index 


## filter out orpahns

samtools view -b -f 0x2 Aligned.out.bam > Aligned.PEonly.bam

## 9. use HTSeq to quantify

## get bigwig

```
bedtools genomecov -bga -ibam /ifs/data/proteomics/projects/Anna/Retrotransp-transcription/Ovarian/aluY/BAM/TCGA-24-1436-01A-01R-1566-13_rnaseq.bam > TCGA-24-1436-01A-01R-1566-13_rnaseq.bedgraph

```

```
LC_COLLATE=C sort -k1,1 -k2,2n TCGA-24-1436-01A-01R-1566-13_rnaseq.bedgraph > TCGA-24-1436-01A-01R-1566-13_rnaseq_sorted.bedgraph
```
```
bedGraphToBigWig TCGA-24-1436-01A-01R-1566-13_rnaseq_sorted.bedgraph hg18.chrom.sizes TCGA-24-1436-01A-01R-1566-13_rnaseq_sorted.bigwig
```

```
bedtools intersect -wb -a coverage.bdg -b transcripts.bed

```
remove chr
```
cat alu_meat350.bed | sed 's/^chr//' > alu_meat350_nchr.bed
```


```
gtf2bed < alu.gtf > alu.bed

```

```
 grep -vE "(random|chrU|alt|Un)" alu_flank_startwindowb.bed > alu_flank_startwindowb_clean.bed
```

```
sed 's/^/chr/' alu_flank_startwindowb_clean.bed > alu_flank_startwindowb_clean.bed
```

```
paste alu_startwindow_b_inter.bed alu_mid_b_inter.bed alu_endwindow_b_inter.bed| awk '{print $1 $4 
```

```
awk '{print $0, $5 "-" $6}' alu_mid_b_inter.bed > test
```

```
sort -n -k22 pasted.bed > pasted_sort.bed
```

## cleaned

get alu.bed
```
gtf2bed < alu.gtf > alu.bed
```

This is what is looks like
```
chr1    39623   39924   AluSx   2292.000000     +       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup21"; 
chr1    90920   91213   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24"; 
chr1    94819   95080   AluY    1886.000000     -       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup25"; 
chr1    101821  102122  AluSx   2124.000000     +       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup22"; 
chr1    121269  121565  AluY    2565.000000     -       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup26"; 
chr1    129382  129675  AluSx   1924.000000     -       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup23"; 
chr1    129998  130313  AluSg   2171.000000     +       hg38_rmsk       exon    .       gene_id "AluSg"; transcript_id "AluSg_dup6"; 
chr1    134065  134374  AluSg   2065.000000     -       hg38_rmsk       exon    .       gene_id "AluSg"; transcript_id "AluSg_dup7"; 
chr1    147161  147431  AluSx   1872.000000     +       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup24"; 
chr1    175165  175478  AluSx   2396.000000     +       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup25"; 
chr1    259773  260073  AluY    2411.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup27"; 
chr1    267497  267793  AluY    2496.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup28";
```

run add_flanks.bash
```
while IFS=$'\t' read chr start end alu score strand source type dot geneIDtranscID unused; do 
        start_window=$((start - 200))
        end_window=$((end + 200)) 

        echo 0
        echo $start
        echo $start_window
        echo $end
        echo $end_window
        echo 0

        echo -e "$chr\t$start_window\t$start\t$alu\t$score\t$strand\t$source\t$type\t$dot\t$geneIDtranscID" >> /ifs/home/ay1392/ROT3/files_in_use/alu_leading_flank350.bed
        echo -e "$chr\t$start\t$end\t$alu\t$score\t$strand\t$source\t$type\t$dot\t$geneIDtranscID" >> /ifs/home/ay1392/ROT3/files_in_use/alu_meat350.bed
        echo -e "$chr\t$end\t$end_window\t$alu\t$score\t$strand\t$source\t$type\t$dot\t$geneIDtranscID" >> /ifs/home/ay1392/ROT3/files_in_use/alu_trailing_flank350.bed
        echo -e "$chr\t$start_window\t$end_window\t$alu\t$score\t$strand\t$source\t$type\t$dot\t$geneIDtranscID" >> /ifs/home/ay1392/ROT3/files_in_use/alu_arch350.bed

done < /ifs/home/ay1392/ROT3/files_in_use/alu_new.bed
```

Remove alt, and random etc 

```
grep -vE "(random|chrU|alt|Un)" alu_flank_startwindowb.bed > alu_flank_startwindowb_clean.bed
```

Intersect each position start, mid, end, with the bam file

```
bedtools intersect -wb -a coverage.bam -b transcripts.bed
```

paste the chr and range together using combine_columns.bash

```
awk '{print $0, $5 "-" $6}' alu_mid_b_inter.bed > test
```

Then get averages for reads within the window using collapse_dupelicate.bahs

```
awk '
    NR>1{
        arr[$18]   += $4
        count[$18] += 1
        chr[$18] = $5
        start[$18] = $6
        end[$18] = $7
        alu[$18] = $8
        alu_sub[$18] = $17
        
    }
    END{
        for (a in arr) {
            print chr[a] "      " start[a] "    " end[a] "      " alu[a] "      " alu_sub[a] "  " a "   " arr[a] / count[a] > "collapsed_mid.bed"
        }
    }
' alu_mid_comb.bed
```

Then resort by chr and pos using sort.bahs

```
sort -k1,1 -k2,2n collapsed_startwindow.bed > alu_startwindow_comb_sort.bed
sort -k1,1 -k2,2n collapsed_endwindow.bed > alu_endwindow_comb_sort.bed
sort -k1,1 -k2,2n collapsed_mid.bed > alu_mid_comb_sort.bed
```

Then use paste.bash to paste the three togehter

```
paste alu_startwindow_comb_sort.bed alu_mid_comb_sort.bed alu_startwindow_comb_sort.bed|awk '{ \
if($21 == 0)  
        print $1 "      " $2 "  " $3 "  " \
        $4 "    " $5 "  " $6 "  " $7 "  " $8 "  "$9 "   " $10 " " $11 " " $12 " " $13 " " $14 " "$15 "  " $16 " "$17 "  " $18 " " $19 " " $20 " " $21 " " $14 > "pasted2.bed" ;
else
        print $1 "      " $2 "  " $3 "  " \
        $4 "    " $5 "  " $6 "  " $7 "  " $8 "  "$9 "   " $10 " " $11 " " $12 " " $13 " " $14 " "$15 "  " $16 " "$17 "  " $18 " " $19 " " $20 " " $21 " " $14/(($7 + $21)/2) > "pasted2.bed" ;
}'  

```

Then sort by entry 22

```
sort -k22 X > Y
```


## 10. for Alus that have more than some cutoff aligned, go to sitepro step in the cistrome pipeline on galaxy and determine if it should be kept or not. 

## 11. The output is the quantification of all annotated genes, and Alu that pass both thresholds