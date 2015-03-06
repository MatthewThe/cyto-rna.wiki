**6 March**

_Voice chat meeting:_
I will look into DEseq and will start to work with it as soon as the htseq is ready. The goal is to finish it before the next seminar on Monday, so we can evaluate if something needs redoing etc.

**3 March**

I tried samtools view file.bam | htseq-count (options) - GTF > counts.txt in order to prevent the need of converting BAM files to SAM files before running htseq-count, but failed. Only ran htseq for one data set. I tried running it for several, but I got kicked out from uppmax every time I tried.

Running htseq-count for one file:
samtools view 10_total_A431_1.outputAligned.sortedByCoord.out.bam -o 10_total_A431.sam

htseq-count -m intersection-strict -t exon -i gene_id 10_total_A431.sam /proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf > htseqcount_10_total_A431_out.txt

Genomic features (file):
/proj/g2015009/BB2490/LAB3/hg19.RefSeq.refFlat.gtf
This is the same annotation file that was used in Lab 3.

STAR data:
/proj/g2015009/nobackup/cyto-rna/data/STAR/

---------------------------------------- *** ----------------------------------------

_Because of me moving, the discipline of writing in the log has been more or less absent. Therefore I will try to briefly summerize my work._

---------------------------------------- *** ----------------------------------------

**23 February**



**20 February -- Presentation day!**

Today the first of the three seminars took place. We presented our project to the rest of the group and started planning deadlines for the project outline. Since I am not so familiar with Git I will start by playing around with it a little to become more familiar with it . On Wednesday next week, we are supposed to have made a list of suggestions of trimming and mapping tools for our data. We will then decide on which of these we will use and start looking in to how to use them. The list of tool suggestions is to be posted here on the wiki.

**20 February**

Hello world!