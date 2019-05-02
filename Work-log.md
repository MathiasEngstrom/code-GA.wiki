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
Merged teh tophat output and sorted them and tried trinity again. Deleted BWA sam files to save space, probably not enough though.