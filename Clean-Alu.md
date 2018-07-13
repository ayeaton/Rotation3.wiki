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
So first, I create a [star index](../tree/master/alu_pipeline/create_index1.sh). Then I [align using that index](../tree/master/alu_pipeline/create_index1.sh). For every sample, there is a file with the splice junctions found. I concatenate all of these files into one, and use it in the [creation of the next index](../tree/master/alu_pipeline/create_index2.sh). Then, I [align using this index](../tree/master/alu_pipeline/align2.sh). The outputs are aligned bam files for each sample. Then I quantify genes using [HTSeq](../tree/master/alu_pipeline/HTSeq_run.sh). I create a text file containing the file names of the HTSeq outputs. 

```
ls *HTSEQ.out > files_HTSEQ.txt
```

and run this [R script](../tree/master/alu_pipeline/merge_HTSeq.R) to merge all of them together. 


Before I go into the Alu specific portion of the pipeline, let me write about the parameters used in the star alignment. 

These are the parameters I used:
```
toolpath/STAR --genomeDir $star_index_path \
--readFilesIn /ifs/home/ay1392/ROT3/fastq/$fastq \
--runThreadN 4 --outFilterMultimapScoreRange 1 \
--outFilterMultimapNmax 1 or 10\
--outFilterMismatchNmax 1 0r 3\
--alignIntronMax 500000 \
--alignMatesGapMax 1000000 \
--sjdbScore 2 \
--alignSJDBoverhangMin 1 \
--genomeLoad NoSharedMemory \
--readFilesCommand cat \
--outFilterMatchNminOverLread 0.66 \
--outFilterScoreMinOverLread 0.6 \
--runRNGseed 777 \
--outMultimapperOrder Random \
--outSAMmultNmax 1 \
--sjdbOverhang 100 \
--outSAMstrandField intronMotif \
--outSAMtype None \
--outSAMmode None  \
--outFileNamePrefix $outputpath

```
--outFilterMultimapScoreRange default: 1 int: the score range below the maximum score for multimapping alignments

--outFilterMultimapNmax default: 10 int: read alignments will be output only if the read maps fewer than this value, otherwise no alignments will be output

--outFilterMismatchNmax default: 10 int: alignment will be output only if it has fewer mismatches than this value

--alignIntronMax default: 0 maximum intron size, if 0, max intron size will be determined by (2ˆwinBinNbits)*winAnchorDistNbins

--alignMatesGapMax default: 0 maximum gap between two mates, if 0, max intron gap will be determined by (2ˆwinBinNbits)*winAnchorDistNbins

--sjdbScore 2 int: extra alignment score for alignmets that cross database junctions

--alignSJDBoverhangMin default: 3 int>0: minimum overhang (i.e. block size) for annotated (sjdb) spliced alignments

--readFilesCommand default: - string(s): command line to execute for each of the input file. This command should generate FASTA or FASTQ text and send it to stdout

--outFilterMatchNminOverLread default: 0.66 float: outFilterMatchNmin normalized to read length (sum of mates’ lengths for paired-end reads)

--outFilterScoreMinOverLread default: 0.66 float: outFilterScoreMin normalized to read length (sum of mates’ lengths for paired-end reads)

--sjdbOverhang default: 0 int>=0: length of the donor/acceptor sequence on each side of the junctions, ideally = (mate length - 1) if =0, splice junction database is not used sjdbScore 2 int: extra alignment score for alignmets that cross database junctions

--outSAMstrandField default: None string: Cufflinks-like strand field flag None not used intronMotif strand derived from the intron motif. Reads with inconsistent and/or non-canonical introns are filtered out.

--runRNGseed default: 777 int: random number generator seed.

-outMultimapperOrder default: Old 2.4 string: order of multimapping alignments in the output files Old 2.4 quasi-random order used before 2.5.0 Random random order of alignments for each multi-mapper. Read mates (pairs) are always adjacent, all alignment for each read stay together. This option will become default in the future releases.

--outSAMmultNmax default: -1 int: max number of multiple alignments for a read that will be output to the SAM/BAM files.



The way I am mapping, I allow reads that map to multiple regions because I figured that Alu is very repetitive and some reads will map to other Alu regions as well. I allow for up to 10 mismatches, it was a default parameter, but I figured that it was okay because I wanted reads to map to Alu and would take a hit in the accuracy of the specific Alu loci as a trade off.

My most recent run was just of the uniquely mapped reads. Then, I filtered the bam file for reads that were longer than 35 base pairs. I used 35 base pairs because that is the minimum number of base pairs to differentiate 7SL rna from Alu rna. I did allow for a certain number of mismatches (1 i think ) but the 35 still holds.

 If I were to do it again, I might reduce this number. However, I am only recording the primary alignment so it doesn't really matter, it does mean that I am getting reads that are not unique, but are the best fit where they lie.  I also use the default parameter for outFilterMatchNminOverLread of 0.66 which means that 66% of the total read (sum of mates) maps. So maybe if one read in the pair is shorter than the other, I will get orphans. But I did not pull out the orphans. 
If I were to do so, I would do it like this:

```
samtools view -b -f 0x2 Aligned.out.bam > Aligned.PEonly.bam
```

On to the Alu specific part.

I created a gtf file of Alu positions in hg38 by "grepping" out the Alus I was interested in: AluY, AluYa5, AluYa8, AluSg, ALuSx. It looks like this:

```
chr1    hg38_rmsk       exon    8388316 8388618 2582.000000     -       .       gene_id "AluY"; transcript_id "AluY"; 
chr1    hg38_rmsk       exon    41942895        41943205        2451.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup1"; 
chr1    hg38_rmsk       exon    218103554       218103843       2478.000000     +       .       gene_id "AluY"; transcript_id "AluY_dup2"; 
chr1    hg38_rmsk       exon    30408564        30408860        2615.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup3"; 
chr1    hg38_rmsk       exon    204472167       204472462       2530.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup4"; 
chr1    hg38_rmsk       exon    232783785       232784094       2602.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup5"; 
chr1    hg38_rmsk       exon    6422432 6422741 2582.000000     +       .       gene_id "AluY"; transcript_id "AluY_dup6"; 
chr1    hg38_rmsk       exon    10747818        10748117        2543.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup7"; 
chr1    hg38_rmsk       exon    11665216        11665554        2185.000000     -       .       gene_id "AluY"; transcript_id "AluY_dup8"; 
```

I then made it a bed file for easier use. 

```
gtf2bed < alu.gtf > alu.bed
```

Then I cleaned the file up. 

```
 grep -vE "(random|chrU|alt|Un)" alu_flank_startwindowb.bed > alu_flank_startwindowb_clean.bed
```

Then I [created three bed files](../tree/master/alu_pipeline/add_flanks.bash). One file recorded the location of the Alu, another file recorded the leading chunk of DNA and another file recorded the trailing chunk of DNA. The length of the leading and trailing flanks can be changed here. I made it 350. 

Then I use the [alu pipeline.](../tree/master/alu_pipeline/alu_pipe.sh). 


The [first step](../tree/master/alu_pipeline/intersect.bash) of the pipeline is to create a bedgraph from the bam file, then to get the number of reads that are found within the Alu segment, the leading segment and the trailing segment. 

The [next step](../tree/master/alu_pipeline/concat.bash) is to concatenate the chr and position as a unique identifier. This makes is easier to compare across samples. 

At this point, the data looks like this:
```
chr    start    end    count    pos_alu    start_alu    end_alu    alu_name     score    strand    source    source    dot    names                                unique_ID
chr1    39924   40274   1       chr1    39924   40274   AluSx   2292.000000     +       hg38_rmsk       exon    .       gene_id "AluSx"; transcript_id "AluSx_dup21";    chr1-39924
chr1    91213   91284   1       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91284   91334   2       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91334   91361   1       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91361   91374   3       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91374   91384   4       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91384   91405   5       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91405   91411   6       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91411   91424   4       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91424   91434   3       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91434   91455   2       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91455   91473   1       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91473   91523   2       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
chr1    91523   91563   1       chr1    91213   91563   AluY    2317.000000     +       hg38_rmsk       exon    .       gene_id "AluY"; transcript_id "AluY_dup24";      chr1-91213
```

There are two alu in the data above. One at chr1 and starts at position 39924. There is only one measurement for that alu. The other one is at chr1 and starts at position 91213. This Alu locus has many read counts associated with it. This has to do with the way I intersected the bed file and the bedgraph file. Basically every time the read count changes over the length of the Alu, it is a new input/line. 

Anyways, for now, I am only concerned with the average across the segment. So I do [this](../tree/master/alu_pipeline/collapse_dupes.bash);for each segment, I check that the length is greater than 300 (for the actual alu segment, not the leading or trailing sequences), and take the average of the reads. 

Then I [sort](../tree/master/alu_pipeline/sort.bash) the files so I can [paste](../tree/master/alu_pipeline/sort.bash) the files from the leading, center alu, and trailing sequences into one. 

The I sort these final files at the [end](../tree/master/alu_pipeline/alu_pipe.sh)

I run all of the code up to this point on all of the samples I have. Then I create a text file containing the files names of the final outputs. 

```
ls *paste_sort.bed > sorted_files.txt
```

Great. Now I move to R to [filter](../tree/master/alu_pipeline/filter_output.R) out the Alu that doesn't match a certain criteria. These number are arbitrary. I don't know how to test a good cutoff. For now, the cutoffs are greater than 20 reads, and greater than 15 fold change between the average read within the Alu segment and the average reads in the flanking segments. 

Then I merge all of these files. I create a text file containing the list of these file names again, and then run this [R script](../tree/master/alu_pipeline/filter_output.R)

Now I have a file with the read counts from Alu. 

In R: I read in the file, force NA to zero, fix the column names, and remove any extra columns. Only keep Alu that are found in more than one sample.  Read in the merged HTSeq file, force NA to zero, fix the gene names to be compatible with the dictionary, change the gene names to understandable gene IDs, remove dupelicates, and fix column names so that they can be merged with the Alu values. 

Combine the HTSeq and Alu values, get the total library counts from this and normalize using EdgeR's calcnormfactors method. Now the counts should be normalized to the libraries. 

Read in LINE1 data from Xuya, visualize, look at correlations and surival. 

Here's what I get: 

![normals versus tumor](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/paired_normal_sep.png)

![](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/Breast_alu__greaterthan1.png)


