**RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. **

Abstract:
Enterococcus faecium (E. faecium) counted as a human pathogen. it is most commonly found in hospitalized people which are also called for nosocomial bacteremia meaning that the patients are diagnosed at least 48h after being hospitalized. E. faecium can cause wound infections after surgery, urinary tract infections and endocarditis. This study has focused on the growing and survival of E. faecium in human bloodstream, and which genes are involved in these processes. Worth mentioning that the grow and survival of E. faecium has not been characterized before. The technologies that are used are RNA-seq and Tn-seq.

The studies purpose:
The goals of this study is to look at the gene expression in the humans serum and compare it with a rich medium and identify the genes that are involved in growing and survival of E. faecium in human bloodstream. It will be done using different row reads data from E. faecium genome such as Nanopore, PacBio, illumina. Different analysis will be done on these reads which will be mentioned below in methods. 

Methods: 
There are different methods used in this study which will be mentioned in below.
● Genome assembly with PacBio reads --> Canu used for both reads quality control and DNS assembly. 
● Assembly evaluation -->  Quast used for evaluation of the assembly. 
● Structural and functional annotation --> Prokka used for annotation. 
● Synteny comparison with a closely related genome --> blastn used for comparing the organisms genome with a similar organism/sequence. 
● Reads preprocessing: trimming + quality check (before and after) --> Trimmomatic used for reads preprocessing, and for checking/controlling the quality of the sequence befor and after the trimming FastQ were used. 
● RNA-Seq reads alignment against the assembled genome --> BWA and SAMtools were used to align the RNA-seq reads against the assembled genome. 
● Differential expression analysis between rich medium and heat-inactivated serum
conditions --> for this analyses we used Htseq and DEseq2 softwears. 




 
