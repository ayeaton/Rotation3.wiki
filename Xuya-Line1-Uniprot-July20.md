Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. 

I created a database from the uniprot_human.fa file. I used blastp to find proteins with high homology to LINE1. 

```
blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "6 qacc sacc pident nident qcovs evalue" -out LINE1vuniprot_7.txt
```
The columns returned by blast are the query info (LINE1 protein), the subject info(protein hit), percent identical, number identical, and query coverage and evalue. 

The output looks like this:
```
LINE1                                                                                   Prot_hit  pident nident
  qcovs  eval
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q7L4P6  28.431  29      30      0.14
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q14746  29.703  30      27      0.26
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q8NF91  23.370  43      53      0.29
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     A4D0S4  23.846  31      55      0.47
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     A4D0S4  21.154  22      55      3.0
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q96B77  43.750  14      9       0.65
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     Q658T7  23.077  18      21      1.2
ORF1p.FLI-L1.1.chr8:134079684-134080697.-1;ORF1p.FLI-L1.29.chr4:59079753-59080766.1     P11277  27.536  19      20      1.3
```

![percent_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_init.png)

![num_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/Hist_num_ident_init.png)

![query coverage](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_init.png)

It looks like a good cutoff might be around 45 for both percent and number identity, and 65 for query coverage. 

The resulting set of proteins have less than 45 identical matches are less than 45% identical. I had thought about just using a cutoff for percent identity, but for larger proteins a lower percent can still result in large numbers of identical matches. 

![percent_ident_fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_fin.png)
![num_ident-fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_num_ident_fin.png)
![query coverage fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_fin.png)


# Proteomics Pipeline

## 1.  Create a proteome.fasta file

Concat the fasta files together
```
cat $pipeline_path/database/filtered_uniprot_human.fa  $pipeline_path/database/crap/proteome.fasta > $pipeline_path/database/proteome_cat.fasta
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
