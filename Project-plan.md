# **Aim of the project**

This project is based on the article: Beganovic, S., Rückert-Reed, C., Sucipto, H. et al. Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer. Microb Cell Fact 22, 222 (2023). https://doi.org/10.1186/s12934-023-02215-x

The aim of the project is to investigate the mechanism for overproduction of the antibiotic Oxytetracycline in a strain of *Streptomyces rimosus*. Oxytetracycline is an important antibiotic which several types of bacteria and since the mechanisms are complex, rational engineering cannot be performed and the production relies on these classic mutants.

# **The samples**

The data comes from of *S. rimosus* ATCC 10970 (R7) which was the wild type sample and *S. rimosus* HP126 which was the derivative sample.  The DNA samples from the strains were acquired using NucleoSpin Microbial DNA kit. From these long reads were acquired using NanoPore sequencing and short reads were acquired using Illumina sequencing. For the long reads the library preparations were performed with the SQK-LSK109 sequencing kit with barcode extension EXP-NBD104 without shearing of the DNA beforehand. The long reads were then generated from these on a GridION platform using an R9.41 flowcell. GUPPY v4.0.1 with high accuracy base calling model was used for base calling and demultiplexing the long reads data. The short reads library preparations were performed using the TruSeq DNA PCR-free high-throughput library prep kit without shearing of the DNA beforehand. The short reads were then generated with a 2x300-nucleotide run.

The RNA was first isolated, purified and quantified. After that validation of the quality of the RNA was performed. The rRNA was then removed from the sample and the remaining mRNA was converted into a cDNA library. The cDNA library was after quality control and quantification, sequenced using Illumina NextSeq 500 with a 75-base read length.

| Data | sample | tool |
| ---- | ------ | ---- |
| Long-read DNA-seq | *S. rimosus* HP126 | NanoPore |
| Short-read DNA-seq | *S. rimosus* HP126 | Illumina |
| RNA-seq | *S. rimosus* HP126 | Illumina |

# **Workflow for the project**

<img width="894" alt="Skärmavbild 2024-03-27 kl  16 05 23" src="https://github.com/emblapersson/Genome-analysis-proj2/assets/115622805/702e57d8-0d9d-42bd-b282-0bf7b8b4f015">

All the parts of the project and their input data. Only the data from the *S. rimosus* HP126 will be used to perform these steps.


# **Timeframe**
| Analysis and Softwares | Running time | Preptime | Deadline |
| ---------------------- | ------------ | -------- |-------- |
| Trimming (FASTQCx2 and Trimmomatic)  | 15x2+5 = 35min | 5min | 7/4 |
| Assembly (FLYE)  | 2h | 5min | 7/4|
| DNA mapping - indexing followed by mapping (BWA) | 1+10 = 11 min | 5min | 11/4 |
| Polishing (PILON) | 5min | 5min| 12/4 |
| QUAST/MUMMERPLOT | 2min | 5min | 12/4 | 
| Annotation (PROKKA) | 10 min | 5min | 16/4 |
| RNA mapping (FASTQC and BWA) | 15+15 = 30min | 5min | 18/4 |
| Count (featureCounts or HTSeq) | 5min or 30min * 6 | 5min | 23/4 |
| Differential expression (DESeq2 in R) | 2min | 1h | 25/4 |
| Synteny comparison (BLASTn) | 1 min | 5min | 2/5 |
| Wiki | - | - | 13/5 |

One bottleneck is the assembly which has a long running time which means that it might be queued for a longer time than other steps as well as taking longer to run. Another bottleneck is the differential expression which can take a long time if there are problems with writing the code. Additionally the count will be a bottleneck since it takes a long time per file. The polishing with PILON and the steps before it are additionally large bottlenecks if there are any problems with running since they are required for the later steps of the analysis. However most of these steps have a relatively short running time, the longest being the assembly of 2h and the second longest being the 2 FASTQC runs. Files that will take too much space will be saved in the shared UPPMAX folder and large files will not be included in github.


# **Project Organization**
The data files from all the analyses will be named with informative names and will be kept in folders which will be divided after the type of data and file.

- data
  - metadata
    - sample_information.csv
  - raw_data
  - trimmed_data
    - illumina_dna.fastq
- code
  - fastqc_trimmomatic
    - fastqc_dna_001
    - fastqc_dna_002
    - trimmomatic
  - flye
  - dna_mapping
  - pilon
  - quast/mummerplot
  - rna_mapping
    - bwa
    - fastqc_rna
  - featurecounts/htseq
  - deseq2
  - blastn
