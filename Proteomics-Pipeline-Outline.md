### Background

I decided to look at the microbiome of Ovarian, Breast, and Colon cancer for one of my rotation projects. I wanted to be exposed to some proteogenomic analysis and this is what I came up with. 

Briefly, I (or Cooper) take the fastq files of raw sequencing reads and use the biobakery pipeline. The biobakery pipeline aligns the reads to the human genome, and throws those reads out. Then the pipeline attempts to identify Taxa (Bacterial or Viral) from the reads that are left. 

The output from biobakery is a list of proteins that did not map to Human. These proteins are annotated with the taxa that they probably come from. In the first run, There were only 3 proteins that mapped to a taxa. Each protein mapped to a different taxa, and the taxa were all viral. The rest of the output was proteins with unidentified classification. When we looked these proteins up, they aren't specifically bacterial or viral, they are found in many other organisms. When we search these proteins, the experiments that resulted in their identification is often mammalian. 

I query the proteomic dataset using the taxa and proteins from the biobakery pipeline, as well as taxa shown to be relevant to ovarian (or breast of colon) in the literature. 


### Database clean up

I used uniprot and NCBI to get fasta files for each bacteria, virus or fungus. I used NCBI for the different HPVs because NCBI had more of them. 
I clean the fasta files in R. I make sure the proteins are for the same organism and same strain, I remove dupelicate genes, and convert NCBI to uniprot or vice versa. 

1. create a text file of the fasta files
```
ls > list_Ovarian_fasta.txt
```


### Methods
I am using Proteomics data from Ovarian cancer. The data was made available by the [CPTAC](https://cptac-data-portal.georgetown.edu/cptac/s/S020) consortium. The data was in mgf (mascot generic format) where each MS/MS dataset is a pair of mass and intensity values. [Here](http://www.matrixscience.com/help/data_file_help.html)

In each file, there are 4 samples because the Mass spec was done with iTRAQ4. Each sample was labelled with a unique identifier and run through the mass spec. 



**I start with mgf files**

There are many mgf files for each sample, for different fractionations. The mgf files have many inputs that look like this:

```
BEGIN IONS
TITLE=TCGA_114C_09-1664-01A-01_61-2094-01A-01_25-1312-01A-01_W_JHUZ_20130802_F10.4.4.2
RTINSECONDS=62.2999
PEPMASS=492.272003173828 133277.921875
CHARGE=2+
105.8328018 466.9245910645
114.1103745 11446.3330078125
115.1074066 35258.10546875
116.110733 22680.203125
117.11409 27643.29296875
135.5536041 537.9449462891
136.0758209 1373.7772216797
144.9907837 458.9133605957
145.1074219 6043.3686523438
161.1773834 469.6982727051
161.7126007 508.5034790039
162.1343536 1383.2969970703
176.3778839 464.1133117676
177.0416107 533.8267211914
177.335083 528.3854370117
204.1071777 508.4707336426
214.7367706 586.5541381836
228.1829224 1022.819519043
231.1562805 3037.3781738281
237.2873383 523.0397338867
250.1179962 1024.4183349609
259.151062 10441.6611328125
264.3297119 650.8312988281
278.1117554 2011.0186767578
289.2067871 638.992980957
291.2138977 11524.6962890625
292.2152405 1266.7780761719
301.1948853 590.2281494141
319.6236572 543.5512695313
332.1239319 665.5227661133
347.1893921 541.8154296875
349.1502686 1134.0709228516
354.8971252 501.157409668
361.2575989 594.8551025391
362.2507629 14957.1923828125
363.252655 1394.6240234375
364.1540222 801.4703979492
394.2156067 1199.2281494141
422.213562 2966.7658691406
465.2578735 865.6897583008
473.2834778 2458.7841796875
483.7619019 1135.2645263672
491.2939148 6336.5424804688
491.7655945 1024.0466308594
492.2706299 14936.4443359375
492.7718506 7281.5234375
493.2505493 3225.826171875
552.3873901 511.3819885254
557.0562134 468.2021179199
562.3306274 8729.302734375
563.331665 1919.9490966797
594.3001709 605.8414916992
622.2944336 3470.6079101563
623.2678223 482.0114135742
693.3217773 791.9257202148
696.7952271 473.1840209961
725.3925781 8436.7099609375
726.3979492 1835.2670898438
735.374939 712.696105957
822.4102173 2334.0991210938
839.4367676 19067.830078125
840.4344482 6853.380859375
852.4016113 1299.1883544922
897.2261353 575.5635375977
END IONS
```

**I run Xtandem**

Xuya has a code called qsub_xtandem.pl. I don't understand all of it, but I presume it runs all of the mgf files for each sample to Xtandem, given a set of parameters. 

XTandem is used to find the identity of the peptides in the MS/MS data. 

Out from Xtandem comes a directory that in my case is called ensemble_human_###_date. Within this directory is an input.xml file  and data_t.xml for each mgf file. These XML files look like this (they also follow the BIOML format): 
input xml 

```
<?xml version="1.0"?>
<bioml>
        <note type="input" label="list path, default parameters">/ifs/data/proteomics/projects/Anna/CPTAC/databases/default_input.xml</note>
        <note type="input" label="list path, taxonomy information">/ifs/data/proteomics/projects/Anna/CPTAC/databases/taxonomy.xml</note>
        <note type="input" label="spectrum, fragment monoisotopic mass error">20</note>
        <note type="input" label="spectrum, parent monoisotopic mass error plus">20</note>
        <note type="input" label="spectrum, parent monoisotopic mass error minus">20</note>
        <note type="input" label="spectrum, parent monoisotopic mass isotope error">yes</note>
        <note type="input" label="spectrum, fragment monoisotopic mass error units">ppm</note>
        <note type="input" label="spectrum, parent monoisotopic mass error units">ppm</note>
        <note type="input" label="spectrum, fragment mass type">monoisotopic</note>
                <note type="input" label="residue, modification mass">57.021464@C,57.021464@U,144.102063@[,144.102063@K</note>
        <note type="input" label="residue, potential modification mass">15.994915@M</note>

        <note type="input" label="protein, taxon">ensembl_human_37_70_orf0_orf1_orf2_pipeline</note>
        <note type="input" label="spectrum, path">../TCGA_114C_13-1409-01A-01_24-1416-01A-01_29-1769-01A-01_W_JHUZ_20130522_F23.mgf</note>
        <note type="input" label="output, path">TCGA_114C_13-1409-01A-01_24-1416-01A-01_29-1769-01A-01_W_JHUZ_20130522_F23.xml</note>
</bioml>
```

data_t.xml

```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="tandem-style.xsl"?>
<bioml xmlns:GAML="http://www.bioml.com/gaml/" label="models from '../TCGA_114C_13-1409-01A-01_24-1416-01A-01_29-1769-01A-01_W_JHUZ_20130522_F23.mgf'">
<group id="3920" mh="1239.642626" z="2" rt="1249.6" expect="5.9e-06" label="ENSP00000422784 albumin [Source:HGNC Symbol;Acc:399] (MAP:chr4:74270044+ 79,58,133,212,133,98,130,215,133,98,139,224,133,30,..." type="model" sumI="5.67" maxI="44201.8" fI="442.018" act="0" >
<protein expect="-455.5" id="3920.1" uid="203391" label="ENSP00000422784 albumin [Source:HGNC Symbol;Acc:399] (MAP:chr4:74270044+ 79,58,133,212,133,98,130,215,133,98,139,224,133,30,..." sumI="7.83" >
<note label="description">ENSP00000422784 albumin [Source:HGNC Symbol;Acc:399] (MAP:chr4:74270044+ 79,58,133,212,133,98,130,215,133,98,139,224,133,30, 0,788,2301,4266,5027,5984,7668,9092,10707,11928,13203,13760,15179,16764,)</note>
<file type="peptide" URL="/ifs/data/proteomics/tcga/databases/ensembl_human_37.70/proteome.fasta"/>
<peptide start="1" end="604">
        MKWVTFISLL FLFSSAYSRG VFRRDAHKSE VAHRFKDLGE ENFKALVLIA
        FAQYLQQCPF EDHVKLVNEV TEFAKTCVAD ESAENCDKSL HTLFGDKLCT
        VATLRETYGE MADCCAKQEP ERNECFLQHK DDNPNLPRLV RPEVDVMCTA
        FHDNEETFLK KYLYEIARRH PYFYAPELLF FAKRYKAAFT ECCQAADKAA
        CLLPKLDELR DEGKASSAKQ RLKCASLQKF GERAFKAWAV ARLSQRFPKA
        EFAEVSKLVT DLTKVHTECC HGDLLECADD RADLAKYICE NQDSISSKLK
        ECCEKPLLEK SHCIAEVEND EMPADLPSLA ADFVESKDVC KNYAEAKDVF
        LGMFLYEYAR RHPDYSVVLL LRLAKTYETT LEKCCAAADP HECYAKVFDE
        FKPLVEEPQN LIKQNCELFE QLGEYKFQNA LLVRYTKKVP QVSTPTLVEV
        SRNLGKVGSK CCKHPEAKRM PCAEDYLSVV LNQLCVLHEK TPVSDRVTKC
        CTESLVNRRP CFSALEVDET YVPKEFNAET FTFHADICTL SEKERQIKKQ
        TALVELVKHK PKATKEQLKA VMDDFAAFVE KCCKADDKET CFAEEPTMRI
        RERK
<domain id="3920.1.1" start="37" end="44" expect="5.9e-06" mh="1239.6459" delta="-0.0033" hyperscore="43.1" nextscore="24.6" y_score="12.6" y_ions="7" b_score="11.9" b_ions="7" pre="HRFK" post="ALVL" seq="DLGEENFK" missed_cleavages="0">
<aa type="K" at="44" modified="144.10207" />
<aa type="D" at="37" modified="144.10207" />
</domain>
</peptide>
</protein>
```

at the end of the file, the group is closed as well </group>

**I parse through the xml files**

I use Xuya's code parse_xtandem_scan.pl on the *.t.xml files. The output file is *.t.xml.txt and looks something like this:

```
peptide modifications   charge  expect  scan    intensity       proteins
FKDLGEENFK      144.10207@K2,144.10207@K10,144.10207@F1,0.98402@N8,     3       1.5e-12 6682    2884031.50312661        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000384695,ENSP00000401820,ENSP00000392541
DLGEENFK        144.10207@K8,144.10207@D1,      2       4.3e-06 5089    478630.092322638        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000384695,ENSP00000401820,ENSP00000392541
AFAQYLQQCPFEDHVK        57.02147@C9,144.10207@K16,144.10207@A1, 2       1.0e-15 10272   288403.150312661        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
AFAQYLQQCPFEDHVK        57.02147@C9,144.10207@K16,144.10207@A1, 3       1.0e-15 10266   5888436.55355588        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
AQYLQQCPFEDHVK  57.02147@C7,144.10207@K14,144.10207@A1,0.98402@Q6,      2       1.0e-15 7326    141253.754462276        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
AQYLQQCPFEDHVK  57.02147@C7,144.10207@K14,144.10207@A1,0.98402@Q6,      3       2.6e-12 7274    2454708.91568503        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
YLQQCPFEDHVK    57.02147@C5,144.10207@K12,144.10207@Y1,0.98402@Q4,      3       5.1e-08 7275    1023292.99228075        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        2       3.7e-10 2296    1584893.19246111        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        2       1.0e-15 2808    162181.009735893        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        3       1.3e-05 2372    3090295.43251359        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        3       1.1e-03 2538    2951209.22666638        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        2       4.8e-13 2150    218776.162394955        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        3       1.7e-02 2929    251188.643150958        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        2       1.0e-15 2460    1548816.61891248        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        2       3.0e-12 2959    77624.7116628691        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,    2       1.6e-06 2626    2570395.78276886        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
TCVADESAENCDK   57.02147@C2,57.02147@C11,144.10207@K13,144.10207@T1,0.98402@N10,        3       2.5e-05 2168    691830.970918936        ENSP00000422784,ENSP00000295897,sp_ALBU_HUMAN_,ENSP00000392541
``` 
The file tells you the peptide, the modification on the peptide, the charge of the peptide, the intensity of the peptide and protein name. This name is weird apparently, and must be fixed in a next step

**I parse through the mgf files**

Xuya's mgf_select_reporter.pl  reads in the mgf files and parses through them. The script creates several directories; merged-d20-iTRAQ-1000-2, not-selected-d20-iTRAQ-1000-2 , and selected-d20-iTRAQ-1000-2. I've only been using the outputs in merged-d20-iTRAQ-1000-2. There is a file called merged_selected.txt that looks like this:


```
filename        scan    rt      MS1_intensity   iTRAQ-114       iTRAQ-115       iTRAQ-116       iTRAQ-117       iTRAQ-sum
TCGA_114C_25-1313-01A-01_29-1766-01A-01_24-2261-01A-01_W_JHUZ_20130625_F19.mgf  573     356.271 14363.8291015625        0.110054900640543       0.397564655206395       0.285031039000856       0.207349405152206       14555.8588867188
TCGA_114C_25-1313-01A-01_29-1766-01A-01_24-2261-01A-01_W_JHUZ_20130625_F19.mgf  577     357.336 7698.1396484375 0.102529710405311       0.170334016231757       0.297585751151187       0.429550522211746       10134.8922119142
TCGA_114C_25-1313-01A-01_29-1766-01A-01_24-2261-01A-01_W_JHUZ_20130625_F19.mgf  583     359.343 27611.599609375 0.105126721896316       0.476757679542842       0.251512216122636       0.166603382438206       10681.724609375
TCGA_114C_25-1313-01A-01_29-1766-01A-01_24-2261-01A-01_W_JHUZ_20130625_F19.mgf  586     360.082 13005.4853515625        0.129137605348887       0.291085048610139       0.303298841147783       0.276478504893191       46434.6005859375
TCGA_114C_25-1313-01A-01_29-1766-01A-01_24-2261-01A-01_W_JHUZ_20130625_F19.mgf  589     360.88  8084.03271484375        0.206743890542326       0.334915989210015       0.238396189267582       0.219943930980078       18585.666015625
```

**I combine the identities of the peptides from Xtandem to the quantities of the peptides from mgf_select_reporter.pl**

Using Xuya's combine.ident.quant.R, the two files are merged on filename and scan. Then each iTRAQ track is multiplied by the iTRAQ.sum, to produce a final output. 
For each fractionation, there is an output file that looks like this:

```
charge  scan    filename        e_value start_aa        seq     mods    protein RI@114.1112     RI@115.1083     RI@116.1116     RI@117.1150
3       10004   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      2.9e-05 NA      NVFHAFITIGK     144.10207@K11,144.10207@N1,     sp_Q3KQZ1_S2535_HUMAN,ENSP00000464191,ENSP00000464307,ENSP00000462395,ENSP00000464231   31723.426       24598.854       21960.717       30630.148
2       10007   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      1.9e-09 NA      NQALFPACVLK     57.02147@C8,144.10207@K11,144.10207@N1, tr|F1T0B3|F1T0B3_HUMAN,sp_Q92499_DDX1_HUMAN,ENSP00000370745     79414.383       59058.637       90970.43        67328.266
3       10008   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      0.00047 NA      DFNMPLTISSLK    144.10207@K12,144.10207@D1,15.99492@M4, sp_Q96HC4_PDLI5_HUMAN,ENSP00000424297,ENSP00000398469,ENSP00000321746,ENSP00000424360,ENSP00000426804,ENSP00000401579,ENSP00000439795,ENSP00000322021   24324.619       19841.656       25421.787       17448.627
2       10009   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      4.2e-13 NA      LPFTDTEQECLVK   57.02147@C10,144.10207@K13,144.10207@L1,        ENSP00000355465,ENSP00000375705,ENSP00000355464 20550.361       19848.512       31100.467       15449.472
3       10010   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      5.2e-07 NA      ALEYIPNNAYLHCQIGCCYR    57.02147@C13,57.02147@C17,57.02147@C18,144.10207@A1,    ENSP00000360891 11226.276       11355.151       20076.563       4681.789
3       10011   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      6.5e-13 NA      QEEESLGQVTDQVEVNAQNSVPDEEAK     144.10207@K27,144.10207@Q1,     ENSP00000407522,ENSP00000354826,ENSP00000411476,ENSP00000398826,ENSP00000393621,ENSP00000355000,ENSP00000445641,ENSP00000419673,ENSP00000376826,ENSP00000395710,ENSP00000390926 1329.161        1367.073        1405.859        1037.083
2       10014   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      3.1e-12 NA      LSFQHDPETSVLVLR 144.10207@L1,   sp_Q14697_GANAB_HUMAN,ENSP00000349053,ENSP00000340466,tr|E9PKU7|E9PKU7_HUMAN,ENSP00000442962,ENSP00000435306    19304.418       16149.058       22564.336       13142.682
3       10016   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      1e-15   NA      KDLYANTVLSGGTTMYPGIADR  144.10207@K1,144.10207@K1,      tr|L9L479|L9L479_TUPCH,sp_P63261_ACTG_HUMAN,ENSP00000331514,ENSP00000349960,ENSP00000460472,sp_P84856_ACTB_CHLPG,sp_P10987_ACT1_DROME   5689.923        5681.803        5177.868        5156.964
3       10018   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      3.1e-08 NA      LSFQHDPETSVLVLR 144.10207@L1,   sp_Q14697_GANAB_HUMAN,ENSP00000349053,ENSP00000340466,tr|E9PKU7|E9PKU7_HUMAN,ENSP00000442962,ENSP00000435306    627294.875      405045.062      656928.625      427210.562
3       10019   TCGA_114C_25-2399-01A-01_29-1698-01A-01_09-2056-01B-01_W_JHUZ_20130228_f10      1e-15   NA      ISNTAISISDHTALAQFCK     57.02147@C18,144.10207@K19,144.10207@I1,        sp_P22102_PUR2_HUMAN,tr|F8WD69|F8WD69_HUMAN     109931.109      59218.34        96479.875       52719.414

```

**I combined the fractions together**

I combined outputs (like that above) for each fraction into one file called allfraction.TCGA*.txt

**I used pgx to assign protein identities**

Xuya's pgx_assign_protein.sh ran multiple .py files that leveraged pgx to assign protein IDs. 
