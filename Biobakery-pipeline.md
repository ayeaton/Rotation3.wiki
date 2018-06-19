I got a yml file from Cooper to set up the environments for biobakery correctly. Kelly Ruggles let me have access to her directories on Phoenix so I can run biobakery. 
source activate wms_workflow


I will first run Metaphlan to get the taxa in order to create a database for the proteomics pipeline. 
Then I will run HuMaNn2 to get gene abundance info. I can use this info to look at how the transcript correlates with the proteome (provided I find anything) 

```
/ifs/home/ay1392/metaphlan/merge_meta_tables.py *_metaphlan2.txt > merged_abundance_table.txt
```


```
grep -E "(s__)|(^ID)" merged_abundance_table.txt | grep -v "t__" | sed 's/^.*s__//g' > merged_abundance_table_species.txt
```


## Knead data
This is the step where the algorithm maps to human, and keeps those reads that don't map to human. 



## Metaphlan 

Metaphlan uses a database of around one million unique clade specific marker genes, identified from 17,000 reference genomes 


## I ran both steps, and got an abundance table out. There were 49 taxa that were identified. COLON

```
Rothia_unclassified"                                      "Propionibacterium_acnes"                                 
 [3] "Gardnerella_vaginalis"                                    "Atopobium_vaginae"                                       
 [5] "Odoribacter_unclassified"                                 "Parabacteroides_unclassified"                            
 [7] "Prevotella_amnii"                                         "Prevotella_oris"                                         
 [9] "Prevotella_timonensis"                                    "Clostridium_clostridioforme"                             
[11] "Clostridium_symbiosum"                                    "Parvimonas_unclassified"                                 
[13] "Ruminococcus_torques"                                     "Peptostreptococcus_unclassified"                         
[15] "Subdoligranulum_unclassified"                             "Fusobacterium_nucleatum"                                 
[17] "Leptotrichia_unclassified"                                "Rhodopseudomonas_unclassified"                           
[19] "Burkholderia_unclassified"                                "Comamonas_unclassified"                                  
[21] "Desulfovibrio_desulfuricans"                              "Campylobacter_ureolyticus"                               
[23] "Escherichia_coli"                                         "Escherichia_unclassified"                                
[25] "Enhydrobacter_aerosaccus"                                 "Pseudomonas_unclassified"                                
[27] "Treponema_maltophilum"                                    "Treponema_socranskii"                                    
[29] "Saccharomyces_cerevisiae"                                 "C2likevirus_unclassified"                                
[31] "Propionibacterium_phage_P100_A"                           "Propionibacterium_phage_P104A"                           
[33] "Propionibacterium_phage_PAD20"                            "Roseolovirus_unclassified"                               
[35] "Human_adenovirus_D"                                       "Bombyx_mori_nucleopolyhedrovirus"                        
[37] "Oryza_sativa_endornavirus"                                "Orthohepadnavirus_unclassified"                          
[39] "Calla_lily_latent_virus"                                  "Dasheen_mosaic_virus"                                    
[41] "Pepper_mottle_virus"                                      "Soybean_mosaic_virus"                                    
[43] "Watermelon_mosaic_virus"                                  "Avian_carcinoma_virus"                                   
[45] "Fujinami_sarcoma_virus"                                   "Murine_osteosarcoma_virus"                               
[47] "Tomato_mosaic_virus"                                      "Begomovirus_associated_DNA_III"                          
[49] "Tomato_yellow_leaf_curl_Vietnam_virus_satellite_DNA_beta"
```

I could find proteins for most of them using uniprot. I couldnt find six of them. 

```
c2likevirus
roseolovirus
bombyx_mori_nucleopolyhedrovirus
orthohepadnavirus
avian carcinoma virus
begomovirus_associated_DNA_III
```




* c2likevirus is a genus of viruses in the family Siphoviridae. Bacteria are the natural host. One of the species is Lactococcus phage. so I used that. 

* roseolovirus is a genus of viruses in the order Herpesvirales. Humans are the natural host. HHV-6 is one of the species so I used that. 

* bombyx_mori_nucleopolyhedrovirus is a baculovirus that infects silkworms. What. I found it in uniprot actually

* orthohepadnavirus is a genus of viruses in the family Hepadnaviridae. Humans and mammals are natural hosts. I used Hep B

* avian carcinoma virus selected proteins by hand

* begomovirus_associated_DNA_III is a satellite nucleic acid. I wont find proteins

**FOR COLON I DID NOT REMOVE UNCLASSIFIED PROTEINS**


## From Ovarian
```
[1] "Micrococcus_luteus"             "Rothia_dentocariosa"           
 [3] "Rothia_unclassified"            "Propionibacterium_acnes"       
 [5] "Propionibacterium_granulosum"   "Gardnerella_vaginalis"         
 [7] "Riemerella_unclassified"        "Sphingobacterium_unclassified" 
 [9] "Deinococcus_unclassified"       "Bacillus_pumilus"              
[11] "Staphylococcus_caprae_capitis"  "Staphylococcus_hominis"        
[13] "Aerococcus_viridans"            "Weissella_unclassified"        
[15] "Streptococcus_salivarius"       "Streptococcus_sanguinis"       
[17] "Finegoldia_magna"               "Peptoniphilus_rhinitidis"      
[19] "Veillonella_unclassified"       "Caulobacter_unclassified"      
[21] "Rhodospirillum_unclassified"    "Ralstonia_unclassified"        
[23] "Thiomonas_unclassified"         "Comamonas_unclassified"        
[25] "Neisseria_flavescens"           "Neisseria_meningitidis"        
[27] "Neisseria_unclassified"         "Enterobacter_cloacae"          
[29] "Escherichia_coli"               "Escherichia_unclassified"      
[31] "Proteus_mirabilis"              "Halomonas_unclassified"        
[33] "Acinetobacter_johnsonii"        "Acinetobacter_junii"           
[35] "Acinetobacter_lwoffii"          "Acinetobacter_unclassified"    
[37] "Acinetobacter_ursingii"         "Enhydrobacter_aerosaccus"      
[39] "Pseudomonas_alcaliphila"        "Pseudomonas_mendocina"         
[41] "Pseudomonas_unclassified"       "Pseudoxanthomonas_unclassified"
[43] "Stenotrophomonas_maltophilia"   "Eimeria_tenella"               
[45] "Eremothecium_unclassified"      "C2likevirus_unclassified"      
[47] "Propionibacterium_phage_P100_A" "Propionibacterium_phage_PAS50" 
[49] "Human_adenovirus_B"             "Human_adenovirus_D"            
[51] "Dasheen_mosaic_virus"           "Avian_myelocytomatosis_virus"  
[53] "Murine_osteosarcoma_virus"      "Porcine_type_C_oncovirus"      
```

Cant find John cunningham virus,  in ncbi for taxa tree


Propionibacterium_granulosum is the same as Cutibacterium granulosum

Peptoniphilus Rhinitis nothing fror this guy

## I am removing al unclassified and putative proteins in the first run. Then I will include them all. 

