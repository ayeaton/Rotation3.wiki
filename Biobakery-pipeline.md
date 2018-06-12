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

