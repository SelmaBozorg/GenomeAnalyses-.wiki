**RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. **

_Abstract_
Enterococcus faecium (E. faecium) is counted as a human pathogen. It is most commonly found in hospitalized people which are also called for nosocomial bacteremia meaning that the patients are diagnosed at least 48h after being hospitalized. E. faecium can cause wound infections after surgery, urinary tract infections and endocarditis. This study has focused on the growing and survival of E. faecium in human bloodstream, and which genes are involved in these processes. Worth mentioning that the grow and survival of E. faecium has not been characterized before. The technologies that are used are RNA-seq and Tn-seq.

_The studies purpose_
The goals of this study is to look at the gene expression in the humans serum and compare it with a rich medium and identify the genes that are involved in growing and survival of E. faecium in human bloodstream. It will be done using different row reads data from E. faecium genome such as Nanopore, PacBio, illumina. Different analysis will be done on these reads which will be mentioned below in methods. 

_Methods _
There are different methods used in this study which will be mentioned in below. For more detail pleas look at different wikis for different methods

● Genome assembly with PacBio reads --> Canu used for both reads quality control and DNS assembly. 

● Assembly evaluation -->  Quast used for evaluation of the assembly. 

● Structural and functional annotation --> Prokka used for annotation.
 
● Synteny comparison with a closely related genome --> blastn used for comparing the organisms genome with a similar organism/sequence.
 
● Reads preprocessing: trimming + quality check (before and after) --> Trimmomatic used for reads preprocessing, and for checking/controlling the quality of the sequence befor and after the trimming FastQ were used. 

● RNA-Seq reads alignment against the assembled genome --> BWA and SAMtools were used to align the RNA-seq reads against the assembled genome.
 
● Differential expression analysis between rich medium and heat-inactivated serum conditions --> for this analyses we used Htseq and DEseq2 softwears. 

_The project plan_
In this project we will focus on What genes are significant for growing of the Gram-positive bacterium Enterococcus faecium which is a commensal of the human gastrointestinal tract and a frequent cause of bloodstream infections in hospitalized patients?

The main analyses included in the original article are listed in below which will be used in this project as well.

● Genome assembly on E. faecium 

● Differential gene expression of E. faecium on human serum against rich medium using RNA-Seq data. 

● Identification of genes that contribute to survival and growth in human serum using Tn-Seq data.

The RNA-Seq_BH will be quality checked using FastQ software. The reads that will be trimmed are the RNA-Seq_BH reads and the PacBio reads will be trimmed automatically by Canu. 

_Analyses - Softwares - Running time will be listed below._
* Reads preprocessing --> Trimmomatic --> 50 min per file (1 core)
* DNA assembly --> 1. Canu ((short reads(extra analysis) + long reads) ~ (4,5 h (1 core)) will use 4 core.
* Assembly evaluation --> Quasr --> 15 min (1 core) or MUMmerplot < 5 min (1 core)
* Annotation --> Prokka --> 5 min (1 core)
* Aligner --> BWA --> (paired-end reads) 30 min (1 core)
* Differential Expression --> Htseq --> 1. (paired-end reads) ~ 2-7 h (1 core) and 2. (single reads) < 10 min (1 core)
Different sequences will be used mainly long reads from PacBio. The sequences are large and therefore a lot of spaces will be needed and therfore the analyses will be done on UPPMAX and saved there as well. All the analyses should be finished before 8/5-2021 so the analyze of the data can start. The data will be organized in GitHub, excel, LibreOffice and google Sheets will be used for different data and organizing them. It is important to give these data and files good names to make it easier to recognizing them later on.

_Results_
_Data analysis_
For analyzing the results we looked at the differential expression using DEseq2. Result of this analysis gave us a table that contains log fold change, the p-value, adjusted p-value and the gene symbols which makes it easier to see which genes are different between the different treatments. These analysis were done in R-studie. 
The First act were to calculate the results, Deseq2 handels the different false discovery rates. The R codes for result calculation can be found in "DEseq_treated.R", a summery of the result can be found below. 

**out of 3013 with nonzero total read count**
**adjusted p-value < 0.1 (threshold value)**
**LFC > 0 (up)       : 1183, 39%**
**LFC < 0 (down)     : 1173, 39%**
**outliers [1]       : 0, 0%**
**low counts [2]     : 0, 0%**
**(mean count < 0)**
**[1] see 'cooksCutoff' argument of ?results**
**[2] see 'independentFiltering' argument of ?results**

Below you can find a plot that shows the significant and non-significant genes. X-axes are showing the number of normalized reads that a gene has, and y-axes shows the log fold change of this particular gene. There is a relationship between the number of normalized reads and the log fold changes, if we have a higher log fold change we can than assume that the normalized reads are lower whereas if the log fold change are low which means that the differences aren't big then we will need a higher amount of normalized reads.      
The blue point on the plot are the significant genes and the gray ones are the non-significant ones based on a DEseq calculation. The points above the horizontal line are the genes that has a positive "log fold change" meaning that they are higher expressed, and the ones that are below the line are the genes that has a negative "log fold change" which means that the gene expression here are down regulated. If we look at the plots we can see point that are turned to triangles these are points that are up off of this plot. 

![Figur 1](https://github.com/SelmaBozorg/GenomeAnalyses-/blob/main/figur/plot%20genomanalysis.jpeg)


In these calculations we can have false significant values and for solving that we used a function that is called "mutate" to look at the adjusted p-value that are less than 0.1 which we call false discovery rate "FDR", if the adjusted p-value is bigger than 0.1 it will not be significant for this analysis. Then it will be interesting to look at the "log fold change" in the p-values and for doing that we used ggplot:
`ggplot(res1, aes(log2FoldChange, -log(padj))) + geom_point(aes(col=sig)) + scale_color_manual(values=c("red", "black"))`. 
These line of code gave us a plot where we can see the significant genes in red and not significant genes in black which has been plotted with "log fold change" along x-axes and the log p-value on the y-axes. 

![Figur 2](https://github.com/SelmaBozorg/GenomeAnalyses-/blob/main/figur/genomeanalysis_sigplot.jpeg)

After looking at all of the significant genes we moved on to look at a particular gene. The one we started with was the gene with highest "log fold change" which we called topgene. Important to mention that we have both negative and positive "log fold change" values therefore we have to use absolute values which gave us "LBEDEJHI_01454" as our topgene meaning the gene with highest "log fold change". However the same analyses where done now for 8 topgenes and the results shows these 8 genes: 
LBEDEJHI_01455 (purQ) 
LBEDEJHI_01453 (purC) 
LBEDEJHI_01456 (purL) 
LBEDEJHI_01457 (purF)
LBEDEJHI_01458 (purM) 
LBEDEJHI_01460 (purH)
LBEDEJHI_01461 (purD)
LBEDEJHI_01459 (purN)  
From these we can conclute thet these genes are expressed differently and there is a high possibility that these genes contribute to growth of E. faecium in human serum. 



 







 

***
