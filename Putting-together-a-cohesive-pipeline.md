# Description of the pipeline

This pipeline takes the scripts I got from Xuya and executes them in one command. However, there are a few things that must be done before we get there. First, an explanation of the structure of the pipeline. 

  
# Tutorial

## Step 1: The database

Proteomics analysis rely heavily on databases. The default database is the ensembl_human_37.70 database. 

# TODO: I havent dynamically changed the path of the default fasta files or the taxon labels

### Augmenting the database

If you would like to add to the database, you must add fasta files to the taxonomy.xml file. Remember the file paths to those fast files. You will add them to the parameters file in the next step. 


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
## Step 1: The parameters file
The parameters used in this pipeline are specified in parameters.txt. Do not change the names of the parameters and do not delete any parameters. The value of specific parameters may be blank. It is a tab separated file. Please keep it that way. 

```
taxon_label     ensembl_human_37_70_pipeline
mz_error        20
platform        iTRAQ4
min_intensity   1000
min_reporters   2
path    /ifs/home/ay1392/prot_test
pipeline_path   /ifs/home/ay1392/Proteomics_pipeline/new
database_path1  /ifs/home/ay1392/ROT3/dasheen_mosaic.fasta
database_path2  /ifs/home/ay1392/ROT3/murine_osteosarcoma_v.fasta
database_path3  /ifs/home/ay1392/ROT3/fujinami_sarcoma.fasta
database_path4  
database_path5  
database_path6  
```



