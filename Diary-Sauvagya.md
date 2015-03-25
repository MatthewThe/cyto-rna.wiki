"The more the merrier in high-throughput biology"

As instructed at the end of the evaluation form, here goes the quotation. 


**March 19,2015**

-We got the poster printed from the facility at Albanova this morning.

-Looking forward for tomorrow´s poster presentation session. 


**March 18,2015**

-Final day of work, working together at Nymble. 

-Matthew has made the bar plot of chromosomes to represent the background distribution.
![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/chromosome_plot.png)

-Matilda is working on the layout of the poster.

-I am working on the Venn Diagram, though it seems to be quite hard to come up with a color plan which matches the poster layout.

-To make the total vs. cytoplasm, I am writing a python script to calculate the number of deferentially expressed genes to run on the new HTSeq results.

-Finally finished making the Venn Diagrams. The hig in cyto looks like this:
![](https://cloud.githubusercontent.com/assets/11082540/6745648/8211b006-ceba-11e4-9387-72f55bb832d1.jpg)

-Some chromosomes contain more DE genes than others as can be seen in the figure above.

-We chose four categories to focus based on the DAVID analysis results: Cell cycle, Proteins, Organelles and DNA/RNA binding and processing.
![](https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Cell_cycle_plot_double.png)
![](https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Proteins_plot_double.png)
![](https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Organelles_plot_double.png)
![](https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/DNA_RNA_binding_plot_double.png)


-We are using the functional annotation clustering results and group the clusters by themselves into 4 categories. We can produce bar plots with the enrichment scores on the y-axis.

-The Rose Plot seems to be a very appealing to handle the issue of representing a large number of plots to sum them up into one graph.![](https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/chromosome_plot_circle.png) 
 
**March 17,2015**

-We had a meeting at Albanova this afternoon to discuss about the results Matthew has found together.

-I have presented the two poster template I had made over the weekend.

-We have finally decided upon the poster layout and design.

-I will make a Venn diagram of the DE and non-DE genes.

-Matthew will make a flowchart of the data processing.

**March 14,2015**

-DAVID might be another good candidate to analyze lists of genes. Contrary to PantherDB, DAVID also presents some p-values (how are these calculated?) which hopefully automatically takes into account the occurance frequency of common GO terms.

-Matthew has taken up the responsibility to do the analysis DAVID analysis.

-The new results seem to be significantly promising which increases our gene count by 2000-5000 per cell line. 

-Summary DE genes, higher in total at FDR 1%:

* A431: 2778
* U251: 2040
* U2OS: 1260
* Intersection of A431 and U251 : 1642 (union: 3176)
* Intersection of A431 and U2OS : 910 (union: 3128)
* Intersection of U251 and U2OS : 892 (union: 2408)
* Intersection of all gene sets: 783 (union: 3417)

-Summary DE genes, higher in cyto at FDR 1%:
* A431: 2384
* U251: 1994
* U2OS: 747
* Intersection of all gene sets: 349 (union: 3189)
* Intersection of A431 and U251 : 1352 (union: 3026)
* Intersection of A431 and U2OS : 420 (union: 2711)
* Intersection of U251 and U2OS : 513 (union: 2228)


**March 13,2015**

-We had a meeting over hangout this evening.

-It seems Matilda has to run both the HTSeq and DESeq for the three cell lines with the -s no flag we get some significant number of deferentially expressed genes.

-Matthew is going to look for some more tools for gene interpretation. 

-I will start making the initial layouts for the poster.

-We are going to send an e-mail to Benjamin and Olof to ask whether approaching the project in a right way and ask for some suggestion about how to wrap up the results.


**March 11,2015**

-Looking at the results of the DESeq categorized according to the different FDR levels.

-Initially the results seems convincing.

-Waiting for Matthew to do some further analysis on the data to plot some graphs to find any expressional pattern.

-Going through the _Akan et al. 2012_ paper meanwhile to gather up some detailed description about the cell lines we are dealing with.

-Matthew has plotted some graphs based on the DESeq results, my initial impression of them is nothing striking, attributes seem to be random and scattered, not directing towards any specific pattern.

-Summary of intersections:

* Intersection of all gene sets: 34 (union: 504)
* Intersection of A431 and U251 : 147 (union: 477)
* Intersection of A431 and U2OS : 36 (union: 282)
* Intersection of U251 and U2OS : 63 (union: 427)

-Summary of intersections and unions if only genes higher DE expressed in cytoplasm are considered:

* Intersection of all gene sets: 11 (union: 212)
* Intersection of A431 and U251 : 50 (union: 205)
* Intersection of A431 and U2OS : 12 (union: 107)
* Intersection of U251 and U2OS : 21 (union: 173)

-Higher DE expressed in total-RNA:

* Intersection of all gene sets: 23 (union: 293)
* Intersection of A431 and U251 : 96 (union: 273)
* Intersection of A431 and U2OS : 24 (union: 175)
* Intersection of U251 and U2OS : 42 (union: 254)


-The number of gene counts is not impressive at all, there are quite a few in count.


**March 10,2015**

-DESeq documentation we derived that a negative value in the log2foldChange means that it is higher expressed in total RNA and a positive value indicates that it is higher expressed in the cytoplasm.

**March 9,2015**

-Today we had the poster presentation seminar. Lars made it clear to us what they expect from us on our respective posters.

-We got a fairly good idea about the grading and the format of the exam. 

-Had a short group meeting with Matthew and Matilda after the seminar. We have decided upon to create three different file sets with 1%, 5% and 10% FDR cutoff to see the difference in gene counts.

-http://geneontology.org/ seems to be a good resource for collecting information about genes. 
 


**March 8,2015**

-It seems like Matilda is having a hard time to run DESeq on Uppmax to examine the differential expressions in the tissues(R/Bioconductor).

-The DESeq results are uploaded on the /proj/g2015009/nobackup/cyto-rna/data/STAR/ on Uppmax.



**March 7,2015**

-Matilda managed to finished the HTSeq for all the cell lines today. The result files are up on /proj/g2015009/nobackup/cyto-rna/data/STAR/ on uppmax. 

-Going through the HTSeq results while awaiting for Matilda to complete the DESeq.


**March 6,2015**

-Matilda is trying to finish the work with the HTSeq, but it seems that she is facing some problem accessing UPPMAX, hopefully it will be sorted out soon.

-The _Werne Solnestam et al. 2012_ paper gives a good insight on differential expression and it is clear from the paper that DESeq is an essential tool for our progress on this project.


**March 5,2015**

-Started studying the Garber et al.(2011) paper and I can see Matthew has suggested another paper. I will go through it if I get any time tomorrow.

-We are supposed have a video/voice conference tomorrow, where our main agenda would be to expedite the HTSeq process and confirm our tool for differential expression. 

**March 4,2015**

-Unfortunately Matilda could not perform HTSeq last night.

-As Uppmax is down now, we have to wait for the results till March 6th, when it's supposed to be up again.



**March 3,2015**

-Attended the seminar today, got to know about the progress about the other projects and the people's experience during the process.

-Our progress seems to be satisfactory as we have been successful to fulfill our target deadlines so far.

-Next task is going to be HTSeq performed by Matilda on the STAR data, preferably by tonight.

-UPPMAX will be down for maintenance purpose on March 4th and 5th,2015.  


**March 2,2015**

-Started doing FastQC on UPPMAX. I am using the fasqc 0.11.2 Version of it as it is the latest release and they have 

* Fixed incorrect warn/fail defaults for per-seq quality plot

* Fixed memory leaks in Kmer and per-seq quality modules

* Added an option to use a custom limits file

* Fixed a bug in the naming of the folder inside the zip output file

* Fixed a bug in the --extract option

-The fastqc command run was successful on the first go as I didn't get any major error message.

-I had to access the raw_data from /proj/g2015009/cytoplasm/ as I have got 32 GB of memory space on my home directory.So, I could not store the raw data on my own directory.

-The results for FastQC run on our data has drawn my attention on some quality check features. It is better to list down the assessment parameters for further reference.

-**Basic Statistics**

This module never raises an error or warning.

-**Per Base Sequence Quality**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_base_quality.png)

-A warning will be issued if the lower quartile for any base is less than 10, or if the median for any base is less than 25.

-This module will raise a failure if the lower quartile for any base is less than 5 or if the median for any base is less than 20.

-**Per Sequence Quality Scores**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_sequence_quality.png)

-A warning is raised if the most frequently observed mean quality is below 27 - this equates to a 0.2% error rate.

-An error is raised if the most frequently observed mean quality is below 20 - this equates to a 1% error rate.

-**Per Base Sequence Content**

-![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_base_sequence_content.png)

-This module issues a warning if the difference between A and T, or G and C is greater than 10% in any position.

-This module will fail if the difference between A and T, or G and C is greater than 20% in any position.


-**Per Sequence GC Content**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_sequence_gc_content.png)

-A warning is raised if the sum of the deviations from the normal distribution represents more than 15% of the reads.

-This module will indicate a failure if the sum of the deviations from the normal distribution represents more than 30% of the reads.

-**Per Base N Content**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_base_n_content.png)

-This module raises a warning if any position shows an N content of >5%..

-This module will raise an error if any position shows an N content of >20%.

-**Sequence Length Distribution**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/sequence_length_distribution.png)

-This module will raise a warning if all sequences are not the same length.

-This module will raise an error if any of the sequences have zero length.

-**Duplicate Sequences**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/duplication_levels.png)

-This module will issue a warning if non-unique sequences make up more than 20% of the total.

-This module will issue a error if non-unique sequences make up more than 50% of the total.

-**Overrepresented Sequences**

-This module will issue a warning if any sequence is found to represent more than 0.1% of the total.

-This module will issue an error if any sequence is found to represent more than 1% of the total.

-**Adapter Content**

-This module will issue a warning if any sequence is present in more than 5% of all reads.

-This module will issue a warning if any sequence is present in more than 10% of all reads.

-**Kmer Content**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/kmer_profiles.png)

-This module will issue a warning if any k-mer is imbalanced with a binomial p-value <0.01.

-This module will issue a warning if any k-mer is imbalanced with a binomial p-value < 10^-5.

-**Per Tile Sequence Quality**

![](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/per_tile_quality.png)

-This module will issue a warning if any tile shows a mean Phred score more than 2 less than the mean for that base across all tiles.

-This module will issue a warning if any tile shows a mean Phred score more than 5 less than the mean for that base across all tiles.

-I've put all the FastQC out put data in the directory  /proj/g2015009/webexport/ (.html+.zip) so everyone can access the results.

**March 1,2015**

-Finally fixed the UPPMAX access issue with Cisco Anyconnect Secure Mobility Client (VPN Proxy); hopefully I will be able to perform the FastQC on the data set tomorrow.

-Had a look at the STAR outputs which have been done by Matthew. It's in the directory /proj/g2015009/nobackup/cyto-rna/data/STAR.

-The output seems to be good. 

-The U2OS set shows 86% uniquely mapped, 9% unmapped and 5% multiple loci mapped which is considerably a good result.  


**February 28, 2015**


-As I am not being able to access UPPMAX till now, so I have decided to look for some literature on DESeq, asof now it seems to be the most preferred tool of choice by the group for differential expression. 

-Started reading Anders and Huber's paper(2010) on DESeq.

-Got to understand the importance of statistical methodology for sequence count data. 


**February 27, 2015**

-I am still facing a problem logging in to my UPPMAX account, tried both from Linux and Windows platform, but got the same disappointing errors in both the cases. 

-Tried to use the ssh command; but got the error all the time:
ssh sauvagya@milou.uppmax.uu.se
ssh_exchange_identification: read: Connection reset by peer

-I am kind of annoyed now with this problem.

-Contacted Benjamin Sigurgeirsson regarding this issue.

-Benjamin is trying to upload the raw data on the project folder, so I can download it and work on it locally; but it doesn't seem to a viable option as the data is ~90 GB.

-Had a meeting with the other group members at KTH this afternoon.

-We have decided upon using HTSeq for the read count and quality control measure after the mapping is done.

-I have not got any reply back from the uppmax support regarding the access issue. 


**February 26, 2015**


-Found the basic information about FastQC on the developer's website 
[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)


-Initially it looks good and stable as it mature coded and runs on JAVA Runtime environment.

-I have faced a problem connecting with the UPPMAX account from my system, hope it's a temporary error.



**February 25, 2015**


-Conference call with the other members of the group to assign tasks.

-We came upon with the conclusion that we need to look at the quality of the data we have in hands.

-To perform the initial quality check, FastQC seems to be a trustworthy option.

-I am responsible to perform the FastQC, when I am done, Matthew is supposed to take over the task to perform the STAR as we have decided to use it for the mapping previously.

-Before I start performing the FastQC, I need to go through some articles related to its' performance studies.

-As the quality control has not been discussed in the lectures in details, I have to put my own effort to find some satisfactory proof to convince myself for performing FastQC.    



**February 24, 2015**


-Started reading Akan et al. (2013) paper.

-They have used three human cancer cell line data (A431, U251MG and U2OS).

-The data supplied about using the mapping tools are not sufficient in my opinion.
 
-TopHat has been used in their experiment.

-The filtering depending on the z-value and p-value seemed to be interesting. 

-Got the reference of  Engström et al. 2013 paper from Matthew’s journal yesterday. Will check it out in a while.

-Started reading the  Engström et al. 2013 paper.

-Suggests specifically the methods for aligning spliced data set (which is exactly our case):

•	GSNAP

•	MapSplice

•	PALMapper

•	ReadsMap

•	STAR

•	TopHat

•	GEM (alignment pipeline)

•	PASS (alignment pipeline)

•	GSTRUCT (alignment pipeline)

•	BAGET (alignment pipeline)

-The size of data they have used in their experiment seems to a good criteria match for our data set.

-They have dealt with 76 bp, paired end (in a contrary, we have singe end data set) data. 1.3B reads for human and 100M reads for mouse.

-GSTRUCT and GSNAP seems to be more reliable.

-On the other hand, STAR is a good option as it maintains a good balance between time efficiency and accuracy (180X faster than GSTRUCT and GSNAP).

-I would like to go with GSNAP, RUM, STAR and TopHat2(with Bowtie1) [as the results shown in the Kim et al. (2013) paper on TopHat2 shows its’ accuracy for single ended data is impressive].



**February 22, 2015**



- Started reading Solenstam et al.’s (2013) paper.

-They have got a total of 908M reads amongst 15000 detected genes which indicates a median of 40M reads/sample.

-400 to 1400 were detected in different amounts in the cytoplasmic and total RNA fractions.

-They have used four tools for their sequence mapping and analysis:

•	TopHat(Trannell C et al., 2009)[version 1.1.4; aligned with human reference genome hg19].

•	SAMtools(Li H et al., 2009)[version 0.1.8] (exceptions were made for –solexa1.3-quals –p 8 – GTF Homo_sapiens. GRCh37.59.gtf) [annotations downloaded from UCSC browser for ensembl and RefSeq). 

•	DESeq

•	HTSeq

-Akan et al.(2013) had taken up same kind of approach to deal with the data set they had. It will be interesting to go through their findings for our work.



**February 21st, 2015**



-Started reading Olof’s Transcriptomics: RNA-Seq handout.

-Three Major aspects of RNA-Seq according to Garber et al.(2012) paper:
(i) read mapping, (ii) transcriptome reconstruction and (iii) expression quantification.

-We need to use spliced aligners for mapping the reads.

-From the Garber et al. paper, the prospective tools summed up are as follows:

•	MapSplice –Exon-first

•	SpliceMap-Exon-first

•	TopHat-Exon-first

•	GSNAP-Seed-extend

•	QPALMA-Seed-extend

- There had been some updates and advancements over them as the paper is 3 years old.
 
- Pros: Aligning reads to a reference genome. Allows for the identification of novel splice junctions.

-Hatem et al.(2013) has presented a promising list of 9 different tools which they have used for their benchmarking test using synthetic data and real RNA-Seq data.

- The tools they have used for benchmarking were as follows:

•	Bowtie

•	Bowtie2

•	BWA

•	SOAP2

•	MAQ

•	RMAP

•	GSNAP

•	Novoalign

•	mrsFAST (mrFAST)

- The two alignments MAQ and RMAP are based on building hash tables for the reads, whereas the remaining tools are based on indexing the reference genome.

- Their approach is somewhat promising but, it seems that they have put an emphasis on unspliced alignment as there is no definitive mention of observing any spliced alignment is the results.

- Henceforth, in my opinion it might be irrelevant to the dataset we have in hands.




**February 20th, 2015**

We have got assigned to the project work yesterday; 02/19/2015.

Project name: Comparison of total and cytoplasmic RNA expression in three human cell lines

Team members: Matilda Berkell Sauvagya Manna Matthew The

First task: 02/20/2015

Presenting a rough and brief overview (2-3 slides) of the entire project for our own understandings and for the peers as well.