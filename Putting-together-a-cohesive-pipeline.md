# Description of the pipeline

This pipeline takes the scripts I got from Xuya and executes them in one command. However, there are a few things that must be done before we get there. First, an explanation of the structure of the pipeline. 

  
# Tutorial

## Step 1: The database

Proteomics analysis rely heavily on databases. The default database is the ensembl_human_37.70 database. 

# TODO: I havent learned how to write XML yet. I will re write the taxonomy.xml with the correct filepaths and incorporate new databases. At this step, also have the pipeline run setup.sh to concat and make one liner and pickle

## Step 2: The parameters file
The parameters used in this pipeline are specified in parameters.txt. Do not change the names of the parameters and do not delete any parameters. The value of specific parameters may be blank. It is a tab separated file. Please keep it that way. 

# TODO: Add parameters for the first Xtandem run: The modifications 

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
## Step 3: The steps file 

The steps file dictates the steps the parameters will run. For steps that depend on previous steps the pipeline 
holds the job until the previous step is finished, and checks to make sure that the error files for the previous step are empty before deploying the next step. 

Here, the whole pipeline will be run
```
run_XTandem.sh
run_parse_XTandem.sh
run_mgf_selector.sh
run_combine_ident.quant.sh
combine_fractions.sh
run_pgxPassign_protein.sh
```

Here, only the last step will be run if the combinefractions error file is empty. 
```
run_pgxPassign_protein.sh
```

