**23 March**

Here follows a summary of our results/conclusions (all data given at an FDR level of 1%):

* It could be seen that genes with a higher differential expression in the cytoplasm were enriched in chromosomes 11, 16, 17, 19 and 22. Genes with a higher differential expression in total were enriched on chromosomes 2, 3, 4, 5 and 12.

When retrieving the results from DAVID we filtered the results (0.001) and clustered the remaining genes. Around 60 clusters were retrieved containing genes linked to different functional groups. We chose to generate plots illustrating the enrichment score of the clusters that were present in at least two of the cell lines. With these results we generated 4 different plots found on the poster or previously in this diary. 

* _DNA/RNA binding and processing_: Genes related to DNA repair and DNA binding were higher expressed in total RNA due to being localized in the nucleus. Protein assembly genes, such as WD40 repeats are higher expressed in the cytoplasm. This correlates well with our previous knowledge of the location in which these processes takes place. A higher expression of Zinc fingers in the cytoplasm was, however, surprising since proteins containing zinc fingers generally are DNA binding.

* _Organelles_: Respiration takes place in the cytoplasm, and the related genes fond were higher expressed in the cytoplasm. Other RNAs associated with ER, cytoskeleton was higher expressed in total RNA, which might indicate that regulation of these genes occur in the nucleus. 

* _Proteins_: RNAs associated with metabolic and cell signaling processes and protein regulating genes are higher expressed in total RNA. Helicases are also higher expressed in total RNA. Ambiguous results were obtained for GTPase and kinase between the total and cytoplasmic RNA. Further investigation is needed in order to be able to draw conclusions regarding that.

* _Cell cycle:_ RNAs associated with chromosomes and regulation of the cell cycle were all higher expressed in total RNA indicating localization in the nucleus. 

This project didn't give any ground breaking results, but we can conclude that:

* There is a difference in gene expression in cytoplasm and total RNA on different chromosomes. This could be interesting to look further into in order to understand the positioning of the genes in the genome.

* We could observe a difference in which genes that were expressed in the cytoplasm than in total RNA.

* From what we could tell, RNAs linked to know functions/reactions are generally expressed in their theoretical location with a few exceptions. This should mean we did something right (:

In the future it could be interesting to look further into what types of RNAs are located were in the genome, and to look at differential expression of other types of RNA than mRNA, such as miRNA. It can also be of interest to further investigate the characteristics of the differentially expressed RNAs found. We only made a rough illustration of what we found, it could use some more digging into. It could also be interesting to compare the differential expression between cell lines, but that would require a few more data sets. 

This concludes this project. It was fun to get to work with actual data and to look into what tools to use when. I feel like I have learnt a lot, but I wish we had more time to look further into the results. There is plenty more to do, there just wasn't enough time!

So long and thanks for all the fish!

**19 March**

### Comparison of total and cytoplasmic RNA expression in three human cell lines

_— Summary of the project_

**Aim:** The aim of this project was to look on the differences in gene expression between RNA expressed in the cytoplasm and in the entire cell of three different cell lines. By comparing the expression in the two compartments we tried to classify the differences in expression between the nucleus and the cytoplasm.

**Data:** The data used for this project came from Illumina HiSeq2000 single-end sequence reads from the three human cell lines U2OS (bone cells), A431 (skin cells) and U251 (brain). In total we had 24 samples, 12 samples from the cytoplasm of which 4 came from each cell line, and 12 samples from the total RNA of which 4 came from each cell line. The data was found on Uppmax in this directory: /proj/g2015009/cytoplasm/

Project outline
The work process of the project was divided into six different steps:

1. Quality trimming and sequence quality check
2. Map trimmed data to reference genome
3. Postmap filtering and quality metrics
4. Expression quantification
5. Differential expression analysis
6. Visualization and interpretation of results

During the first week of the project we set deadlines for each of the 6 steps and agreed on how to decide on what tools to use. We all did research on what tools were available for quality trimming/sequence quality check and genome mapping. Sauvagya and Matthew did a lot of research that they presented in their diaries and since I moved that same period I started my reading a little later than they did. Therefore I checked what papers they had read, and read the same ones. 

Most of the papers I found that had a similar project outline that we did, used either TopHat or STAR for the genome mapping. After studying papers comparing the quality and speed of the top research hits we had it was found that STAR was much faster than the other mappers. Because of this, the project group decided that STAR was our first-hand choice.  When it came to the quality trimming and sequence quality check, the main tool we could find was FastQC. 

We decided that Matthew was to perform the STAR alignment and Sauvagya was going to look on the sequence quality with FastQC. I was to look further into the features of STAR and to determine what to use for postmap filtering, quality metrics and expression quantification. 

Sauvagya had difficulties with his access to Uppmax, which made the results of the FastQC analysis a bit late. Matthew finished the STAR mapping before FastQC was performed since we deemed that it was better to do something and have to redo it after if needed be, rather than do nothing while we waited for the FastQC results. 

**STAR:** The most updated version of the human genome (GRCh38 from 2013) was used as reference for mapping. The STAR index with GENCODE 21 with GRCh38 was used. It was deemed that we did not have to create our own index since the STAR index used had all relevant features. 

For all 24 tissue samples 86-91% of the reads were uniquely mapped with an average length of about 100 residues. For all samples, about 5% of the reads were ambiguous and about 4% of the reads were too short to map. 

These results were considered good, which concluded the mapping part of the project. 

**FastQC:** FastQC analysis was performed after STAR mapping. The graphs illustrating the results can be found in Sauvagyas diary. From this we concluded that the ends of the reads were of low quality and that the adapters were still attached to the sequences. However, after doing some more research on STAR, we concluded that STAR automatically takes care of this.

Meanwhile Sauvagya ran the FastQC analysis I decided that HTSeq was the tool to use for expression quantification. Of the paper I read, this was the most frequently used tool, which was why I chose it. I also did some research on what tool to use to determine differential expression. DESeq was the most frequent one in this case and I suggested it to the rest of the group. Matthew decided to look into it further and I was to perform the HTSeq analysis and the DESeq analysis on the STAR data.

**HTSeq and DEseq:** htseq-count was used for expression quantification with a strict intersection. The first htseq was performed with the same annotation file as the one used in lab 3 in this course. That however, is a rather old annotation file and gave very few differentially expressed genes (a couple hundred for each of the tissues at an FDR level of 1%). Since we had an article to compare our results with (Werne Solnestam, B. et al. Comparison of total and cytoplasmic mRNA reveals global regulation by nuclear retention and miRNAs  (2012) 13:574) and their number of DE genes differed rather much with ours, we decided to rerun the htseq analysis with a newer gtf file. This gave:

Number of differentially expressed genes (total vs. cyto) in U2OS:
* 2007 FDR 1%
* 3367 FDR 5%
* 4316 FDR 10%

Number of differentially expressed genes (total vs. cyto) in U251:
* 4034 FDR 1%
* 5866 FDR 5%
* 6994 FDR 10%

Number of differentially expressed genes (total vs. cyto) in A431:
* 5162 FDR 1%
* 6858 FDR 5%
* 7919 FDR 10%

This was deemed to be more accurate since the numbers correlated better with the reference article.

Conclusions: Finally we needed to present our results somehow and interpret them. That was done mostly during this week.  Matthew had found some internet based tools, such as DAVID, that we could use to evaluate the function of the detected DE genes in the tissues. He also, briefly, interpreted the results from the first htseq analysis. Some plots illustrating those results can be found in his diary, but I will not mention them further here since we deemed the results from the second htseq experiment better.

The ENSEMBLIDs of the DE genes detected at an FDR level of 1% in each of the samples (both total and cyto) were submitted to DAVID. We decided to look on the functional annotation clustering of the gene ontology for characterization of function of the DE genes. The clustering results were filtered with an enrichment threshold of 0.001. The annotation clusters obtained were named according to function and the enrichment score (based on the p-values and the counts) were used to create appropriate plots illustrating the DE.

![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/Cell_cycle_plot_double.png)

![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/DNA_RNA_binding_plot_double.png)

![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/Organelles_plot_double.png)

![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/Proteins_plot_double.png)

The four plots above shows genes in the mentioned clusters with a higher expression in each cell department (total or cyto). 

![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/chromosome_plot_circle.png)

Some chromosomes contain more DE genes than others as can be seen in the figure above. 

These are the figure we have on our poster together with a flowchart showing the project outline. And now I think I am ready for the presentation tomorrow (:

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