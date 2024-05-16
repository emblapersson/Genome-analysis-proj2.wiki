All the analyses were performed in Linux batch scripts unless otherwise stated. The code for all the analyses can be found in the code section. All the data used is from Beganovic, S., et al.  

# **Trimming**
Trimming consisted of first evaluating the raw Illumina DNA reads with FASTQC. The trimming was then done in Trimmomatic based on the results from the FASTQC of the raw Illumina reads. FASTQC was used again after trimming to evaluate the trimming.

## **FASTQC**
### Before trimming
<img width="800" alt="Skärmavbild 2024-05-06 kl  13 55 28" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/3b82d2ce-8d7e-4e46-97ca-92373e1f0d32">

Per base sequence quality of raw Illumina forward strand read before trimming of the sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 36 01" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/15c16a70-45f1-429d-8910-1559f041e5f3">

Per sequence GC-content of raw Illumina forward strand read before trimming of the sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 36 40" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/4eb8e108-836d-48d2-98c5-fdae49d96bb4">

Sequence length distribution of raw Illumina forward strand read before trimming of the sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  13 56 28" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/a6f90290-09cc-4397-9dae-6bad71325c80">

Per base sequence quality of raw Illumina backward strand read before trimming of the sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 41 49" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/64439995-fdee-4d6a-a11b-73048daef493">

Per sequence GC-content of raw Illumina backward strand read before trimming of the sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 42 20" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ca0fdbe1-02fb-4f94-bc81-10637f5d697c">

Sequence length distribution of raw Illumina backward strand read before trimming of the sequence

From this we can see that the quality of the forward raw read is better than the quality of the backward raw read. The quality is decent before trimming but trimming makes the quality much better which is desirable for polishing which is what the Illumina DNA reads will be used for. The end of the backward raw read has a quality that is in the red zone (a score below 20), which the trimming removes. The spot where both of the sequence length graphs start to increase rapidly is 292 which is why 292 then was chosen for the minlen of the Trimmomatic script. The window size of the sliding window was set to 4 and the required quality was set to 20. The required quality of leading and trailing was both set to 25. These parameters were based on what were deemed appropriate quality scores in order to improve the quality of the reads. The settings of the illuminaclip were chosen based on the documentation for Trimmomatic and the fasta file was chosen based on the library prep of the article.

### After trimming - Forward paired
<img width="800" alt="Skärmavbild 2024-05-06 kl  14 53 07" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/671b4b03-d0f8-42af-8c97-1634a2e8e3f0">

Per base sequence quality of trimmed forward paired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 54 45" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/545a8065-7c9e-4d69-b140-0f1030794a21">

Per sequence GC-content of trimmed forward paired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 55 20" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ff9408cc-ef6d-4ad0-a87f-c982e61e444a">

Sequence length distribution of trimmed forward paired sequence

### After trimming - Forward unpaired
<img width="800" alt="Skärmavbild 2024-05-06 kl  14 56 33" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ce381f8b-900c-4849-99e0-6cea20af558a">

Per base sequence quality of trimmed forward unpaired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 57 05" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/d5e3e535-9375-494f-857e-ccfdfecd9f3f">

Per sequence GC-content of trimmed forward unpaired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 57 33" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/03026ca6-d6c5-46a4-bbf0-dca99e6eb7d1">

Sequence length distribution of trimmed forward unpaired sequence

### After trimming - Reverse paired
<img width="800" alt="Skärmavbild 2024-05-06 kl  14 58 46" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/2dd7f823-c4a9-4db9-9927-753b4e19fda1">

Per base sequence quality of trimmed reverse paired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  14 59 35" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/f35744d9-0c2c-4cd9-a42f-d8b51e5cdd9d">

Per sequence GC-content of trimmed reverse paired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  15 00 14" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/f750624f-bc00-47a4-8bf7-358dcb88e013">

Sequence length distribution of trimmed reverse paired sequence 

### After trimming - Reverse unpaired
<img width="800" alt="Skärmavbild 2024-05-06 kl  15 14 27" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/4b17be6e-2bc1-4d7f-96d7-279a4c07d6d0">

Per base sequence quality of trimmed reverse unpaired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  15 14 55" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/1a05031d-dfd6-4446-942b-833c722c9c0d">

Per sequence GC-content of trimmed reverse unpaired sequence

<img width="800" alt="Skärmavbild 2024-05-06 kl  15 15 35" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/be2780c4-5a7d-47e0-9d9d-4e6945a5d810">

Sequence length distribution of trimmed reverse unpaired sequence

From these graphs, we can see that the sequence quality has increased for both the forward and backward strands, both paired and unpaired. The unpaired forward had a better per base sequence quality than the paired one. The backward paired and unpaired still have some parts of the sequence which is of poorer quality but none are in the red zone (a score below 20) unlike before trimming which indicates that the trimming has been good. The GC-content also improved compared to the theoretical distribution and Trimmomatic has removed all shorter sequences from the reads.

# **Assembly**
The genome assembly was then performed with FLYE directly from the Nanopore raw DNA reads. Since the reads were Nanopore raw reads the nano-raw setting was used.

# **DNA mapping & Polishing**
After the genome assembly had been generated mapping of the DNA short reads and polishing with the short reads were performed. This was done in the same script to save time. Firstly indexing of the assembly fasta was performed with BWA, which then was followed by mapping of each of the trimmed DNA Illumina short reads to the assembly fasta. After this had been performed the output file was converted from a SAM file to a BAM file and sorted and indexed. Lastly, the mapped DNA BAM file was used to polish the genome assembly with PILON.

# **Assembly evaluation**
The assembly was evaluated after the polishing. This was done with QUAST and MUMMERPLOT. 

## QUAST
The evaluation in QUAST was done of the polished genome assembly together with a reference genome.

Some of the results from QUAST were:
| Measure | Result |
| ------- | ------ |
| N50 | 6991969 |
| L50 | 1 |
| Number of contigs | 4 |
| Largest contig | 6991969 |
| Total length | 8765128 |
| Misassembled contigs length | 548933 |
| Local misassemblies | 1 |
| Genome fraction | 90.933% |
| Duplication ratio | 1.002 |
| Mismatches per 100 kbp | 1.37 |

The N50 is a measure of how long the contigs which produce 50% or more of the length of the assembly, it shows the length of the shortest of the contigs which when sorted from longest to shortest is included in the 50% of the length of the assembly. The N50 value here is high which indicates that we have longer contigs and not a lot of small ones that produce the majority of the assembly. This is good since it indicates a complete and good quality assembly. The L50 measure instead is a measure of the same thing as N50 but instead, the number of contigs to produce 50% of the assembly length. 1 long contig which covers more than 50% of the assembly length indicates that the assembly is of good quality and we don't have a lot of small fractions that don't match up with each other indicating a bad assembly. The number of contigs is low which further indicates this and we don't have a lot of small fragments. The largest contig shows again that 1 contig covers a large part of the assembly length. The total length is large and together with the genome fraction it indicates that the assembly is pretty complete and there are no large missing parts. The disassembled contig length is a small fraction of the total assembly length which indicates that there are low disassembled sections. There is only 1 local misassembly which indicates that there aren't a lot of misassembled regions and only one region is missing. The mismatch fraction is further low indicating a low error rate. The duplication ratio is additionally low. All these measures indicate that the assembly is pretty good with no large mismatches or missing parts of the genome.

## MUMMERPLOT
For the mummerplot firstly nucmer was run to align the genome assembly and the reference genome. The dotplot, shown below, was then generated by plotting the genome assembly as the query file (Q) against the reference genome as the reference file (R) with mummerplot using the delta file produced by nucmer as the layout file (l). The option filter was also used to select only the best one-to-one mapping of the reference and the assembly. The result was then visualized with gnuplot.

<img width="800" alt="Skärmavbild 2024-05-06 kl  16 04 39" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/dd016b70-f22d-4d5f-9ecb-c973a6cf02b9">

Sequence similarity between the reference genome and the assembled genome after polishing

This shows that the assembly is pretty good since most of the genome is contained in 1 contig and except for 2 small sections at the end the assembly plots well against the reference which indicates that the assembly is good since they align well and no large misassemblies have occurred. The contigs further align well with the reference genome which indicates that the assembly is relatively correct since no drastic differences exist.

# **Annotation**
Annotation of the genome assembly was performed with PROKKA. After the annotation, the sequence at the end of the gff file was removed for it to be possible to be used in HTSeq.

# **RNA mapping**
## FASTQC
FASTQC was performed on all 6 samples, consisting of 2 RNA Illumina reads each, in order to evaluate the quality of the reads.

### HP126 sample C
<img width="800" alt="Skärmavbild 2024-05-08 kl  13 56 29" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ac679318-fa00-45f0-abf3-9bf1c8e6b3c6">

Per base sequence quality of HP126 sample C forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  13 59 08" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/93d0a5c2-4b7e-4107-9acb-379118d54f87">

Per base sequence quality of HP126 sample C backward raw Illumina read

### HP126 sample B

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 00 48" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/5fe020f0-ba4e-4c9e-811f-9aa015bf21fb">

Per base sequence quality of HP126 sample B forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 01 22" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/76d82f80-7465-4a30-a908-10551a4d24c8">

Per base sequence quality of HP126 sample B backward raw Illumina read

### HP126 sample A

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 02 12" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/4bf0de74-5ec1-46eb-966c-537d6822eb6a">
Per base sequence quality of HP126 sample A forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 02 47" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/75f4331b-1838-477a-987c-2b46732f8676">

Per base sequence quality of HP126 sample A backward raw Illumina read

### R7 sample C

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 03 27" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/d9c2ee5f-cc38-4002-818e-7f8af9791f2e">

Per base sequence quality of R7 sample C forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 04 14" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/0c81c0ab-8176-4446-9317-6a6e21314c08">

Per base sequence quality of R7 sample C backward raw Illumina read

### R7 sample B

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 04 50" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/3dd4a8aa-a86a-4574-a937-b792f3fdf0b8">

Per base sequence quality of R7 sample B forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 05 22" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/89192b8c-d3f6-46b9-800b-324dc43d8cb8">

Per base sequence quality of R7 sample B backward raw Illumina read

### R7 sample A

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 05 54" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/5b1c4924-d693-486a-b2de-fcde557ee074">

Per base sequence quality of R7 sample A forward raw Illumina read

<img width="800" alt="Skärmavbild 2024-05-08 kl  14 06 20" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/f9469a9e-a874-4a91-9312-ccc3303dffb1">

Per base sequence quality of R7 sample A backward raw Illumina read

The quality of all reads for the RNA samples is pretty good but the backward reads for all samples except HP126 C have a higher variation however the lines still follow very high quality scores.

## BWA
BWA was then used to map the RNA reads to the genome assembly. First by indexing the assembly and then mapping each sample to the indexed assembly. After that, all the files for the mapped samples were converted from SAM files to BAM files and sorted and indexed.  

# **Count** 
Read counting was then performed on the mapped reads for each sample with HTSeq, and the gff file with the sequence removed from the end was used for the features. Options indicating the reads file was a bam file, the feature type of the reads was CDS, the feature ID was ID, the mapped reads were sorted by position and the reads were from strand-specific assay, were used.

# **Differential expression**
Differential expression analysis was performed in R with the DESeq2 package. The files used for differential analysis were the resulting files from HTSeq. The results were then filtered to include only cases with a significant p-value (<0.05) and complete cases. The filtered results were then plotted into a MA-plot, a MA-plot of the results after log-fold change (LFC) shrinkage, a PCA plot and a PCA plot of the results before filtering. A volcano plot of all the values that had significant log2-fold change and 2 heatmaps were produced: 1 of the 20 genes with the highest log2-fold changes and 1 of the genes with the 21st to 40th highest log2-fold changes. All these plots can be seen below.  

![deseq2_ma_plot](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/54349642-ae65-4105-9af9-5f05a28ab581)

MA-plot of all the filtered values

![deseq2_ma_plot_resLFC](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ad6b9cad-b13b-4340-91a0-cacb8f7a371c)

MA-plot of the filtered values after LFC shrinkage; removing noise from low count genes

The MA-plots shows that there are a lot of genes that are very differentially expressed in several different magnitudes of expression. There are also a lot of genes that are more lowly differentially expressed, but there are especially extremes of differentially expressed. Overall there is a variation in the differential expression in genes in all levels of magnitude of expression. The MA-plot after LFC shrinkage shows more lowly expressed genes that are differentially expressed. But for both plots there is a curvature which shows that there are few lowly expressed genes that are not very differentially expressed, this might indicate a normalization issue or that they are so lowly expressed that they are missing from most samples.

![deseq2_PCA_plot](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/33353afc-523c-4135-88d4-fa0d94dfff22)

PCA-plot of all the values

![deseq2_pca_plot_filtered](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/ac097d61-431b-426d-bce1-df40a1782328)

PCA-plot of the filtered values

The PCA-plots show that there is a lot of variance between the 2 strains while there is a much smaller variance between the samples within the strains. This indicates that there should be genes that can be identified to contribute to the overproduction of oxytetracycline in HP126 compared to the wild type R7. After filtering the variance between the strains increased while the variance between the samples within the strains decreased, which means that there should be clearer results of genes that vary.

![deseq2_volcano_plot](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/44e7ad4f-1c86-4081-b393-a3787eab2033)

Volcano plot of the filtered values

In the volcano plot we can see that there are a lot of genes that have a significant difference in log2-fold change between the strains and there are some that have a very low p-value. The ones that have the smallest p-values also seem to be the ones with the highest log2-fold changes which indicates that these genes that have the highest difference in expression also are some of the ones we are the most significantly sure of the results.

![deseq2_heatmap1_20](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/e268f059-002d-43fe-a4ba-1e563141d271)

Heat map of the top 20 most significant genes based on log2 fold change.

The heatmap shows which genes are more highly up- or downregulated in which strain and sample. The gene that has the largest difference between the 2 strains is OxyS. OxyS, [L8EUQ6](https://www.uniprot.org/uniprotkb/L8EUQ6/entry), is involved in the biosynthesis of the antibiotics oxytetracycline and tetracycline which would make it more reasonable to be much more highly expressed in HP126 than in R7, but it is more highly expressed in R7. According to Beganovic, S. is OxyS involved in the last step of the biosynthesis of producing oxytetracycline, where pretetramide is converted to oxytetracycline. This could either indicate something is wrong with the results of the analysis or that when overproducing oxytetracycline another path is used in the biosynthesis which results in OxyS not needing to be as expressed.
rhtB, [P0AG34](https://www.uniprot.org/uniprotkb/P0AG34/entry), controls the outflow of homoserine and homoserine lactone. rhtB is not part of the biosynthesis of oxytetracycline according to Bagenovic, S. which could indicate that these products are deprioritized when overproducing oxytetracycline since they e.g. take too many resources that aren't needed when the cell instead is focusing on producing more oxytetracycline.
rutD_3, [MF_00832](https://hamap.expasy.org/rule/MF_00832), is involved in pyrimidine catabolism and may additionally facilitate the hydrolysis of carbamate. This gene is more highly expressed in HP126 than in R7, but it is not involved in the biosynthesis of oxytetracycline according to Beganovic, S., this could mean that it instead is involved in the process of producing another product that is involved in the biosynthesis of oxytetracycline.
sfnG, [Q65YW9](https://www.uniprot.org/uniprotkb/Q65YW9/entry), is involved in the pathway of the degradation of dimethyl sulfide and it catalyzes the oxidation of dimethylsulfone in order to produce methanesulfinate. Since this gene is more highly expressed in R7 than in HP126 this indicates that these molecules are not necessary in the overproduction of oxytetracycline in HP126.
btrK, [Q2L4H3](https://www.uniprot.org/uniprotkb/Q2L4H3/entry), catalyses 1 step of the biosynthesis of a side chain in the antibiotics aminoglycoside in the biosynthetic pathway of butirosin. Since this is more highly expressed in R7 than in HP126 means that btrK probably don't have the same importance in producing oxytetracycline as in producing aminoglycoside.
A lot of the genes in the heatmap are hypothetical proteins which could mean that there are unknown proteins that are important in producing oxytetracycline, but they could also be regulatory gene products that have a major role in regulating the production of oxytetracycline. That some are more highly expressed in HP126 could indicate that they are upregulating the production and the ones that are more highly expressed in R7 could instead be downregulation the production.

![deseq2_heatmap21_40](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/bedcddbf-914f-486d-ac3e-04d38bb2788b)

Heatmap of the 21st to 40 most significant genes based on log2 fold change.

The most highly expressed in HP126 here is a hypothetical protein as well which could mean the same thing as previously stated that this is an unknown protein or a regulatory gene.
Chloramphenicol 3-O phosphotransferase, [Q56148](https://www.uniprot.org/uniprotkb/Q56148/entry), inactivates chloramphenicol, this could mean that it has a similar negative effect on oxytetracycline since it is more highly expressed in R7 than in HP126. 
pflB, [Q7A7X6](https://www.uniprot.org/uniprotkb/Q7A7X6/entry), catalyzes the reaction in which pyruvate is converted into formate and acetyl-CoA. Since pyruvate is involved in the biosynthesis of oxytetracycline, according to Beganovic, S., but is transformed into acetyl-CoA by a different pathway this could explain the downregulation of pflB in HP126 compared to in R7.
sbnH_1, [Q2G1M6](https://www.uniprot.org/uniprotkb/Q2G1M6/entry), catalyzes the reaction in which by decarboxylation citryl-L-2,3-diaminopropionic acid is converted into citryl-diaminoethane. This could be a process that is deprioritized in HP126 when overproducing oxytetracycline.
yybR_2, [P37486](https://www.uniprot.org/uniprotkb/P37486/entry), is a HTH-type transcriptional regulator. That it is more highly expressed in R7 indicates that this regulator can be involved in the downregulation of the production of oxytetracycline.
sbnA_3, [A6QDA0](https://www.uniprot.org/uniprotkb/A6QDA0/entry), is a catalyzer of the synthesis of N-((2S)-2-amino-2-carboxyethyl)-L-glutamate and is involved in the biosynthesis of L-2,3-diaminopropionic acid which is a precursor of antibiotics. This could mean that in HP126 other antibiotics are more lowly expressed or not expressed at all while R7 produces other antibiotics as well as oxytetracycline.
Putative short-chain type dehydrogenase, [P96825](https://www.uniprot.org/uniprotkb/P96825/entry), could be more lowly expressed in HP126 since it is not as needed and therefore takes unnecessary resources if more highly expressed.
cdhR_6, [Q9HTH5](https://www.uniprot.org/uniprotkb/Q9HTH5/entry), Induces the transcription of the PA5384-PA5388 operon which is involved in the degradation of L-carnitine. This could indicate that L-carnitine has a role in the overproduction of oxytetracycline.
ramC_2, [O88037](https://www.uniprot.org/uniprotkb/O88037/entry), is required for the aerial hyphae formation and it is likely involved in the processing of the precursor to SapB. This could be a deprioritized process in favour of oxytetracycline production.
drrA_7, [P32010](https://www.uniprot.org/uniprotkb/P32010/entry), is part of the ABC transporter complex DrrAB and is responsible for the energy coupling in daunorubicin and doxorubicin resistance, where it binds ATP and GTP. This is likely an energy intense process which strongly indicates that this is additionally a deprioritized process.
snpA, [P43163](https://www.uniprot.org/uniprotkb/P43163/entry), is milk hydrolyzing and it is more highly expressed in HP126 which indicates that it is either directly or indirectly needed to produce more oxytetracycline. 


# **Synteny comparison**
## BLASTn
For the synteny comparison, an alignment between the genome assembly and the reference genome in BLASTn was produced. The genome assembly was used to produce the nucleotide blast database and the reference genome was then used as the query against the produced database.

## Artemis
The Artemis interface program ACT was used for the visualization of the synteny comparison. The fasta of the reference genome and the fasta of the assembled genome after polishing and the output file from blast were used as the input files in ACT.

![act_results](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/f3fa3e3f-96f9-4c44-bc1a-9e1872cfbbd6)

The resulting ACT visualization of the synteny comparison

![act_results_selected](https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/e2af83fa-a730-4762-8d61-dfc3d27b9d1a)

The resulting ACT visualization of the synteny comparison after selecting the major blocks of sequence comparison

The ACT visualizations of the alignment show that the genomes of HP126 and R7 have quite a few differences but are largely conserved between them (red parts). It shows that the genome of the HP126 strain has some major inversions and translocations compared to the R7 strain which can be the explanation of the overproduction of oxytetracycline in HP126 compared to R7. It also has some smaller inversions and translocations that might affect the gene expression but probably not to the same degree as the major ones and might not be a factor in the overproduction of oxytetracycline.