Running htseq-count for one file:
samtools view 01_total_U2OS_1.outputAligned.sortedByCoord.out.bam -o 01_total_U2OS.sam

htseq-count -m intersection-strict -t exon -i gene_id 01_total_U2OS.sam /proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf > htseqcount_01_total_U2OS_out.txt

Genomic features (file):
/proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf
This is the same annotation file that was used in Lab 3.

STAR data:
/proj/g2015009/nobackup/cyto-rna/data/STAR/




### 20 Feb Presentation day!

Today the first of the three seminars took place. We presented our project to the rest of the group and started planning deadlines for the project outline. Since I am not so familiar with Git I will start by playing around with it a little to become more familiar with it . On Wednesday next week, we are supposed to have made a list of suggestions of trimming and mapping tools for our data. We will then decide on which of these we will use and start looking in to how to use them. The list of tool suggestions is to be posted here on the wiki.


### 20 Feb

Hello world!