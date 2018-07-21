Xuya's LINE1 on uniprot database

Xuya grepped the words "retrotransposon" from the uniprot database and then gave the results to me. I used blastp to find proteins with high homology to LINE1. 

```
blastp -query LINE1_ORF_FINAL_DB_112617.fasta -subject uniprot_human.fa -outfmt 6 -out LINE1vuniprot_1.txt

blastp -db uniprot_human.fa -query LINE1_ORF_FINAL_DB_112617.fasta -outfmt "7 qacc sacc
nident pident evalue" -out LINE1vuniprot_3.txt
```