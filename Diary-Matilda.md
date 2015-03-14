**14 March**

The DESeq analysis of the new htseq data is finished and can be found in /proj/g2015009/nobackup/cyto-rna/data/STAR/ on uppmax. The number of differentially expressed genes in the tissues for different FDR levels are presented below.

***
Number of differentially expressed genes (total vs. cyto) in U2OS:
* 2007 FDR 1 %
* 3367 FDR 5 %
* 4316 FDR 10 %

Number of differentially expressed genes (total vs. cyto) in U251:
* 4034 FDR 1 %
* 5866 FDR 5 %
* 6994 FDR 10 %

Number of differentially expressed genes (total vs. cyto) in A431:
* 5162 FDR 1 %
* 6858 FDR 5 %
* 7919 FDR 10 %

***

**13 March**

---------------***----------------

htseq finished for all cell lines

---------------***----------------



_Video conferance meeting:_
We discussed briefly what is left to do in the project. We started discussing how to make the poster, what to present and how. Sauvagya is going to have a look at that this weekend and make a draught until we meet next week to make the final version. Matthew will send an email to Olof and Benjamin to fish for clues as to whether we are on the right track or if we have missed something in the project outline and what results to expect. I will finish the DEseq and htseq for the other two cell lines if needed. We will all look for tools to identify gene functions in order to allow us to interpret the results after DEseq.

Matthew was fast when it came to finding gene identifiers and here is a list of the ones he presented:
* http://david.abcc.ncifcrf.gov/home.jsp
* http://pantherdb.org/
* http://bioinformatics.mdanderson.org/MicroarrayCourse/Lectures09/Pathway%20Analysis.pdf (helpful info?)

I ran DEseq with the results after the new htseq analysis in the same manner as before (res = nbinomTest( cds, "total", "cyto"))

This resulted in the following amounts of differentially expressed genes in the U2OS cell line:
* 2007 at 1 % FDR
* 3367 at 5 % FDR
* 4316 at 10 % FDR

This is substantially higher numbers than what was encountered after the previous htseq analysis (then the numbers were 92, 176, 246 for FDR levels of 1, 5, 10 % respectively). Thus we will redo the htseq analysis for the other two cell lines as well which results in a super-fun Friday night for me! (:

**12 March**

I ran htseq for all data sets for the cell line U2OS. We decided that we would redo the htseq analysis for all the samples if the number of DE genes after this new htseq was significantly different from the previously obtained DE genes we will redo them all.

The gtf file (Gene annotation on reference-chromosomes/patches/scaffolds/haplotypes) was found at this web page: http://www.gencodegenes.org/releases/21.html

Because of some internet issues I did not have the opportunity to do the DEseq analysis as well. I will do it first thing in the morning.

**11 March**

Matthew interpreted the results I uploaded to the project folder and made some plots describing what the DE genes are in the different tissues. I had a look at these data. 

After discussing these results with the rest of the group we decided that the difference between the number of DE genes in the tissues were significantly lower than the the numbers encountered in the reference article _Werne Solnestam et al. 2012_. Therefore we decided to redo the htseq analysis with a newer gtf flie as a reference and also with the option -s no while running the htseq. So this will be something for me to do tomorrow!

**10 March**

I had a hard time to understand if it was a positive or negative log2foldChange that indicated higher or lower expressed gene in total and cytoplasm. Matthew helped me to figure this out. I filtered the results from the DESeq with an FDR level of 1, 5, and 10 %, created one file containing the DE genes for each level and put them in the project folder. 

**9 March**

Today we had a poster seminar.

After discussing what to do with the DEseq results with Matthew and Sauvagya, we decided to create files containing diferentially expressed genes filtered at FDR levels of 1, 5 and 10 % for each cell line. Then we will look for patterns in these and see what the cell lines have in common etc. A suggestion for a tool to use for this is:

http://geneontology.org/

**8 March**

Differential expression in the tissue samples is determined by using DESeq (R/Bioconductor). I had a hard time to load the DESeq library on Uppmax, so I did it locally on my computer instead. I downloaded all the htseq-count data from each subdirectory in /proj/g2015009/nobackup/cyto-rna/data/STAR/ on Uppmax.

This document has been very helpful in my work: http://bioconductor.org/packages/release/bioc/vignettes/DESeq/inst/doc/DESeq.pdf

The data from each data file with a name such as "htseqcount_01_total_U2OS_out.txt" is read into R by:

data1<-read.table('htseqcount_01_total_U2OS_out.txt',sep="\t")

A table containing the counts from all data sets is created (data) with one column for each data set. For all the data in this table, the following commands where run:

cds = newCountDataSet(data,conds)

cds = estimateSizeFactors(cds)

cds = estimateDispersions(cds)

where conds contains the labels of the columns in table "data". If I understood what I am doing correctly, this should give me some information regarding differential expression in cell line U2OS: res_U2OS = nbinomTest(cds,"total_U2OS","cyto_U2OS"). The same was done for each of the cell lines which gave me something to work with!

I made a few graphs, but I can't seem to display them here in the diary...

**7 March**

Today I finished the htseq analysis. The data files are in the same directories as the STAR data. I did some research on DEseq as well and it is up for tomorrow!

**6 March**

Since Uppmax kept kicking me out of my login session I couldn't finish running the htseq analysis. I will keep going tomorrow and hopefully finish it then. About half of it is finished.

_Video conferance meeting:_

I will look into DEseq and will start to work with it as soon as the htseq is ready. The goal is to finish it before the next seminar on Monday, so we can evaluate if something needs redoing etc.

**3 March**

I tried samtools view file.bam | htseq-count (options) - GTF > counts.txt in order to prevent the need of converting BAM files to SAM files before running htseq-count, but failed. Only ran htseq for one data set. I tried running it for several, but I got kicked out from uppmax every time I tried.

Running htseq-count for one file:
samtools view 24_cyto_A431_1.outputAligned.sortedByCoord.out.bam -o 24_cyto_A431.sam

htseq-count -m intersection-strict -t exon -i gene_id 24_cyto_A431.sam /proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf > htseqcount_24_cyto_A431_out.txt

Genomic features (file):
/proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf
This is the same annotation file that was used in Lab 3.

STAR data:
/proj/g2015009/nobackup/cyto-rna/data/STAR/

---------------------------------------- *** ----------------------------------------

_Because of me moving, the discipline of writing in the log has been more or less absent. Therefore I will try to briefly summerize my work._

---------------------------------------- *** ----------------------------------------

**3 March --  Seminar day**

We presented the project and how far we have gotten to the other students taking this course. As of yet, no major problems are encountered, except for the fact that the access to Uppmax is a little shaky. 

Because of me having a second presentation this day, I have not yet started the HTseq analysis. I will do it this evening. Next meeting is on Friday.

**2 March**

Sauvagya has finished his analysis with FastQC. I skimmed through the results. Matthew will have a brief look and see what kind of automatic trimming that is performed by STAR. 
**27 February**

_Project meeting:_
We decided to use HTseq for read counting and QC. Because of a report deadline on the 1 March, I will start with HTseq after the weekend. Sauvagya still has issues with his Uppamx account. If we, after being able to use FastQC realise there are some issues with the STAR mapping, we will redo it. But because of the fear of running out of time if we wait with the mapping and using HTseq we will keep going while we wait. DEseq was mentioned for the differential expression analysis, we will probably choose to use this tool. Matthew will however do some research on this and we will decide on what to use on Friday.

Matthew has finished mapping with STAR. The data is found in the project folder on Uppmax: /proj/g2015009/nobackup/cyto-rna/data/STAR.

**25 February**

_Video conferance meeting:_
We decided to used STAR and FastQC. Sauvagya was assigned to start working with FastQC and Matthew to work with STAR. Sauvagya currently has some issues with his Uppmax account, but will try to work it out as soon as possible. I will look into what to use for steps 3 and 4 in our project pipeline. Deadline 27 February, which is our next meeting. I will also look more closely into STAR.

**23 February**

Since I spent most of the weekend moving all my furniture I did not really have much time to study. Thus, since Matthew and Sauvagya already had done some research on what tools to use, I briefly read the same articles. 

After reading this and briefly skimming through the proof-of-concept for STAR, my suggestion for the project pipeline is:

* FastQC for a quality check to asses whether the data needs trimming before mapping.
* STAR for mapping
(or possible TopHat for mapping).

STAR is faster than TopHat so this seems to be the better choice in our case.


---------------------------------------- *** ----------------------------------------

**20 February -- Seminar day**

Today the first of the three seminars took place. We presented our project to the rest of the group and started planning deadlines for the project outline. Since I am not so familiar with Git I will start by playing around with it a little to become more familiar with it . On Wednesday next week, we are supposed to have made a list of suggestions of trimming and mapping tools for our data. We will then decide on which of these we will use and start looking in to how to use them. The list of tool suggestions is to be posted here on the wiki.

**20 February**

Hello world!