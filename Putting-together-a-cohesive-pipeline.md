# Description of the pipeline

This pipeline takes the scripts I got from Xuya and executes them in one command. However, there are a few things that must be done before we get there. First, an explanation of the structure of the pipeline. 

  
# Tutorial

## Step 1: The database

Proteomics analysis rely heavily on databases. The default database is the ensembl_human_37.70 database. 

# TODO: I havent dynamically changed the home of the default fasta files 

### Augmenting the database

If you would like to add to the database, you must add fasta files to the taxonomy.xml file. 


The default taxonomy.xml file
```
<?xml version="1.0"?>
<bioml label="x! taxon-to-file matching list">
        <taxon label="ensembl_human_37_70_orf0_orf1_orf2_pipeline">
   
                <file format="peptide" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/proteome.fasta" />
                <file format="mod" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/mods.xml" />
                <file format="saps" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/saps.xml" />
                
                <file format="peptide" URL="/ifs/data/proteomics/tcga/databases/crap/proteome.fasta" />
                <file format="mod" URL="/ifs/data/proteomics/tcga/databases/crap/crap_mod.xml" />
                <file format="saps" URL="/ifs/data/proteomics/tcga/databases/crap/crap_saps.xml" />
                
        </taxon>
</bioml>
        
```

example of an augmented taxonomy.xml file. I had added some viral protein sequences to the database
```
<?xml version="1.0"?>
<bioml label="x! taxon-to-file matching list">
        <taxon label="ensembl_human_37_70_orf0_orf1_orf2_pipeline">
        
                <file format="peptide" URL="/ifs/home/ay1392/dasheen_mosaic.fasta" />
                <file format="peptide" URL="/ifs/home/ay1392/fujinami_sarcoma.fasta" />
                <file format="peptide" URL="/ifs/home/ay1392/murine_osteosarcoma_v.fasta" />
                

                <file format="peptide" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/proteome.fasta" />
                <file format="mod" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/mods.xml" />
                <file format="saps" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/saps.xml" />
                
                <file format="peptide" URL="/ifs/data/proteomics/tcga/databases/crap/proteome.fasta" />
                <file format="mod" URL="/ifs/data/proteomics/tcga/databases/crap/crap_mod.xml" />
                <file format="saps" URL="/ifs/data/proteomics/tcga/databases/crap/crap_saps.xml" />
                
        </taxon>
</bioml>
       
```

