I am using Proteomics data from Ovarian cancer. The data was made available by the [CPTAC](https://cptac-data-portal.georgetown.edu/cptac/s/S020) consortium. The data was in mgf (mascot generic format) where each MS/MS dataset is a pair of mass and intensity values. [Here](http://www.matrixscience.com/help/data_file_help.html)

In each file, there are 4 samples because the Mass spec was done with iTRAQ4. Each sample was labelled with a unique identifier and run through the mass spec. 

I used X!Tandem to analyze the mgf files. The output is an XML file. I then use Xuya's code to parse through the output of X!Tandem. 

XML stands for eXtensible Markup Language. 

I identify the proteins in the MS/MS, and then change the naming. Then I quantify the MS/MS and then merge with the identified proteins. 