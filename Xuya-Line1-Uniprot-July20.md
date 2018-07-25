Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. 

My code is [here ](https://github.com/ayeaton/Rotation3/blob/master/proteomics/blast_Xuya)

I created a database from the uniprot_human.fa file. 
```
makeblastdb -in uniprot_human.fa -parse_seqids -dbtype prot
```
I used blastp to find proteins with high homology to LINE1. 

```
blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "6 qacc sacc pident nident qcovs evalue" -out LINE1vuniprot_7.txt
```
The columns returned by blast are the query info (LINE1 protein), the subject info(protein hit), percent identical, number identical, and query coverage and evalue. 

The output looks like this:
```
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q7L4P6  28.431  29      30      0.14
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q14746  29.703  30      27      0.26
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q8NF91  23.370  43      53      0.29
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     A4D0S4  23.846  31      55      0.47
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     A4D0S4  21.154  22      55      3.0
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q96B77  43.750  14      9       0.65
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q658T7  23.077  18      21      1.2
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     P11277  27.536  19      20      1.3
```
There are repeated subject proteins(hits) as expected. 

![percent_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_init.png)

![num_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/Hist_num_ident_init.png)

![query coverage](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_init.png)

It looks like a good cutoff might be around 45 for both percent and number identity, and 65 for query coverage. 

The resulting set of proteins have less than 45 identical matches, are less than 45% identical, or have less than 65% query coverage. I removed 238 unique proteins of the 933 proteins in the blast result. 

The proteins I removed had values like this:
```
Line1	match	number_ident	number_ident	cov	eval
L1PA16_ORF2	A0A096LP01	46.154	12	2	4.2
ORF0_196	A0PJY2	54.545	12	28	9.8
ORF0_405	A4D0V7	47.826	11	30	1.2
ORF0_462	A4D0V7	47.826	11	30	7
ORF0_497	A4D0V7	47.826	11	30	7.2
ORF0_529	A4D0V7	47.826	11	30	9.1
ORF2p.FLI-L1.47.chr2:165487919-165491743.1	B5MCY1	37.931	11	2	9
L1PA10_ORF2	B5MCY1	55	11	2	6
L1PA7_ORF1	C9JCN9	47.368	18	11	2.1
L1PA8_ORF1	C9JCN9	42.105	16	11	7.4
L1PA8A_ORF1	C9JCN9	42.5	17	12	1
L1PREC1_ORF1	C9JCN9	44.737	17	11	2.5
ORF0_131	O00425	34.615	9	37	4.8
ORF0_237	O00425	34.615	9	37	7
ORF0_241	O00425	57.143	8	20	6.4
ORF0_486	O00425	26.19	11	59	3.2
ORF0_514	O00425	26.19	11	59	6.6
ORF0_244	O00602	52.381	11	30	8.7
```
A protein was flagged for removal if one of the the hits didn't pass the above mentioned threshold. 

The resulting distributions look like this:

![query fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_fin.png)
![num fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_num_ident_fin.png)
![percent fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_fin.png)

I removed the proteins that didn't pass the threshold from the uniprot_human.fa , and wrote a new fasta file, filtered_uniprot_human2.fa. 

Then, to double check, I created a new database for filtered_uniprot_human2.fa, and blasted the LINE1 database against it. Here is what the distribution of data looks like:

![qcov test](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_qcov_test.png)
![pident test](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_test.png)
![nident test](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_num_ident_test.png)

The outlier is for coverage plot P26378. The evalue is 9.9.

# Proteomics Pipeline

## 1.  Create a proteome.fasta file

Concat the fasta files together
```
cat filtered_uniprot_human2.fa LINE1_ORF_FINAL_DB_112617.fasta crap/proteome.fasta > proteome_cat.fasta
```

#make each entry one line
```
awk '/^>/ {printf("\n%s\n",$0);next; } { printf("%s",$0);} END {printf("\n");}' <$pipeline_path/database/proteome_cat.fasta>$pipeline_path/database/proteome.fasta
```

## 2. Create taxonomy file

```
<?xml version="1.0"?>
<bioml label="x! taxon-to-file matching list">
        <taxon label="filtered_uniprot">
                <file format="peptide" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/database/filtered_uniprot_human2.fa" />
                <file format="peptide" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/database/LINE1" />
                <file format="peptide" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/database/crap/proteome.fasta" />
                <file format="mod" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/database/crap/crap_mod.xml" />
                <file format="saps" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/database/crap/crap_saps.xml" />
        </taxon>
</bioml>

```

## 3. make PGX index
```
python ../code/misc/pgx_index.py /ifs/data/proteomics/projects/Anna/pipeline_current/database

```
