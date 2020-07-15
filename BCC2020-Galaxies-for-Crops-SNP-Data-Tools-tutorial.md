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


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen01_findgenebyterms.png" width="750">


2. Get-subseq : select the output of the previous step, and the gene ID **column 6**, select Use a built-in gene database and O. sativa. Nipponbare cDNA annotation.  
The expected output would be 23 cDNA FASTA sequences for the Nipponbare genes from step 1.  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen02_getsubseq.png" width="750">


3. Find-seq : This is essentially alignment of the Nipponbare genes to your target genome (N22). Use a **built-in gene database**, select reference database O. sativa N22 mRNA as the target.  
Expected output would be the alignment  of the 23 genes from Nipponbare to N22 mRNA.  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen03_findseq.png" width="750">


4. Post process to improve the alignment results and reduce the number of candidates from N22.   
Blat-align-filter – optional, to increase stringency  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04a_blatalnfilt.png" width="750">


Text Manipulation -> Remove beginning (1st 5 lines)  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04b_textman_remove.png" width="750">


Expected output:  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04_output.png" width="750">


5. Get-subseq: As in step 2, this will extract the N22 gene (mRNA) sequences from the alignment. Use gene ID **column 14**, use a built-in gene database O. sat.N22 mRNA for this.  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_getsubseq.png" width="750">


Expected output: 23 mRNA sequences for N22 genes that hit the Nipponbare candidates.  


<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_output.png" width="300">



### Forward genetics: From QTLs to candidate genes across genomes  
In this section, we will use published QTL mapping data from Yadav et al 2019, https://doi.org/10.1038/s41598-019-50880-z)  
QTLs were identified in from a biparental cross where the donor parent is of variety group aus. However, the markers used were anchored to the temperate japonica Nipponbare genome.   
From table 5 of the publication, there are 2 QTLS we can use for the tutorial, with bp locations anchored to the Nipponbare genome:  

    * GY_SS (grain yield under severe stress) qDTY11.2  : Chr11:25462601-26923782  
    * DTF_SS (days to flower under severe stress) qDTF2.2 : Chr2:22001414–22831782  
In the following example, **qDTF2.2** was chosen for analysis.  

1. Liftover_via_SNP: from Nipponbare to N22 variety (aus), which more related to the donor variety than Nipponbare (temp japonica)  
Examine alignment & select the most realistic alignment  
    * same chromosome and spans a comparable region size  
    * fairly high match  
  
    Copy the lower & upper bound of Left & Right alignment, respectively, from the alignment output (**Chr02:22947842–23769036**)  

     * You may need to use Blat_alignment_filter (90%) OR Filter and Sort -> Filter (target chromosome column 14 is the same as the as source chromosome>) 
    In these examples, a  Blat_alignment_filter of 90% works best.  


2. Get genes by region(s)/IDs : from N22 mRNA; use the lower & upper bound of the lift-over results.  
Again, in the prior example **qDTF2.2**, this is **Chr02:22947842–23769036** .  

3. Get-subseq : from N22 mRNA  
Column 5 of previous output, use N22 mRNA database  

4. Find-seq: using Nipponbare cDNA database, in order to annotate the N22 mRNA hits.  
You will find duplicates, genome rearrangements here if you look at the chromosome location of the Nipponbare genes  

5. Blat_alignment_filter (90%)  
Stringent: list of N22 mRNA and their annotation, based on existing Nipponbare genome annotation  
Prior example given  

6. Post-process results: For next steps; Text Manipulation   
Cut (c14),  
Remove beginning (1st 5 lines)  

7. Find-gene-by-terms: using the prior output , this gives a unique list of Nipponbare-anchored genes (the associated ones with your N22 genes), and annotation  

### Enrichment/over-representation analysis: from a list of candidate genes to biological hypotheses  

1. Enrichment analysis (Nipponbare genome-based)  
Subset list of Nipponbare genes, and a ranking column (e.g. expression value, -logPvalue, your ranking)  
We use the QTL gene list from the previous exercise (qDTF2.2 , 149 genes)  
Steps:  
a. Post process Find-gene-by-terms result from previous  
b. Text Manipulation -> Cut (c5)  
c. Text Manipulation -> Add column (Add this value: 1, iterate: Yes)  
d. fgsea 2 : find enrichment using (1) GO annotation , (2) MAPMAN pathways, (3) OGRO , (4) QTARO  
File has header: No  



