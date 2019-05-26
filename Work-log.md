# Work log

## 2019-04-04
Created file structure in UPPMAX. Made shell script (canu_assembly_v1_2019-04-04.sh) to assemble using canu.

## 2019-04-05
Looked at the assembly scaffold-11.contigs.fasta, looked fine as far as I could see. Made shellscript (bwa-mem_alignment_v1_2019-04-05.sh) to align short reads to the assembly. Saved in blabla.sam

## 2019-04-11
Started correction with pilon using the illumina short reads. The sam file was converted to bam, and sorted and then indexed. Pilon was then ran with the assembly and the bam filke as input. The pipline is save in sam_to_bam_topilon.sh.
Performed paired mode trimmomatic trimming on the reads in the untrimmed directory. Both pairs survived.

## 2019-04-12
Created index with bowtie. Started with alginment with tophat.

## 2019-04-24
Sorted the top hat alignments using samtools.

## 2019-04-25
Started the genome guided transcriptome assemblies in Trinity using the sorted top hat alignments.

## 2019-05-02
Merged the tophat output and sorted them and tried trinity again. Deleted BWA sam files to save space.

## 2019-05-03 to 2019-05-18
Been stuck at trinity stage, it has been unclear how to merge the files from tophat. Ran trinity with all files merged and moved to the maker pipeline with the output. Maker works fine for the first run, returns about 1000 genes. However, running maker with the hmm from SNAP doesn't seem to work properly. Output is generated and all seems fine, but the files genome.ann and genome.dna are empty after performing the commands to create them. We have collectively tried many times with the same error, and after googling this seeems to be a reoccuring error for people and without solution.

## 2019-05-18
Trying to move forward, ignoring the SNAP stage and starting with augustus. Time is running out.

## 2019-05-20
Concluded that the assembly is very poor, using quast. This might be the cause of maker not giving any results. Trying with the scaffold assembly from the paper, plus additional protein evidence, 34303 protein sequences from G.arboreum.

## 2019-05-21
SNAP still return 0 genes, now about 700 genes from the initial maker run. Ignoring SNAP and running AUGUSTUS with this output.

## 2019-05-23
Succesul SNAP maker runs, trying augustus. Due to low on time moving on with the annotation gff file from the paper, Augustus hasn't been working before so it is likely that it will fail again. taken from:
https://www.ncbi.nlm.nih.gov/nuccore/1243892975
Also downloaded the coding sequences from the same link and ran in eggnogmapper, which will check which proteins they are.
Moving on to differential expression analysis with the gff annotation file from the paper.

## 2019-05-24
Performed tophat to align RNA seq reads to the genome from the paper. Sorted the accepted_hits.
Downloaded annotation, changed name of the genome in the gff3 file to match the genome name. Did htseq on all rna read files.

## 2019-05-25
Wrote an r script using deseq2 to produce heatmaps over differential expression. We compared aril with root stem and leaf.
Plotted the 35 most divergently expressed genes. Interesting genes to interpret:
* LOC111283711 chlorophyll a-b binding protein P4 ()