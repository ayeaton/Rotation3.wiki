Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. 

I created a database from the uniprot_human.fa file. I used blastp to find proteins with high homology to LINE1. 

```
blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "6 qacc sacc pident nident qcovs evalue" -out LINE1vuniprot_7.txt
```
![percent_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_init.png)

![num_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/Hist_num_ident_init.png)

![query coverage](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_init.png)

It looks like a good cutoff might be around 45 for both percent and number identity, and 65 for query coverage. 

The resulting set of proteins have less than 45 identical matches are less than 45% identical. I had thought about just using a cutoff for percent identity, but for larger proteins a lower percent can still result in large numbers of identical matches. 

![percent_ident_fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_fin.png)
![num_ident-fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_num_ident_fin.png)
![query coverage fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_query_coverage_fin.png)

I removed 148 unique proteins. 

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
                <file format="peptide" URL="/ifs/data/proteomics/projects/Anna/pipeline_current/filtered_uniprot_human.fa" />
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
