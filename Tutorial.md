## **Tutorial**

To start using CSVS can access the CSVS web on this [link](http://csvs.babelomics.org/).


![CSVS start](https://github.com/babelomics/csvs/wiki/images/ciberer.png)

On the first page you can see a start button to start using the application (1), a link for contribute to CSVS database(2), a principal menu(3) and button "i"(4) for CSVS information . 








The CSVS tool provides various search filters.


1. Position: 
	This filters have two possibilities:  
    *  Chromosomal Location: Region where narrow your search. Chromosome:Start-End. Ex.: 1:10004570-1004646.
    *  Gene: Visualize a particular gene. If you want see more than one gene,separate them with commas. Ex.: BRCA2,FAT3. The maximum number of genes you accept is 5.
    This filter is required.This filter is required. You must indicate a search region or a gene.

2. Subpopulations:

3. Technologies: CSVS has data from different sequencing technologies. If you wish, you can filter by Illumina, Solid, Roche 454, IonTorrent / IonProton or Nanopore.

![filters](https://github.com/babelomics/csvs/wiki/images/busqueda1.png)


![CSVS busqueda](https://github.com/babelomics/csvs/wiki/images/busqueda.png)

When the user selects the desired filters, he must press to search to perform the search.The search result will be displayed in a data table. The table shows the variants of the CSVS database enriched with other annotations from other databases such as ClinVar, Cosmic and GWAS.

![busqueda](https://github.com/babelomics/csvs/wiki/images/busquedarealizada.png)

The information shown would be the following:
* Chr: Chromosome position.
* Position: Variant position.
* Alleles: Alleles of the variant.
* Gene: Gene or genes in which the variant is located.
* Id: Identifier of the variant.
* MAF
    * Genotypes
        * 0/0:
        * 0/1:
        * 1/1.
        * ./.:
    * Freq
        * 0Freq:
        * 1Freq:
        * MAF:
* 1000G MAF(phase 3)
    * ALL:
    * EUR:
* ExAC
    * ALL
* ESP 6500
    * ALL:
    * Eur. Ame.: 
* SIFT:
* Polyphen:
* PhastCons:
* phyloP:
* GERP:
* CADD:
* Phenotypes:
   * Clinvar:
   * Cosmic:
   * GWas:


Frecuencies
![frequencies](https://github.com/babelomics/csvs/wiki/images/frequencies.png)

Phenotype
![phenotype](https://github.com/babelomics/csvs/wiki/images/phenotype.png)

Effect
![effect](https://github.com/babelomics/csvs/wiki/images/effect.png)


Stats

Variants and samples per disease
![stats](https://github.com/babelomics/csvs/wiki/images/stats.png)


Variants and samples per technology
![stats2](https://github.com/babelomics/csvs/wiki/images/stats2.png)


