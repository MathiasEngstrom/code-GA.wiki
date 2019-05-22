## Aim of the project
The aim of the project is to increase the genetic knowledge of the commercial fruit durian. A draft genome will be assembled and annotated to infer gene functions. A differential gene expression analysis between different parts of the fruit, and also between different species will be conducted. This analysis hopes to explain among other things the mechanisms behind the fruits odour. The draft genome can also be used to investigate the evolutionary relationships and evolutionary events of the durian.

## Genome assembly
The initial assembly of the genome is the largest bottleneck being very time consuming and required for many of the later steps. Preparations for subsequent steps should be done during the run. Should be completed at least a day before 12/4 in order to complete the gene annotation on 12/4.

### Assembly
The sequence data consists of PacBio long reads. The genome will be assembled using Canu, approximate runtime is 17h on 4 cores. 

### Correction
The assembly will be corrected with Illumina short reads using Pilon, approximate time is 30 min on 2 cores. Prior to this step, we need to align the paired-end short reads to the assembly using BWA-MEM.

### Assembly evaluation
We will run quastand to evaluate the assembly, which provides a range of statistics, for example number of contigs, N50 etc. This can be compared with the assembly from the papers statistics.

## Structural and functional annotation.
These steps are entirely dependent on the genome assembly.

### Genome annotation 
Annotation will be performed using the Maker2 pipeline, approximate time is 12h (4 cores), 6h (4 cores). This will predict what genes are present in the genome and their function. Should be completed by 2/5.

### Coverage analysis
Coverage analysis will be performed by mapping the Illumina short reads to the assembly. Approximate time 1h on 2 cores.

## Transcriptome assembly
The de novo transcript assembly can be done independently from the genome assembly. Should be completed by 24/4.

### Reads preprocessing
Trimming of the reads will be performed with Trimmomatic and quality check will be performed with FastQC before and after trimming.
 
### Assembly
The transcriptome will be assembled using Trinity, approximate time is 5,5 h on 4 cores.

## Differential expression analysis
Should be completed by 7/5.

### Mapping

The transcriptome will be mapped to the assembly using TopHat approximate time 5h on 2 cores.

### Expression analysis
A differential expression analysis for different plant parts and between 3 different types of fruits will be conducted using DeSeq2.

## Biological interpretation of the results
The results biological implications will be investigated.
 
## Extra analyses
If there is time, extra analyses will be performed. These may include:
* Assembly with different parameters 
* Assembly evaluation with more than one method
* Deeper analyses of differential expression analyses: e.g. different comparisons

## Data management plan
I will follow the guide.
