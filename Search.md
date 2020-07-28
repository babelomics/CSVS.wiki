## **Search**
![filters](https://github.com/babelomics/csvs/wiki/images/search1.png)

### Filters

The CSVS tool provides various search filters.


1. Position: 

	This filters is required and have two possibilities:  
    *  Chromosomal Location: Region where narrow your search. Chromosome:Start-End. Ex.: 1:10004570-1004646.
    *  Gene: Visualize a particular gene. If you want see more than one gene, separate them with commas. Ex.: BRCA2,FAT3.
    The maximum number of genes you accept is 5.
    
    You must indicate a search region or a gene to Search.

2. Subpopulations:

    Use ICD-10 (10th revision of the International Statistical Classification of Diseases and Related Health Problems). In addition, other groups have been added: MGP (Medical Genome Proyect) or IBIS (107 Spanish individuals from 1000 Genomes Project).

    * IBS (107 Spanish individuals from 1000genomes)
    * Healthy controls
    * I Certain infectious and parasitic diseases
    * II Neoplasms
    * III Diseases of the blood and blood-forming organs and certain disorders involving the immune mechanism
    * IV Endocrine, nutritional and metabolic diseases
    * V Mental and behavioural disorders
    * VI Diseases of the nervous system
    * VII Diseases of the eye and adnexa
    * VIII Diseases of the ear and mastoid process
    * IX Diseases of the circulatory system
    * X Diseases of the respiratory system
    * XI Diseases of the digestive system
    * XII Diseases of the skin and subcutaneous tissue
    * XIII Diseases of the musculoskeletal system and connective tissue
    * XIV Diseases of the genitourinary system
    * XV Pregnancy, childbirth and the puerperium
    * XVI Certain conditions originating in the perinatal period
    * XVII Congenital malformations, deformations and chromosomal abnormalities
    * XVIII Symptoms, signs and abnormal clinical and laboratory findings, not elsewhere classified
    * XIX Injury, poisoning and certain other consequences of external causes
    * XX External causes of morbidity and mortality
    * XXI Factors influencing health status and contact with health services
    * XXII Codes for special purposes
    * MGP (267 healthy controls)
    * MGP (healthy controls, Solid 4)    
    
    In addition, new groups have been add and these correspond to parents of people in that group, but they do not seem like this disease.
    
    * I Certain infectious and parasitic diseases (controls)
    * II Neoplasms (controls)
    * III Diseases of the blood and blood-forming organs and certain disorders involving the immune mechanism (controls)
    * IV Endocrine, nutritional and metabolic diseases (controls)
    * V Mental and behavioural disorders (controls):
    * VI Diseases of the nervous system (controls)
    * VII Diseases of the eye and adnexa (controls)
    * VIII Diseases of the ear and mastoid process (controls)
    * IX Diseases of the circulatory system (controls)
    * X Diseases of the respiratory system (controls)
    * XI Diseases of the digestive system (controls)
    * XII Diseases of the skin and subcutaneous tissue (controls)
    * XIII Diseases of the musculoskeletal system and connective tissue (controls)
    * XIV Diseases of the genitourinary system (controls)
    * XV Pregnancy, childbirth and the puerperium (controls)
    * XVI Certain conditions originating in the perinatal period (controls)
    * XVII Congenital malformations, deformations and chromosomal abnormalities (controls)
    * XVIII Symptoms, signs and abnormal clinical and laboratory findings, not elsewhere classified (controls)
    * XIX Injury, poisoning and certain other consequences of external causes (controls)
    * XX External causes of morbidity and mortality (controls)
    * XXI Factors influencing health status and contact with health services (controls)
    * XXII Codes for special purposes (controls)
    
    The subpopulation is displayed if there is data.
    
    If you do not select any subpopulation in the search, this filter will not be used, so all the subpopulation will be used.
    
3. Technologies: CSVS has data from different sequencing technologies: 
    * Illumina
    * SOLiD

   If you wish, you can filter by Illumina or SOLiD.
   If you do not select any technology in the search, this filter will not be used, so all the technology will be used.

4. Highlights: You can color the results of SIFT, Polyphen, CADD, GERP or consequence type selected SO terms.

    * SIFT score predicts whether an amino acid substitution affects protein function. SIFT value less than 0.05 represents a \'deleterious\' prediction. SIFT value greater than or equal to 0.05 represents a \'tolerated\' prediction.    
    
    Allowed values are between '0' and '1'.
    
    ![CSVS highlights1_0](https://github.com/babelomics/csvs/wiki/images/highlights1_0.png)
    
    * Polyphen score predicts the possible impact of an aninoacid subsitution on the structure and function of a protein. Polyphen scores can be benign (<0.446), possibly damaging (0.446-0.908) or probably damaging (>0.908).
    
    Allowed values are between '0' and '1'.
    
    ![CSVS highlights1_1](https://github.com/babelomics/csvs/wiki/images/highlights1_1.png)
    
    * CADD tool scores the deleteriousness of snvs and indels. Higher values indicate more likely to have deleterious effects.
    
    ![CSVS highlights1_2](https://github.com/babelomics/csvs/wiki/images/highlights1_2.png)
    
    * GERP score estimates the level of conservation of positions. Positive scores represents a substitution deficit and this indicate that a site may be under evolutionary constraint. Negative scores indicate that a site is probably evolving neutrally. Some author suggest that scores >=2 indicate evolutionary constraint and >=3 indicate purifying selection.
    
    Allowed values are between '-15' and '7'.
    
    ![CSVS highlights1_3](https://github.com/babelomics/csvs/wiki/images/highlights1_3.png)
    
    * Sequence Ontology (SO) terms for the variation consequences      

    ![CSVS highlights1_4](https://github.com/babelomics/csvs/wiki/images/highlights1_4.png)


![CSVS highlights](https://github.com/babelomics/csvs/wiki/images/highlights.png)


NOTE: When there are several Consequence types, the worst one is selected according to cellbase. To see all, select the variants and click on the [Effect tab](https://github.com/babelomics/CSVS/wiki/).



### Results


When the user selects the desired filters, he must press to search to perform the search.The search result will be displayed in a data table. The table shows the variants of the CSVS database enriched with other annotations from [Cellbase](https://www.ncbi.nlm.nih.gov/pubmed/22693220). 

**Cellbase** is a database that integrates the most relevant biological information about genomic features and proteins, gene expression regulation, functional annotation, genomic variation and systems biology. Cellbase use the most relevant repositories such as Ensembl, Uniprot, Clinvar, COSMIC or IntAct among many others. For more information about cellbase click [here](http://docs.opencb.org/display/cellbase/Overview).

The table shows the results in page form, that is, it shows the first ten results, and to see the next ones we must press the bottom button of the table ">" or move with the wheel of our mouse down on the table. To see the previous results, press the lower button "<" or move with the mouse wheel up. If you click on the ">>" button, the results of the last page will be shown, in the same way if you press "<<" the results of the first page will be shown. It is also possible to directly access a page by entering the desired number in the lower input of the table.

![search done](https://github.com/babelomics/csvs/wiki/images/searchdone.png)

The information shown would be the following:
* Chr: Chromosome position.
* Position: Variant position.
* Alleles: Alleles of the variant.
* Gene: Gene or genes in which the variant is located.
* Id: Identifier of the variant.
* Genotype: Genotype counts:
    * 0/0: homozygous reference
    * 0/1: heterozygous
    * 1/1: homozygous alterntive
    * ./.: missing    
* Freq.: Allele Frequency:
    * 0 Freq: allele frequency for reference
    * 1 Freq: allele frequency for alternative
    * MAF: Minor Allele Frequency, the lowest value between 0 Freq and 1 Freq
* 1000G AAF(phase 3): Alternate Allele Frequency in 1000 genomes project database (phase 3)
    * ALL: Frequency recorded in 1000G for the variant selected for the entire population.
    * EUR: Frequency recorded in 1000G for the variant selected for the European population.
* ExAC AAF: Alternate Allele Frequency in Exome Aggregation Consortium (ExAC) database
    * ALL: Frequency recorded in ExAC database for the variant for the entire population.
* ESP 6500 AAF: Alternate Allele Frequency in Exome Sequencing Project (ESP) database
    * ALL: Frequency recorded in ESP 6500 database for the variant for the entire population.
    * EA: Frecuency recorded in ESP6500 database for the variant for European Amerindian.
* SIFT: Parameter that predicts whether the substitution of an amino acid affects the function of the protein based on the sequence homology and the physical properties of the amino acids. SIFT can be applied to natural non-synonymous polymorphisms and laboratory-induced missense mutations.
* Polyphen: Redicts possible impact of an amino acid substitution on the structure and function of a human protein using straightforward physical and comparative considerations.
* PhastCons: Conservation scoring and identification of conserved elements
* phyloP: PhyloP scores measure evolutionary conservation at individual alignment sites. The scores are interpreted as follows compared to the evolution expected under neutral drift:
    * Positive scores -- Measure conservation, which is slower evolution than expected, at sites that are predicted to be conserved.
    * Negative scores -- Measure acceleration, which is faster evolution than expected, at sites that are predicted to be fast-evolving.
* GERP: GERP identifies constrained elements in multiple alignments by quantifying substitution deficits.
* CADD: Measures deleterious deletion of single nucleotide variants as well as insertion / deletion variants in the human genome.
* Consequence type: the location or effect of a sequence variation on a transcript. 
We also collect this information from the Cellbase database that is annotated with ensembl. You can find the information about the calculation of the consequence type of ensembl [here](https://www.ensembl.org/info/genome/variation/predicted_data.html).
* Phenotypes:
   * Clinvar: [Clinvar](https://www.clinicalgenome.org/data-sharing/clinvar/) is a public archive of reports of the relationships among human variations and phenotypes hosted by the National Center for Biotechnology Information (NCBI) and funded by intramural National Institutes of Health (NIH) funding. In this column we note the phenotype of the variant that appears in Clinvar.
   * Cosmic: Catalogue Of Somatic Mutations In Cancer ([COSMIC](http://cancer.sanger.ac.uk/cosmic)), is the world's largest and most comprehensive resource for exploring the impact of somatic mutations in human cancer.In this column we note the phenotype of the variant that appears in Cosmic.
* Contact request: Send a request to the reporter of this variant.
   
The size of the columns in the table is modifiable. If the user wants to make the width of a column smaller or bigger, just place the mouse on the edge of the column header that you want to modify until the icon of the two arrows appears, press the mouse and move towards the right or to the left becomes larger or smaller respectively.

![Resize](https://github.com/babelomics/csvs/wiki/images/resize.png)


The information in the table can be filtered. If we press the button with the three stripes that is in the lower right part of the table, a drop-down is shown with all the columns of the table. Marking or unchecking the columns will be displayed or not in the table.
![Show_hidden](https://github.com/babelomics/csvs/wiki/images/show_hidden.png)


By clicking on the save button at the bottom of the table, we will download the search. What we will obtain is a tabular file with the name of the variants and the maf of the CSVS, both genotypic and its frequency. Only get the data show in screen (max 10 registers). If you ned more data, you go to [Download tab](https://github.com/babelomics/csvs/wiki/Donwload.md)
![save search](https://github.com/babelomics/csvs/wiki/images/save.png)


If the user clicks on one of the variants shown, the user will be able to see in the lower part some extra information about it.




### Genomic context

The first tab that we find in the lower part is "Genomic context". In this tab, the variant within the genome is contextualized. In the region overview area, everything near our variant is zoomed in very far. Later and if we are with a zoom that allows it, we will see the nucleotide sequence of the reference genome GRCh37. The next display area shows the genes and transcripts. The next the snp and finally the variables of the CSVS. To move through the genome just click and drag to the direction you want.

With the top buttons we can control the zoom and display or hide the display of the karyotype and chromosome panel.

![gb](https://github.com/babelomics/csvs/wiki/images/genomebrowserCSVS.png)

### Frecuencies

In this section you can see the different frequencies in the form of a table and a graph. With the graph you can see at a glance if the variant is a rare disease or not. If it is, a point will appear on the graph, if it is very common the painted part will be larger.

![frequencies](https://github.com/babelomics/csvs/wiki/images/frequencies.png)

### Phenotype

In addition to being able to see it in the table, in the phenotypes tab we can see a more extended description of the phenotypes that the variant has in different databases.

![phenotype](https://github.com/babelomics/csvs/wiki/images/phenotype.png)

### Effect


This tab shows the effect associated with the region where the variant is located in the [Ensembl](https://www.ensembl.org/index.html) database.

![effect](https://github.com/babelomics/csvs/wiki/images/effect.png)


## Stats

In the stats tab, we can see different graphs on the database. Any of the following graphics can be printed or downloaded in different formats: png, jpeg, PDF and SVG; pressing the button that each one of them has in its upper part with the icon of three stripes.

### Variants and samples per disease
![stats1](https://github.com/babelomics/csvs/wiki/images/stats1.png)
![stats2](https://github.com/babelomics/csvs/wiki/images/stats2.png)
The csvs database is divided into different subpopulations, in the upper graph you can see the number of variants for each subpopulation, and in the lower graph you can see the number of samples for each subpopulation.

![Modify Graph](https://github.com/babelomics/csvs/wiki/images/modifygraph.png)

The user can deactivate the subpopulations that he wishes in the graph by clicking on his name. You can also highlight a subpopulation you want by clicking on it in the graph. in the image the groups belonging to group V and controls have been deactivated, and group II Neoplasms has been highlighted.

### Variants and samples per technology
![stats3](https://github.com/babelomics/csvs/wiki/images/stats3.png)
![stats4](https://github.com/babelomics/csvs/wiki/images/stats4.png)

In the csvs database, the sequencing technology with which these data have been produced is recorded. You can see a graph of the variants that exist for each technology, and another of the samples for each technology.


## Saturation
![saturation](https://github.com/babelomics/csvs/wiki/images/saturation.png)
![saturation_table](https://github.com/babelomics/csvs/wiki/images/saturation_table.png)
In the saturation tab, the user can see the variants of each subpopulation for a search performed by region or gene.

When you place the mouse over a node, an information box is displayed. This box shows the name of the disease, the new variants found in the last data insertion of that group in the database, the total variants that there are and finally the number of samples associated with that subpopulation.

This graphic can be downloaded in the same way as the images in the stats tab. By placing the button with three stripes on the top right side of the graphic it shows you the options to print or download in the png, jpeg, PDF or SVG formats.

## Downloads

![downloads](https://github.com/babelomics/csvs/wiki/images/downloads.png)
In the downloads tab, we can downloads aggregated data from differents groups: All, MGP controls, Healthy controls, MGP and IBS and Healthy controls, and 24 independents groups.

Click on the "Downloads" tab, and "download agreement" form. Complete and sign this form [("Terms and conditions for the use of data downloaded")](http://csvs.clinbioinfosspa.es/downloads/CSVSTermsAndConditions_v2.pdf). and forward it to csvs@clinbioinfosspa.es. You will be sent a temporary link to download the dataset.