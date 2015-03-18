### 18 Mar 2015
* Working on poster in Nymble
  * Flowchart might take too much space
  * Bar plot of chromosomes, we need a background distribution to show the significance.
<br /><img src="https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/chromosome_plot.png" />
  * Background distribution could be grabbed from the Ensembl genome browser, though labour intensive..
  * We are using the functional annotation clustering results and group the clusters by themselves into 4 categories. We can produce bar plots with the enrichment scores on the y-axis.
  * Do we have too many plots? Changing the chromosome plot to a circular bar plot (rose plot) for some variation.
  * We will meet up on hangouts at 6 again to discuss how to finish the poster. We can meet on hangouts tomorrow as well to prepare for the presentation.
* Circular bar chart of the chromosomes done:
<br /><img src="https://raw.githubusercontent.com/MatthewThe/cyto-rna/master/results/150318_DAVID_chromosome_stats/chromosome_plot_circle.png" />
* Possible figure text: "Genes on chromosomes 11, 16, 17, 19 and 22 are enriched in cytoplasmic-RNA and on chromosomes 2, 3, 4, 5 and 12 in total-RNA (1% FDR threshold)"
* Bar plot for the category cell cycle:
<br /><img src="https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Cell_cycle_plot_double.png" />
* Figure text: "Localization of chromosomes in the nucleus results in higher expressed genes concerning the cell cycle and chromosomes."
* Bar plot for the category proteins:
<br /><img src="https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Proteins_plot_double.png" />
* Figure text: "Metabolic and cell signaling processes (P-loop, GTP binding, GTPase and kinase) and protein regulating genes are higher expressed in total RNA, possibly indicating that cell regulation takes place from nucleus. Helicases, also highly expressed in total RNA, split DNA strands located in the nucleus. The ambiguous results for kinase and GTPase activity between total and cytoplasmic RNA could use further investigation."
* Bar plot for the category organelles:
<br /><img src="https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/Organelles_plot_double.png" />
* Figure text: "Surprising higher expression of genes related to ER and cytoskeleton in total RNA, might indicate that regulation takes place from nucleus. Respiration genes higher expressed in cytoplasmic RNA due to mitochondria localization"
* Bar plot for the category DNA/RNA binding:
<br /><img src="https://github.com/MatthewThe/cyto-rna/raw/master/results/150318_DAVID_chromosome_stats/DNA_RNA_binding_plot_double.png" />
* Figure text: "DNA related genes for repair (incl. BRCT) and binding (incl. zinc fingers) higher expressed in total RNA due to localization of DNA in nucleus. In cytoplasm, protein assembly genes (WD40 repeats) are higher expressed, a process usually taking place outside the nucleus. Surprising higher expression of Zinc fingers and DNA repair in cytoplasmic RNA and WD40 repeats in total RNA."

### 17 Mar 2015
* Going through each of the databases in DAVID for the A431 cell line (the largest set) and list if there are any significant hits using a Benjamini-FDR cutoff of 1%
* High in cyto A431 (1870 gene ids found out of 2384):

Category | %genes high cyto | hits high cyto | %genes high total | hits high total
:--------|-------:|-----:|-------:|-----:
**Disease** ||||
GENETIC_..._DISEASE | 12% | None | 14% | None
GENETIC_..._DISEASE_CLASS | 12% | None | 14% | **1**
OMIM | 12% | None | 18% | None
**Functional categories** ||||
COG_ONTOLOGY | 11% | None | 13% | **3**
PIR_SEQ_FEATURE | 6% | None | 8% | **5**
SP_COMMENT_TYPE | 92% | **8** | 96% | **14**
SP_PIR_KEYWORDS | 95% | **9** | 98% | **52**
UP_SEQ_FEATURE | 95% | **6** | 98% | **30**
**Gene ontology** ||||
GOTERM_BP_FAT | 67% | **3** | 75% | **86**
GOTERM_CC_FAT | 59% | **8** | 58% | **66**
GOTERM_MF_FAT | 65% | **6** | 71% | **39**
PANTHER_BP_ALL | 60% | **2** | 67% | **20**
PANTHER_MF_ALL | 63% | **4** | 68% | **20**
**General annotation** ||||
CHROMOSOME | 97% | **5** | 99% | **9**
CYTOBAND | 97% | **29** | 98% | **1**
ENTREZ_GENE_SUMMARY | 46% | None | 52% | None
HOMOLOGOUS_GENE | 93% | None | 98% | None
OFFICIAL_GENE_SYMBOL | 98% | None | 99% | None
PIR_SUMMARY | 49% | None | 54% | None
SP_COMMENT | 89% | **1** | 95% | **10**
**Literature** ||||
GENERIF_SUMMARY | 57% | None | 71% | None
HIV_INTERACTION_PUBMED_ID | 6% | None | 10% | None  
PUBMED_ID | 97% | **35** | 98% | **103**
**Main Accessions** ||||
ENSEMBL_GENE_ID | 100% | None | 100% | None
ENTREZ_GENE_ID | 98% | None | 99% | None
**Pathways** ||||
BBID | 2% | None | 2% | None
BIOCARTA | 6% | None | 10% | None
EC_NUMBER | 25% | None | 26% | **2**
KEGG_PATHWAY | 24% | **1** | 28% | **7**
PANTHER_PATHWAY | 13% | None | 16% | **4**
REACTOME_PATHWAY | 16% | **1** | 21% | **2**
**Protein Domains** ||||
BLOCKS | 48% | **1** | 51% | None
COG_NAME | 11% | None | 13% | None
INTERPRO | 84% | **3** | 90% | **18**
PANTHER_FAMILY | 84% | None | 92% | None
PANTHER_SUBFAMILY | 58% | None | 63% | None
PFAM | 83% | **4** | 88% | **3**
PIR_SUPERFAMILY | 32% | None | 36% | None
PRINTS | 19% | None | 20% | **1**
PRODOM | 17% | None | 14% | **2**
PROFILE | 47% | **3** | 50% | **7**
PROSITE | 57% | **6** | 61% | **20**
SCOP_CLASS | 7% | None | 11% | None
SCOP_FAMILY | 7% | None | 11% | None
SCOP_FOLD | 7% | None | 11% | None
SCOP_SUPERFAMILY | 7% | None | 11% | None
SMART | 46% | **1** | 50% | **5**
SSF | 22% | None | 22% | **1**
TIGRFAMS | 9% | None | 9% | None
**Protein Interaction** ||||
BIND | 25% | None | 37% | None
DIP | 6% | None | 10% | None
HIV_INTERACTION | 6% | None | 10% | None
HIV_INTERACTION_CATEGORY | 6% | None | 10% | None
MINT | 33% | None | 40% | None
NCICB_CAPATHWAY_INTERACTION | 9% | None | 15% | None
REACTOME_INTERACTION | 12% | None | 17% | **79**
UCSC_TFBS | 95% | **106** | 98% | **97**
**Tissue expression** ||||
CGAP_EST_QUARTILE | 77% | **301** | 80% | **>1000**
CGAP_SAGE_QUARTILE | 76% | **223** | 79% | **203**
GNF_U133A_QUARTILE | 70% | **20** | 80% | **41**
PIR_TISSUE_SPECIFICITY | 29% | None | 32% | **2**
UNIGENE_EST_QUARTILE | 81% | **48** | 86% | **50**
UP_TISSUE | 93% | **9** | 96% | **33**

* Here are some comments on the statistical figures presented by DAVID: http://www.nature.com/nprot/journal/v4/n1/fig_tab/nprot.2008.211_T2.html
* I used the Functional Annotation Clustering on the default categories with an EASE threshold of 0.001. Unfortunately we cannot threshold on FDR values, but 0.1% p-value comes somewhat in the neighborhood of 1% FDR for most terms.
* For higher expression in cyto, the following clusters appear:
  1. [Mitochondrion](http://en.wikipedia.org/wiki/Mitochondrion)/Organelle (membrane); enrichment score: 5.44
  2. Metabolic processes, [tranferase](http://en.wikipedia.org/wiki/Transferase), [kinases](http://en.wikipedia.org/wiki/Kinase)/phophorylation, nucleotide/[nucleoside](http://en.wikipedia.org/wiki/Nucleoside) binding; enrichment score: 4.95
  3. [GTPase regulator activity](http://en.wikipedia.org/wiki/GTPase-activating_protein), [Pleckstrin homology](http://en.wikipedia.org/wiki/Pleckstrin_homology_domain); enrichment score: 4.86
  4. DNA metabolic process/repair; enrichment score: 3.98
  5. DNA modification/[catabolic process](http://en.wikipedia.org/wiki/Catabolism); enrichment score: 3.77
  6. [WD40 repeat](http://en.wikipedia.org/wiki/WD40_repeat); enrichment score: 3.64
  7. [Zinc/metal binding](http://en.wikipedia.org/wiki/Zinc_finger); enrichment score: 3.37
  8. [Ribosome, translational elongation](http://en.wikipedia.org/wiki/Translation_%28biology%29); enrichment score: 3.16
* For higher expression in total, the following clusters appear:
  1. nucleotide/nucleoside/atp binding; enrichment score: 22.97
  2. organelle/nuclear lumen, nucleoplasm, nucleolus; enrichment score: 20.84
  3. non-membrane bounded organelle, cytoskeleton; enrichment score: 19.79
  4. catabolic processes; enrichment score: 18.41
  5. cell cycle/division, mitosis; enrichment score: 18.32
  6. protein transport/localization; enrichment score: 16.3
  7. endoplasmatic reticulum; enrichment score: 13.61
  8. cytoskeleton, centrosome, microtubule cytoskeleton/organizing center; enrichment score: 13
  9. DNA damage/repair; enrichment score: 11.85
  10. chromosome, chromatin; enrichment score: 11.35
  11. kinetochore, condensed chromosome; enrichment score: 10.86
  12. protein modification by conjugation, protein ubiquitination; enrichment score: 9.42
  13. Metabolic processes, [tranferase](http://en.wikipedia.org/wiki/Transferase), [kinases](http://en.wikipedia.org/wiki/Kinase)/phophorylation, nucleotide/[nucleoside](http://en.wikipedia.org/wiki/Nucleoside) binding; enrichment score: 7.95
  14. ubl conjugation, isopeptide bond, cross link Lys-Gly; enrichment score: 7.54
  15. endoplasmatic reticulum membrane, nuclear envelope; enrichment score: 7.16
  16. [helicase](http://en.wikipedia.org/wiki/Helicase); enrichment score: 6.48
  17. chromosome/sister chromatid segregation; enrichment score: 6.19
  18. (cytoplasmic) vesicle; enrichment score: 6.02
  19. nuclear envelope/port, RNA transport/localization, translocation; enrichment score: 5.54
  20. vesicle mediated transport, membrane organization/invagination, endocytosis; enrichment score: 5.52
  21. interphase/G1-S transition of mitotic cell cycle; enrichment score: 5.33
  22. DNA replication; enrichment score: 5.27
  23. protein/macromolecular complex biogenesis/assembly; enrichment score: 5.25
  24. chromosome/chromatin organization; enrichment score: 5.09
  25. WD40 repeat; enrichment score: 5.07
  26. [HECT domain](http://en.wikipedia.org/wiki/HECT_domain); enrichment score: 5.03
  27. Endoplasmatic reticulum targeting sequence/lumen; enrichment score: 5.02
  28. regulation of microtubule/organelle/centrosome; enrichment score: 4.86
  29. protein targeting/localization, nuclear transport; enrichment score: 4.78
  30. protein folding, unfolded protein binding, chaperone; enrichment score: 4.62
  31. flexible hinge; enrichment score: 4.56
  32. (actin) cytoskeleton organization; enrichment score: 4.5
  33. actin binding, cytoskeletal binding; enrichment score: 4.35
  34. GTP binding, GTPase activity/binding; enrichment score: 4.2
  35. Tetratricopeptide region; enrichment score: 4.13
  36. Zinc-finger PHD-type; enrichment score: 4.1
  37. (m)RNA processing; enrichment score: 4.09
  38. ubiquitin; enrichment score: 3.99
  39. apicolateral plasma membrane, cell-cell junction; enrichment score: 3.78
  40. phosphoinositide/phospholipid binding, PX domain; enrichment score: 3.78
  41. HEAT 1/2/3/4/5 repeat; enrichment score: 3.71
  42. GTPase activator/regulator activity; enrichment score: 3.57
  43. signaling pathways; enrichment score: 3.46
  44. translation (initiation) factor activity;  enrichment score: 3.43
  45. centrosome organization/cycle; enrichment score: 3.42
  46. BRCT domains; enrichment score: 3.3
  47. CH domains; enrichment score: 3.29
  48. isotope switching, somatic recombination/diversification of immunoglobins during immune response;  enrichment score: 3.22
* Meeting at Albanova:
  * Poster outline and template are made
  * Matilda will generate more DAVID statistics similar to those above
  * Sauvagya will make a Venn diagram of the DE and non-DE genes
  * I will make a flowchart of the data processing

### 16 Mar 2015
* The results with the new flag for HT-seq greatly improves the results with 2000-5000 DE genes per cell line.
* Summary DE genes, higher in total at FDR 1%:
```
A431: 2778
U251: 2040
U2OS: 1260
Intersection of A431 and U251 : 1642 (union: 3176)
Intersection of A431 and U2OS : 910 (union: 3128)
Intersection of U251 and U2OS : 892 (union: 2408)
Intersection of all gene sets: 783 (union: 3417)
```
* Summary DE genes, higher in cyto at FDR 1%:
```
A431: 2384
U251: 1994
U2OS: 747
Intersection of all gene sets: 349 (union: 3189)
Intersection of A431 and U251 : 1352 (union: 3026)
Intersection of A431 and U2OS : 420 (union: 2711)
Intersection of U251 and U2OS : 513 (union: 2228)
```
* The Ensembl gene IDs are apparently concatenated with a Gencode version number. To get the original Ensembl gene ID, split off the part after the `.`.
* Looking at the chromosome annotations, the total RNA reads are overrepresented on chromosomes 2, 5, 12, 4 (in that order, sorted by q-value 1% FDR), while cyto RNA reads are overrepresented on chromosomes 19, 17, 16, 22, 11.
* Under GO-terms the abbreviations mean: BP = biological processes, CC = cellular componenents, MF = molecular function. FAT stands for a filtered version which excludes very broad terms.
* Panther is integrated in DAVID under the gene ontology category (the 2 last entries)
* The functional annotation clustering seems to cluster based on the common genes, resulting in a non-redundant list of terms.
* [Pleckstrin homology](http://en.wikipedia.org/wiki/Pleckstrin_homology_domain) terms seem to be a bit higher expressed in the cyto reads. This might not be too surprising, since it is involved in intracellular signaling.
* SP_PIR_KEYWORD stands for Swiss-Prot (SP) and Protein Information Resource (PIR) keywords (as mentioned in [this study](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3306320/), which seems to use DAVID or something similar to visualize gene set results)
* UP_SEQ_FEATURE is UniProt sequence feature.
* Found a [tutorial](http://www.cs.wustl.edu/~zhang/teaching/cs517/Spring12/CourseProjects/david_tut/david_tut.htm) for DAVID.
* Most of the unmapped gene ids in David are in the 23k or higher range, so these might be new genes from the h38 genome that were not present yet in h19. The higher in cyto for A431 suffers quite heavily from this fail in mapping, getting reduced from 2.3k to 1.8k.

### 13 Mar 2015
* Meeting over hangouts:
  * Matilda is redoing HT-seq + DESeq with the `-s no` flag for HT-seq
  * We will all look for more tools to analyze lists of genes
  * Ask Olof and Benjamin if we are on the right track with our DESeq result analysis
  * Sauvagya will start on some poster lay-outs
* [DAVID](http://david.abcc.ncifcrf.gov/list.jsp) might be another good candidate to analyze lists of genes. Contrary to PantherDB, DAVID also presents some p-values (how are these calculated?) which hopefully automatically takes into account the occurance frequency of common GO terms.

### 11 Mar 2015
* Number of differentially expressed genes from the DESeq results:

cell line | 1% FDR | 5% FDR | 10% FDR
----------|-------:|-------:|--------:
A431 | 226 | 425 | 586
U251 | 398 | 641 | 837
U2OS | 98 | 176 | 246

* More information about the cell lines from _Akan et al. 2012_:
  * A431: cell line for epidermoid carcinoma; 3,359 publications; epidermoid carcinoma in the vulva of an 85-year-old patient; This cell line expresses high levels of epidermal growth factor receptor (EGFR) and is often used to investigate cell proliferation and apoptosis. 
  * U251MG glioblastoma cell line (over 1,200 published articles) established from a male's brain tissue   
  * U2OS is an osteosarcoma cell line derived from a 15-year-old female. Osteosarcoma tumors arise from cells of mesenchymal origin that differentiate to osteoblasts. It is the most common form of bone cancer, responsible for 2.4% of all malignancies in pediatric patients, and its triggers are currently not known. U2OS is a common choice for osteosarcoma research: 35% of the articles associated with the osteosarcoma Medical Subject Headings (MeSH) term in the PubMed database have used this cell line.
* There are 34 genes that are differentially expressed at 1% FDR in all three cell lines:
```
AHSA2
AMH
AP1G1
BAAT
BRD1
C1orf213
C5orf20
C9orf82
CASC2
CHMP5
COQ10A
DEK
DERL3
EPHB3
HYAL3
LAPTM4A
LGALS3
LOC387646
LRDD
MMP7
PAX7
PCBP4
SERPINF2
SLC12A2
SLC7A14
TECPR2
TMEM14C
TOM1
TSPAN4
TWSG1
WNT9A
WRNIP1
ZDHHC8
ZNF514
```
* Summary of intersections:
  * Intersection of all gene sets: 34 (union: 504)
  * Intersection of A431 and U251 : 147 (union: 477)
  * Intersection of A431 and U2OS : 36 (union: 282)
  * Intersection of U251 and U2OS : 63 (union: 427)
* Summary of intersections and unions if only genes higher DE expressed in cytoplasm are considered:
  * Intersection of all gene sets: 11 (union: 212)
  * Intersection of A431 and U251 : 50 (union: 205)
  * Intersection of A431 and U2OS : 12 (union: 107)
  * Intersection of U251 and U2OS : 21 (union: 173)
* Higher DE expressed in total-RNA:
  * Intersection of all gene sets: 23 (union: 293)
  * Intersection of A431 and U251 : 96 (union: 273)
  * Intersection of A431 and U2OS : 24 (union: 175)
  * Intersection of U251 and U2OS : 42 (union: 254)
* found a tool to make nice pie charts about e.g. function of a list of genes: http://pantherdb.org/
* The intersection approach does not give a lot of statistical power due to the small sample size (11 and 23). Maybe it is better to consider the results per cell line.
* Compared to _Werne Solnestam et al. 2012_ that used a p-value cut-off of 0.001 (roughly equal to a q-value threshold of 0.02-0.03), we have quite a lot less DE genes (they had between 1000 and 2700 DE genes for each of the different cell lines and around 500 in common). The trend that U2OS had less DE genes is the same, but A431 has more DE genes than U251 in their study, contrary to our findings.
* From what I read in Matilda's diary, we ran HTSeq without the option "-s no", which was specified in _Werne Solnestam et al. 2012_. Also a newer reference genome for the gtf file is available now (h38 vs. h19), probably does not change much but this is the reference genome I used in the STAR search.
* generated my own bar plots based on the pantherdb results:
<br /><img src="images/biological_process_high_cyto.png" />
<br /><img src="images/biological_process_high_total.png" />
<br /><img src="images/molecular_function_high_cyto.png" />
<br /><img src="images/molecular_function_high_total.png" />
<br /><img src="images/protein_class_high_cyto.png" />
<br /><img src="images/protein_class_high_total.png" />
* None of the plots show a very apparent difference between higher expressed in total vs. cyto. There are some categories in protein class features that seem to change order a bit, but also not that dramatic.
* Maybe we should research commonly used tools for finding relations between DE genes, and/or ask Benjamin/Olof for help.

### 10 Mar 2015
* Conversation with Matilda about how to see for a gene if it is expressed higher in total or in cytoplasm. Her command was `res_U2OS = nbinomTest(cds,"total_U2OS","cyto_U2OS")` and from the DESeq documentation we derived that a negative value in the log2foldChange meant that it was higher expressed in total RNA and a positive value that it was higher expressed in the cytoplasm.
* Matilda put the DESeq results in the project folder, did not have time to check them out yet.

### 9 Mar 2015
* Meeting after poster seminar:
  * Matilda finished DESeq runs, but was unsure how to interpret the results.
  * Matilda will put the DE genes at FDR levels 1%,5% and 10% in the project folder and we will try to look for patterns. First of all we can start by finding genes that are DE in all 3 cell lines or in 2 out of the 3 cell lines. One possible resource for finding information about genes is [GeneOntology](http://geneontology.org/).
  * Next meeting on Wednesday for discussion of the first findings.

### 6 Mar 2015
* Meeting over Hangouts:
  * Conclusion after FastQC, no need to preprocess reads
  * Matilda will do DESeq
  * Read _Werne Solnestam et al. 2012_ again to see what reasons they found behind DE
  * Depending on DESeq results we can decide the next course of action

### 5 Mar 2015
* Looking at [one of the FastQC results](https://export.uppmax.uu.se/g2015009/07_total_U251_1_fastqc.html) the following categories have errors:
  * Per base sequence quality (after 40bp the quality drops below 28 (yellow zone) and after 85bp the quality drops below 20 (red zone))
  * Per base sequence content (only in the first 10 bases some biases towards A and T)
  * Overrepresented sequences (this is only the TruSeq Adapter)
  * Kmer content (seems to be mostly adapter related, though there are two 6-mers that don't seem to be part of the adapter but could simply be mutations/read errors)
  * Sequence duplication gives a warning as there are a significant amount of reads with a duplication level of >10.
* From the [STAR developer website](http://gingeraslab.cshl.edu/STAR/STARintro.htm): "STAR performs an “auto”-trimming of the poor quality read ends". 
* From [this page](https://www.biostars.org/p/91337/) I understand that STAR uses something called "soft-trimming" which performs a clipping that somehow maximizes alignment scores.
* [This page](https://groups.google.com/forum/#!topic/rna-star/RBWvAGFooMU) suggests that the soft clipping might take care of the adapters as well. Maybe it is possible to figure out from the STAR logs how much soft clipping is performed and if this could have cut off the adapter (GATCGGAAGAGCACACGTCTGAACTCCAGTCACTAGCTTATCTCGTATGC, 50bp)
* Another benchmarking article about DE [_Seyednasrollah et al. 2013_](http://bib.oxfordjournals.org/content/early/2013/12/02/bib.bbt086.full). The conclusion is that DESeq is the safest choice, though limma might be an interesting candidate as well since it is a bit faster.

### 3 Mar 2015
* Meeting after the presentation:
  * Matilda will try to run HTSeq today (hopefully Uppmax won't be too busy because of the downtime tomorrow)
  * Sauvagya will write a summary of FastQC on his diary
  * I will look at the trimming done by STAR and investigate more on DE packages.
  * We will have a skype/hangout meeting on Friday, if we run into a lot of trouble we can meet in person as well.

### 2 Mar 2015
* From the [table](http://www.nature.com/nmeth/journal/v8/n6/fig_tab/nmeth.1613_T1.html) from the (possibly outdated) paper _Garber et al. 2011_ the following candidates are mentioned for differential expression:
  * Cuffdiff (uses isoform levels, e.g. from cufflinks)
  * DegSeq (uses normal distribution)
  * EdgeR
  * DESeq
  * Myrna (cloud based permutation method)
* [_Rapaport et al. (2013)_](http://www.biomedcentral.com/content/pdf/gb-2013-14-9-r95.pdf) seems to be a good benchmark for the different DE packages. The packages tested there are:
  * Cuffdiff
  * edgeR
  * DESeq
  * PoissonSeq
  * baySeq
  * limma
* PoissonSeq runs in a few seconds, whereas edgeR and DESeq take several minutes and Cuffdiff and BayesSeq take several hours to complete (12 dual-core 100GB RAM server).
* Made presentation for tomorrow, basically presenting the project outline and the 2.5 step we executed so far.

### 27 Feb 2015
* Meeting at KTH:
  * Sauvagya still has troubles accessing UPPMAX, he has sent an email to support but no response yet.
  * Matilda has selected HTseq as the tool we should use for read counting and quality control, she will try to execute this after Sunday.
  * I will take a look at different available tools for differential expression (DEseq seems to be the top candidate for now)
* Copied the STAR results to /proj/g2015009/nobackup/cyto-rna/data/STAR so everyone can access it.

### 26 Feb 2015
* Downloaded the [STAR index with GENCODE21 with GRCh38](http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STARgenomes/GENCODE/GRCh38_Gencode21/) to `/glob/matth/GRCh38_Gencode21/`
* According to [this page](https://www.biostars.org/p/91020/) the runtime of STAR is 4 mins for 60M reads.
* Trying to run for first time gives an error: `ERROR_00201: EXITING because of FATAL ERROR in input reads: unknown file format: the read ID should start with @ or >`. Used `gzip -c` as uncompression command, changed to `zcat` and works now.
* First results for first U2OS total set: 86% maps uniquely, 5% maps to multiple loci and 9% is unmapped (too short). The aligned output is 10GB, so we will need 240GB of space, which even exceeds the `glob` partition (since there is 30GB in use for the genome index). Processing a single file takes about 12 minutes.
* Outputting as sorted BAM files (binary equivalent of SAM) takes only 3 GB, and we can always convert back to sam with samtools (https://www.biostars.org/p/1701/).
* Generated mappings for all 24 files.
* Had some issues pushing to git, solved it by executing `git remote set-url origin https://MatthewThe@github.com/MatthewThe/cyto-rna.git` in the git folder (also see [here](http://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed)

### 25 Feb 2015
* Video conference meeting:
  * FastQC is the method of choice to identify possible problems with the reads. Sauvagya will do this.
  * We will try out [STAR](https://code.google.com/p/rna-star/) as a mapper because of its speed and keep TopHat as a backup if this fails. Matthew will do this, in parallel with the FastQC analysis. If FastQC points out that there are some problems with the reads we will at least have the pipeline to execute STAR fast.
  * Matilda will look for more papers regarding STAR and in particular post-map filtering and QC.
  * Next meeting 27 Feb 13.00 at the KTH library.
* Uppmax will be down 4 and 5 March, so we will have to plan around that.
* A manual for STAR is available on [GitHub](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf?raw=true)
* The most up to date human genome is GRCh38 from 2013 (=h38, the version used in _Werne Solnestam et al. 2012_ was h19 from 2009). The annotation can be taken from either GENCODE or ENSEMBL, though apparently they are the same?: http://www.ensembl.org/Help/Faq?id=303.
* The [STAR index with GENCODE21 with GRCh38](http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STARgenomes/GENCODE/GRCh38_Gencode21/) has an overhang of [100](http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STARgenomes/GENCODE/GRCh38_Gencode21/Log.out). There seems to be little reason to generate our own index, since this index has all the features we need.
* STAR needs at least 30GB of RAM, but this should be fine on Milou where the normal nodes have 128GB of RAM: http://www.uppmax.uu.se/the-milou-cluster

### 24 Feb 2015
* Examining [_Engström et al. 2013_](http://www.nature.com/nmeth/journal/v10/n12/full/nmeth.2722.html):
  * 76 bp, paired end, 1.3B reads for human 100M reads for mouse
  * Note: this study uses paired end reads, whereas we have single ended reads. Also the coverage is a factor 30 higher (40M vs 1.3B)
  * Conclusion: GSNAP, GSTRUCT, MapSplice and STAR compare favorably in most metrics; GSNAP and GSTRUCT are slow (180x slower than STAR); MapSplice is conservative; many false positive exon junctions, but easily filtered by setting a cutoff for the junction count (2 already works).
  * They also refer to an earlier benchmark study [_Grant et al. 2011_](http://bioinformatics.oxfordjournals.org/content/27/18/2518.full) having largely similar outcome.
* [STAR](http://bioinformatics.oxfordjournals.org/content/29/1/15.short) seems to be the big favourite. They claim an alignment speed of 550M paired end reads per hour on a 12-core server. Also it seems to be the only one installed on [Uppmax](http://www.uppmax.uu.se/installed-software) besides TopHat/Bowtie.

### 23 Feb 2015
* Reading _Werne Solnestam et al. 2012_ about the DE between cytoplasmic and total-RNA:
  * 6-18% of the genes were DE (15000 genes, 400-1400 DE)
  * 908M reads (median of 40M reads per sample)
  * They used a p-value threshold of 0.001 for DE (why not FDR/q-values?)
  * Postulated that DE is a result of nuclear retention and cytoplasmic degradation.
  * Their pipeline consisted of: 
    1. TopHat (v1.1.4 with human reference genome h19)
    2. Samtools (v0.1.8 with parameters `-solexa1.3-quals -p 8 pGTF Homo_sapiens.GRCh37.59.gtf`)
    3. HTSeq (v0.4.6 with parameters -m intersection-strict -s no -t exon)
    4. DESeq
* Reading _Akan et al. 2012_  about the data sets we were provided:
  * Same cell lines as in _Werne Solnestam et al. 2012_. Might be the same experiment as well since both papers are from the same group.
  * Used TopHat (v?? with parameters `-g 5` or `-g 20`)
* A presentation for quality trimming and sequence quality check: http://www.slideshare.net/mikaelhuss/all-bio-rnaseqqc
* A detailed tutorial on the use of FastQC for quality check: http://data.bits.vib.be/pub/trainingen/rnaseq/2.RNA-seq-part2-InvestigatinRawData.pdf
* From the [table](http://www.nature.com/nmeth/journal/v8/n6/fig_tab/nmeth.1613_T1.html) from the (possibly outdated) paper _Garber et al. 2011_ the following candidates are mentioned for read mapping:
  * MapSplice
  * SpliceMap
  * TopHat
  * GSNAP
  * QPALMA
* A newer study [_Engström et al. 2013_](http://www.nature.com/nmeth/journal/v10/n12/full/nmeth.2722.html) gives a few more alternatives:
  * GSNAP
  * MapSplice
  * PALMapper
  * ReadsMap
  * STAR
  * TopHat
  * GEM (alignment pipeline)
  * PASS (alignment pipeline)
  * GSTRUCT (alignment pipeline)
  * BAGET (alignment pipeline)
* A study from about the same time [_Hatem et al. 2013_](http://www.biomedcentral.com/1471-2105/14/184) benchmarks 9 aligners (though the focus seems to be on unspliced aligning, so might be uninteresting):
  * Bowtie
  * Bowtie2
  * BWA
  * SOAP2
  * MAQ
  * RMAP
  * GSNAP
  * Novoalign
  * mrsFAST (mrFAST)
* Combining these three papers, the following candidates remain (in alphabetical order):
  * BAGET (alignment pipeline)
  * BWA
  * GEM (alignment pipeline)
  * GSNAP
  * GSTRUCT (alignment pipeline)
  * MapSplice
  * MAQ
  * mrsFAST (mrFAST)
  * Novoalign
  * PALMapper
  * PASS (alignment pipeline)
  * QPALMA
  * ReadsMap
  * RMAP
  * SpliceMap
  * STAR
  * SOAP2
  * TopHat (with Bowtie or Bowtie2)
* A general tutorial for RNA-seq and DE analysis: https://www.bits.vib.be/index.php/training/112-bits/training/upcoming-trainings/202-rna-seq-analysis

### 20 Feb 2015
* First meeting to coordinate the project:
  * Set preliminary deadlines for the project steps (see Project Description)
  * On Wednesday (25 Feb) we will present our findings on packages for quality trimming of reads and mapping reads. This includes references to papers comparing different packages and assessing the specific needs of our data set. 
  * We will set up a Skype meeting on Wednesday, since Sauvagya lives very far away and is not at the uni that day.

### 19 Feb 2015

Hello world!