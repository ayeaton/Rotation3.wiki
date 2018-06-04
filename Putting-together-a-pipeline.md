# Description of the pipeline

This pipeline takes the scripts I got from Xuya Wang and executes them in a few simple commands. 

## Step 1: The **parameters.txt** file
The parameters used in this pipeline are specified in parameters.txt. Do not change the names of the parameters and do not delete any parameters. The value of specific parameters may be blank. It is a tab separated file. 

```
taxon_label     ensembl_human_37_70
mz_error        20
precursor_mass_error_ppm        20
fragment_mass_error_ppm 20
platform        iTRAQ4
min_intensity   1000
min_reporters   2
fixed_mods      '"57.021464@C,57.021464@U,144.102063@[,144.102063@K"'
potential_mods  '"15.994915@M"'
path    /ifs/home/ay1392/prot_test
pipeline_path   /ifs/home/ay1392/Proteomics_pipeline/new
database_path1  /ifs/home/ay1392/ROT3/dasheen_mosaic.fasta
database_path2  /ifs/home/ay1392/ROT3/fujinami_sarcoma.fasta 
database_path2  /ifs/home/ay1392/ROT3/murine_osteosarcoma_v.fasta
database_path3
database_path4
database_path5
database_path6
```

* taxon_label is used as an identifier by tandem to identify the taxonomy.xml file
* mz_error is used by mgf_selector
* precursor_mass_error_ppm  is used by Xtandem
* fragment_mass_error_ppm is used by Xtandem
* platform specifies the platform. The only option is iTRAQ4 because of the combine.identify.quant.a.R script only takes iTRAQ4
* min_intensity is used by mgf_selector
* min_reporters is used by mgf_selector
* fixed_mods is used by Xtandem
* potential_mods is used by Xtandem
* path specifies path to data. Within this directory there should be multiple directories containing mgf files
* pipeline_path specifies path to the pipeline
* database_path1-6 specifies path to any additional databases 
 

## Step 2: The **steps.txt** file 

The steps file dictates the steps the parameters will run. For steps that depend on previous steps, the pipeline 
holds the job until the previous step is finished, and checks to make sure that the error files for the previous step are empty before deploying the next step. 

Due to a lag in submitting jobs on the cluster, sometimes the jobs wouldn't submit in the correct order. I made the pipeline pause in between some steps to try to prevent that from happening.

Here, the whole pipeline will be run

```
write_taxonomy.sh
set_up.sh
makePGxindex.sh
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

## Warnings

### It is important that the taxonomy.xml file and the and the Xtandem script have the same taxon_label. 
If there are funky errors or the t.xml files aren't being created at the Xtandem/ parseXtandem steps, check the output files within each taxon_label* directory. 

### If there are funky errors like module file for 'local' not found, the script might be running on GPU. Try running it again ( I will look further into pushing to cpu all the time)