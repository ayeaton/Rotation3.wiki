# Description of the pipeline

This pipeline takes the scripts I got from Xuya and executes them in a few simple commands. 

# Walk through pipeline

# WHY DOES IT NOT WAIT FOR ALL mgf* ONLY WAITS FOR THE FIRST ONE


## Step 1: The database

Proteomics analyses rely heavily on databases. The default database in this pipeline is the ensembl_human_37.70 database. The first step is to create the taxonomy.xml file which will be used by X!Tandem to identify proteins. Additional databases may be added by providing their paths to the write_taxonomy.sh script. 

# maybe have the parameters run from the parameters.txrt. but I havent figured out how to pass the database paths correctly yet 

**run write_taxonomy.sh script**
```
qsub write_taxonomy.sh $taxon_label $path_to_pipeline $path_to_additional_database1 $path_to_additional_database2 $path_to_additional_database4 etc
```

## Step 2: The parameters file
The parameters used in this pipeline are specified in parameters.txt. Do not change the names of the parameters and do not delete any parameters. The value of specific parameters may be blank. It is a tab separated file. 

# TODO: Add parameters for the first Xtandem run: The modifications 

```
taxon_label     ensembl_human_37_70
mz_error        20
platform        iTRAQ4
min_intensity   1000
min_reporters   2
path    /ifs/home/ay1392/prot_test
pipeline_path   /ifs/home/ay1392/Proteomics_pipeline/new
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

