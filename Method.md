# **Trimming**
Trimming (FASTQCx2 and Trimmomatic)
The trimming was done based on the results from the fastqc of the raw Illumina reads. minlen of 292 was selected based on the sequence length distribution. 

# **Assembly**
(FLYE)

# **DNA mapping**
indexing followed by mapping (BWA)

# **Polishing**
(PILON)

# **MUMMERPLOT**

# **Annotation**
PROKKA

# **RNA mapping**
FASTQC and BWA

# **Count** 
HTSeq

# **Differential expression**
DESeq2 in R

# **Synteny comparison**
(BLASTn & Artemis)

For Artemis the fasta of the reference genome and the fasta of the assembled genome after polishing and the output of the output file from blast was put into ACT to visualize the synteny comparison.