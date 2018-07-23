Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. 

I created a database from the uniprot_human.fa file. I used blastp to find proteins with high homology to LINE1. 

```
blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "6 qacc sacc pident nident evalue" -out LINE1vuniprot_5.txt
```
![percent_ident_init](https://github.com/ayeaton/Rotation3/tree/master/wiki_images/hist_percent_ident_init.png)

[[https://github.com/ayeaton/Rotation3/tree/master/wiki_images/hist_percent_ident_init.png|alt=percent_ident_init]]