**RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. **

_Abstract_
Enterococcus faecium (E. faecium) counted as a human pathogen. it is most commonly found in hospitalized people which are also called for nosocomial bacteremia meaning that the patients are diagnosed at least 48h after being hospitalized. E. faecium can cause wound infections after surgery, urinary tract infections and endocarditis. This study has focused on the growing and survival of E. faecium in human bloodstream, and which genes are involved in these processes. Worth mentioning that the grow and survival of E. faecium has not been characterized before. The technologies that are used are RNA-seq and Tn-seq.

_The studies purpose_
The goals of this study is to look at the gene expression in the humans serum and compare it with a rich medium and identify the genes that are involved in growing and survival of E. faecium in human bloodstream. It will be done using different row reads data from E. faecium genome such as Nanopore, PacBio, illumina. Different analysis will be done on these reads which will be mentioned below in methods. 

_Methods _
There are different methods used in this study which will be mentioned in below.
● Genome assembly with PacBio reads --> Canu used for both reads quality control and DNS assembly. 
● Assembly evaluation -->  Quast used for evaluation of the assembly. 
● Structural and functional annotation --> Prokka used for annotation. 
● Synteny comparison with a closely related genome --> blastn used for comparing the organisms genome with a similar organism/sequence. 
● Reads preprocessing: trimming + quality check (before and after) --> Trimmomatic used for reads preprocessing, and for checking/controlling the quality of the sequence befor and after the trimming FastQ were used. 
● RNA-Seq reads alignment against the assembled genome --> BWA and SAMtools were used to align the RNA-seq reads against the assembled genome. 
● Differential expression analysis between rich medium and heat-inactivated serum
conditions --> for this analyses we used Htseq and DEseq2 softwears. 

_The project plan_
In this project we will focus on What genes are significant for growing of the Gram-positive bacterium Enterococcus faecium which is a commensal of the human gastrointestinal tract and a frequent cause of bloodstream infections in hospitalized patients?

The main analyses included in the original article are listed in below which will be used in this project as well. ● Genome assembly on E. faecium ● Differential gene expression of E. faecium on human serum against rich medium using RNA-Seq data. ● Identification of genes that contribute to survival and growth in human serum using Tn-Seq data.

The RNA-Seq_BH will be quality checked using FastQ software. A fast softwear.
The reads that will be trimmed are the RNA-Seq_BH reads and the PacBio reads will be trimmed automatically by Canu.
Analyses - Softwares - Running time will be listed below.

Reads preprocessing --> Trimmomatic --> 50 min per file (1 core)
DNA assembly --> 1. Canu ((short reads(extra analysis) + long reads) ~ (4,5 h (1 core)) will use 4 core.
Assembly evaluation --> Quasr --> 15 min (1 core) or MUMmerplot < 5 min (1 core)
Annotation --> Prokka --> 5 min (1 core)
Aligner --> BWA --> (paired-end reads) 30 min (1 core)
Differential Expression --> Htseq --> 1. (paired-end reads) ~ 2-7 h (1 core) and 2. (single reads) < 10 min (1 core)
Different sequences will be used from short to long ones. The sequences will need a lot of space therfore the analyses will be done on UPPMAX and saved there as well. All the analyses should be finished before 8/5-2021 so the analyze of the data can start. The data will be organized in GitHub, excel, LibreOffice and google Sheets will be used for different data and organizing them. It is important to give these data and files good names to make it easier to recognizing them later on.

_Results_
_Data analysis_
For analyzing the results we looked at the differential expression using DEseq2. Result of this analysis gave us a table that contains log fold change, the p-value, adjusted p-value and the gene symbols which makes it easier to see which genes are different between the different treatments. These analysis were done in R-studie. 
The First act were to calculate the results, Deseq2 handels the different false discovery rates,     








 
