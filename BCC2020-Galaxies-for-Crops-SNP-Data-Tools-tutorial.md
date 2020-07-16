# BCC2020 Galaxies for Crops SNP Data Tools Tutorials
## Introduction

SNP Data Tools implement solutions for easy identification of candidate genes for traits of interest in rice.

A long-standing issue in rice molecular genetics/breeding is the failure of trait-linked molecular markers and genes to work across rice varieties, due to the deep population structure and genome variation between different rice varietal groups.

The set of tools enable the inspection of genes/markers/QTLs across representative rice varietal groups, to aid in the design of markers and identification of alleles across rice varieties.

## Tools implemented

There are 8 tools and 4 rice genomes (indica IR64, aus N22. tropical japonica Azucena, temperate japonica Nipponbare; all with mRNA predictions but gene annotation only for Nipponbare) installed in this tool section.
<br/>
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/01_main_page.png" width="750">
<br/>
<br/>

***

## Tutorial exercises
1. Reverse genetics  
I’m interested in a trait and I wish to have a list of candidate genes to go after (preferably in a closely related variety).  
2. Forward genetics  
I have a QTL from a biparental cross, mapped using markers from the reference (Nipponbare) genome, how does the QTL *look* like in another genome that’s closely related to my material?  
3. Enriched/over-represented biological theme(s) from a selected list of genes  
I have a list of genes from a small QTL (or from a gene expression study) and I wish to know more of the biology behind this gene list.  

<br/>
<br/>

### 1. Reverse genetics - : from a trait to a list of candidate genes across genomes  
Let's find a list of candidate genes for the *flowering* trait in the N22 genome.  

Steps and tools to use  
<br/>

1. **Find-gene-by-terms** : directly type in the search term *flowering*, searching the **Nipponbare cDNA RGAP7 annotation**.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen01_findgenebyterms.png" width="750">
<br/>
<br/>

Inspect the output, this should be a table of genes that have the search term in their respective annotations.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen01_findgenebyterms_out.png" width="750">
<br/>
<br/>

2. **Get-subseq** : select the output of the previous step, and the gene ID **column 6**, select Use a built-in gene database and *O. sativa* Nipponbare cDNA annotation.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen02_getsubseq.png" width="750">
<br/>
<br/>

The expected output would be 23 cDNA FASTA sequences for the Nipponbare genes from step 1.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen02_getsubseq_out.png" width="400">
<br/>
<br/>

3. **Find-seq** : This is essentially alignment of the Nipponbare genes to your target genome (N22). Use a **built-in gene database**, select reference database *O. sativa* N22 mRNA as the target.  
Expected output would be the alignment  of the 23 genes from Nipponbare to N22 mRNA.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen03_findseq.png" width="750">
<br/>
<br/>

EXPECTED OUTPUT
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen03_findseq_out.png" width="750">
<br/>
<br/>

4. Post process to improve the alignment results and reduce the number of candidates from N22.   
**Blat-align-filter** – optional, to increase stringency  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04a_blatalnfilt.png" width="750">
<br/>
<br/>

**Text Manipulation -> Remove beginning** (1st 5 lines)  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04b_textman_remove.png" width="750">
<br/>
<br/>

Expected output:  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04_output.png" width="750">
<br/>
<br/>

5. **Get-subseq**: As in step 2, this will extract the N22 gene (mRNA) sequences from the alignment. Use gene ID **column 14**, use a built-in gene database *O. sativa* N22 mRNA for this.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_getsubseq.png" width="750">
<br/>
<br/>

Expected output: 23 mRNA sequences for N22 genes that hit the Nipponbare candidates.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_output.png" width="400">
<br/>
<br/>

***

### 2. Forward genetics: From QTLs to candidate genes across genomes  
In this section, we will use published QTL mapping data from Yadav et al 2019, https://doi.org/10.1038/s41598-019-50880-z)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen_yadav_page.png" width="400">
<br/>
<br/>

QTLs were identified in from a biparental cross where the donor parent is of variety group aus (Yadav et al. table 5 below). However, the markers used were anchored to the temperate japonica Nipponbare genome.   
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen_yadav_tab5.png" width="600" >
<br/>
<br/>

From table 5 of the publication, there are 2 QTLS we can use for the tutorial, with bp locations anchored to the Nipponbare genome:  

    * GY_SS (grain yield under severe stress) qDTY11.2  : Chr11:25462601-26923782  
    * DTF_SS (days to flower under severe stress) qDTF2.2 : Chr2:22001414–22831782  
In the following example, **qDTF2.2** was chosen for analysis.  
<br/>

1. **Liftover_via_SNP**: from Nipponbare to N22 variety (aus), which more related to the donor variety than Nipponbare (temp japonica)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover.png" width="750">
<br/>
<br/>

Examine alignment & select the most realistic alignment  
    * same chromosome and spans a comparable region size  
    * fairly high match  
<br/>

Pre-filtering alignment shows multiple hits on the probable location of the lift-over coordinates...  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover_prefilter.png" width="750">
<br/>
<br/>

You need to use **Blat_alignment_filter** OR **Filter and Sort -> Filter** (target chromosome column 14 should be the same as the as source chromosome>) In this example, a  **Blat_alignment_filter** of at least 90% works best.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover_filtaln.png" width="750">
<br/>
<br/>

Post-filtering result after 90% match filter...  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_blatalnfilt_postfilter.png" width="750">
<br/>
<br/>

Copy the lower & upper bound of Left & Right alignment (IN LIGHT BLUE RECTANGLES), respectively, from the filtered alignment output above (**Chr02:22947842–23769036**)  
<br/>
<br/>

:warning:  **BE AWARE THAT LIFT-OVER DOESN'T WORK ALL THE TIME DUE TO SIGNIFICANT VARIATIONS ACROSS GENOMES AND ASSEMBLY ERRORS!**
<br/>
<br/>

2. **Get genes by region(s)/IDs** : from N22 mRNA; use the lower & upper bound of the lift-over results.  
Again, in the prior example **qDTF2.2**, this is **Chr02:22947842–23769036** .  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen02_getgenesrgn.png" width="750">
<br/>
<br/>

Expected output:  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen02_getgenesrgn_output.png" width="350">
<br/>
<br/>

3. **Get-subseq** : from N22 mRNA  
Select column 5 of previous output, use N22 mRNA database  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen03_getsubseq.png" width="750">
<br/>
<br/>

EXPECTED OUTPUT
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen03_getsubseq_out.png" width="400">
<br/>
<br/>

4. **Find-seq**: using Nipponbare cDNA database, in order to annotate the N22 mRNA hits.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen04_findseq.png" width="750">
<br/>
<br/>

Upon inspection of the alignment output, you may find gene duplicates and genome rearrangements if you look at the chromosome location of the Nipponbare genes, which may be different from the original location in N22 genome.  
<br/>
<br/>

EXPECTED OUTPUT  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen04_findseq_out.png" width="750">
<br/>
<br/>

5. **Blat_alignment_filter** (at least 90% match)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen05_blatalnfilt.png" width="750">
<br/>
<br/>

You expect a stringent hits list of N22 mRNA and their annotation, based on existing Nipponbare genome annotation.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen05_blatalnfilt_output.png" width="750">
<br/>
<br/>

6. Post-process results: For next steps; **Text Manipulation**   

**Cut** (c14)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_txmancut.png" width="750">
<br/>
<br/>

**Remove beginning** (1st 5 lines)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_rembegin.png" width="750">
<br/>
<br/>

EXPECTED OUTPUT
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_rembegin_out.png" width="150">
<br/>
<br/>

7. **Find-gene-by-terms**: using the output from post-processing, this gives a unique list of Nipponbare-anchored genes (the associated ones with your N22 genes), and annotation  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen07_findgeneterm.png" width="750">
<br/>
<br/>

The unique gene ID list (in context of Nipponbare) below...  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen07_findgeneterm_out.png" width="750">
<br/>
<br/>

***

### 3. Enrichment/over-representation analysis: from a list of candidate genes to biological hypotheses  
<br/>
<br/>

1. Enrichment analysis (Nipponbare genome-based)  
Using as input a subset list of Nipponbare genes, and a ranking column (e.g. expression value, -logPvalue, your ranking), we can find biological themes that are over-represented (enriched) in this list.  
We use the QTL gene list from the previous exercise (**qDTF2.2** , 149 genes), from the previous figure.  
<br/>

Steps:  
1. Post process **Find-gene-by-terms** result from previous analysis. See previous figure...  
<br/>
<br/>

a. **Text Manipulation -> Cut** (c5)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea01_txman_cut.png" width="750">
<br/>
<br/>

b. **Text Manipulation -> Add column** (Add this value: 1, iterate: Yes)  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea01_txman_addcol.png" width="750">
<br/>
<br/>

d. **fgsea 2** : find enrichment using (1) GO annotation , (2) MAPMAN pathways, (3) OGRO , (4) QTARO  
<br/>
<br/>

The prepared input file should look like this...  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_input.png">
<br/>
<br/>

For **fgsea 2**, select the process file as input and for File has header?, choose NO  
<br/>
<br/>
  
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_menu.png" width="750">
<br/>
<br/>

:information_source:  You can save time on repeating the analyis for different annotations by just running the job again.  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_histpane.png"  width="250">
<br/>
<br/>

The expected outputs for this analysis are the following:  
<br/>
<br/>
GO  
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_GO.png" width="750">
<br/>
<br/>

Mapman
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_mapman.png" width="750">
<br/>
<br/>

OGRO
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_ogro.png" width="750">
<br/>
<br/>

QTARO
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_qtaro.png" width="750">
<br/>
<br/>

:smiley:
:smiley:
