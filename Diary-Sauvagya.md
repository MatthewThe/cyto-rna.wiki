**# February 24, 2015**


-Started reading Akan et al. (2013) paper.

-They have used three human cancer cell line data (A431, U251MG and U2OS).

-The data supplied about using the mapping tools are not sufficient in my opinion.
 
-TopHat has been used in their experiment.

-The filtering depending on the z-value and p-value seemed to be interesting. 

- Got the reference of  Engström et al. 2013 paper from Matthew’s journal yesterday. Will check it out in a while.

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



**# February 22, 2015**



- Started reading Solenstam et al.’s (2013) paper.

-They have got a total of 908M reads amongst 15000 detected genes which indicates a median of 40M reads/sample.

- 400 to 1400 were detected in different amounts in the cytoplasmic and total RNA fractions.

-They have used four tools for their sequence mapping and analysis:

•	TopHat(Trannell C et al., 2009)[version 1.1.4; aligned with human reference genome hg19].

•	SAMtools(Li H et al., 2009)[version 0.1.8] (exceptions were made for –solexa1.3-quals –p 8 – GTF Homo_sapiens. GRCh37.59.gtf) [annotations downloaded from UCSC browser for ensembl and RefSeq). 

•	DESeq

•	HTSeq

-  Akan et al.(2013) had taken up same kind of approach to deal with the data set they had. It will be interesting to go through their findings for our work.



**# February 21st, 2015**



-Started reading Olof’s Transcriptomics: RNA-Seq handout.

-Three Major aspects of RNA-Seq according to Garber et al.(2012) paper:
(i) read mapping, (ii) transcriptome reconstruction and (iii) expression quantification.

-We need to use spliced aligners for mapping the reads.

- From the Garber et al. paper, the prospective tools summed up are as follows:

•	MapSplice –Exon-first

•	SpliceMap-Exon-first

•	TopHat-Exon-first

•	GSNAP-Seed-extend

•	QPALMA-Seed-extend

- There had been some updates and advancements over them as the paper is 3 years old.
 
-  Pros: Aligning reads to a reference genome. Allows for the identification of novel splice junctions.

- Hatem et al.(2013) has presented a promising list of 9 different tools which they have used for their benchmarking test using synthetic data and real RNA-Seq data.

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




**# #February 20th, 2015**

We have got assigned to the project work yesterday; 02/19/2015.

Project name: Comparison of total and cytoplasmic RNA expression in three human cell lines

Team members: Matilda Berkell Sauvagya Manna Matthew The

First task: 02/20/2015

Presenting a rough and brief overview (2-3 slides) of the entire project for our own understandings and for the peers as well.