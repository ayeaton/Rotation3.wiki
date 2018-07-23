Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. 

I created a database from the uniprot_human.fa file. I used blastp to find proteins with high homology to LINE1. 

```
blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "6 qacc sacc pident nident evalue" -out LINE1vuniprot_5.txt
```
![percent_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_init.png)

![num_ident_init](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/Hist_num_ident_init.png)

It looks like a good cutoff might be around 45 for both percent and number identity.

The resulting set of proteins have less than 45 identical matches are less than 45% identical. I had thought about just using a cutoff for percent identity, but for larger proteins a lower percent can still result in large numbers of identical matches. 

![percent_ident_fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_percent_ident_fin.png)
![num_ident-fin](https://github.com/ayeaton/Rotation3/blob/master/wiki_images/hist_num_ident_fin.png)


I started with 12371 proteins in the database and ended with 10284. 
