# BCC2020 Galaxies for Crops SNP Data Tools Tutorials
## Introduction

SNP Data Tools implement solutions for easy identification of candidate genes for traits of interest in rice.

A long-standing issue in rice molecular genetics/breeding is the failure of trait-linked molecular markers and genes to work across rice varieties, due to the deep population structure and genome variation between different rice varietal groups.

The set of tools enable the inspection of genes/markers/QTLs across representative rice varietal groups, to aid in the design of markers and identification of alleles across rice varieties.

## Tools implemented

There are 8 tools and 4 rice genomes (with mRNA predictions, but gene annotation only for temperate japonica Nipponbare) installed in this tool section.


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/01_main_page.png" width="750">


## Tutorial exercises
1. Reverse genetics  
I’m interested in a trait and I wish to have a list of candidate genes to go after (preferably in a closely related variety).  
2. Forward genetics  
I have a QTL from a biparental cross, mapped using markers from the reference (Nipponbare) genome, how does the QTL *look* like in another genome that’s closely related to my material?  
3. Enriched/over-represented biological theme(s) from a selected list of genes  
I have a list of genes from a small QTL (or from a gene expression study) and I wish to know more of the biology behind this gene list.  

### Reverse genetics - : from a trait to a list of candidate genes across genomes  
Let's find a list of candidate genes for the *flowering* trait in the N22 genome.  

Steps and tools to use  
1. Find-gene-by-terms : directly type in the search term *flowering*, searching the Nipponbare cDNA RGAP7 annotation.  
Inspect the output, this should be a table of genes that have the search term in their respective annotations.  
2. Get-subseq : select the output of the previous step, and the gene ID **column 6**, select Use a built-in gene database and O. sativa. Nipponbare cDNA annotation.  
The expected output would be 23 cDNA FASTA sequences for the Nipponbare genes from step 1.  
3. Find-seq : This is essentially alignment of the Nipponbare genes to your target genome (N22). Use a **built-in gene database**, select reference database O. sativa N22 mRNA as the target.  
Expected output would be the alignment  of the 23 genes from Nipponbare to N22 mRNA.  
4. Post process to improve the alignment results and reduce the number of candidates from N22.   
Blat-align-filter – optional, to increase stringency  
Text Manipulation -> Remove beginning (1st 5 lines)  
6. Get-subseq: As in step 2, this will extract the N22 gene (mRNA) sequences from the alignment. Use gene ID **column 14**, ese a built-in gene database O. sat.N22 mRNA for this.  
Expected output: 23 mRNA sequences for N22 genes that hit the Nipponbare candidates.  




