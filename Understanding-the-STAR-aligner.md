## Generate genome indices

The basic options are:
I need to create a gtf file before hand. Last time I did it by hand. I think I can just merge my GTFs with the standard one
--- I have to grep from the repeat aligner gtf, the specific alus I want because Im not creating a GTF for the alu genome, but for the whole human genome. 


   --runThreadN, --runMode genomeGenerate, --genomeDir, --genomeFastaFiles, --sjdbGTFfile, --sjdbOverhang 
I think I can just add the alu fasta files to an mRNA fasta 
