# Organisation
First a file system was created that contained three mayor directories:
* data, containing raw-data and derived-data directories. The raw-data with all the raw sequence reads, pac-bio, illumina paired-end and transcriptome reads (illumina paired-end). The derived-data with all assemblies and other data produced from the raw-data.
* analyses, containing the results from analyses such as genome annotation, quality controls etc.
* code-GA, containing all shell scripts that were used to run all programs. Connected to github.

# Assemblies and analyses
## Genome assembly
###  Long read assembly with Canu
The genome assembly was done with canu, since we had long reads data, using default settings, except for correctedErrorRate parameter which was set to 1% below default, as suggested by the documentation if you had very high coverage which we had, 150x. The following code was ran:

`canu \`
`-p scaffold-11 -d /home/maen5548/genome-analysis-2019/data/derived-data/scaffold-11_canu_assembly_2019-04-04 \`
`genomeSize=37m \`
`correctedErrorRate=0.035 \`
`-pacbio-raw /home/maen5548/genome-analysis-2019/data/raw-data/pacbio_data/SRR6037732_scaffold_11.fq.gz`

### Correction with Pilon
Since pacbio sequencing is prone to errors, the assembly was corrected using paired-end illumina reads and pilon. This is done by first mapping the short reads to the assembly using BWA, this was done using the following code:

`bwa mem /home/maen5548/genome-analysis-2019/data/derived-data/scaffold-11_canu_assembly_2019-04-04/scaffold-11.contigs.fasta \`
`/home/maen5548/genome-analysis-2019/data/raw-data/illumina_data/SRR6058604_scaffold_11.1P.fastq.gz \`
`/home/maen5548/genome-analysis-2019/data/raw-data/illumina_data/SRR6058604_scaffold_11.2P.fastq.gz \`
`> /home/maen5548/genome-analysis-2019/data/derived-data/BWA/bwa-mem_alignment_scaffold-11_2019-04-05.sam`

This produces an alignment sam file that needs to be converted to a compressed format bam, this was done with the following code:

`samtools view -S -b BWA-mem_scaffold-11_short_read_alignment_2019-04-05.sam > BWA-mem_scaffold-11_short_read_alignment_2019-04-05.bam`

The file was then sorted and indexed which is required by pilon:

`samtools sort BWA-mem_scaffold-11_short_read_alignment_2019-04-05.bam -o BWA-mem_scaffold-11_short_read_alignment_2019-04-05_sorted.bam`

The bam file was then used in pilon together with the original assembly running the following code:

`pilon --genome /home/maen5548/genome-analysis-2019/data/derived-data/scaffold-11_canu_assembly_2019-04-04/scaffold-11.contigs.fasta --bam /home/maen5548/genome-analysis-2019/data/derived-data/BWA/BWA-mem_scaffold-11_short_read_alignment_2019-04-05_sorted.bam --diploid --threads 4 --output /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_pilon_corrected_2019-04-11.fasta`

## Transcriptome assembly
### Trimming
One pair of reads were untrimmed and was therefore trimmed in paired mode using trimmomatic as follows:

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 \
/home/maen5548/genome-analysis-2019/data/raw-data/transcriptome/untrimmed/SRR6040095_scaffold_11.1.fastq.gz \
/home/maen5548/genome-analysis-2019/data/raw-data/transcriptome/untrimmed/SRR6040095_scaffold_11.2.fastq.gz \
-baseout SRR6040095_scaffold_11.2.fastq.gz LEADING:3 TRAILING:3`

FastQC was performed before and after trimming to evaluate the trimming, this provides graphical information about read quality, following command was run in a designated folder:

`fastqc -o /home/maen5548/genome-analysis-2019/analysis/01_fastqc /home/maen5548/genome-analysis-2019/data/raw-data/transcriptome/untrimmed/*`

### Mapping 
The trimmed paired-end transcripts first have to be mapped individually to the corrected genome assembly using Tophat. Before aligning with Tophat the assembly was indexed with bowtie by, in the folder containing the files, running:

`bowtie2-build /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_pilon_corrected_2019-04-11.fasta \`
`scaffold-11_pilon_corrected_2019-04-12`

Tophat was run as follows, creating alignment bam files for each of the transcript data:

`for file in /home/maen5548/genome-analysis-2019/data/raw-data/transcriptome/trimmed/*_11.1.fastq.gz`
`do`
        `file2="$(sed 's/_11\.1/_11.2/' <<<$file)"`
        `output=$(basename $file)`
        `tophat -o /home/maen5548/genome-analysis-2019/data/derived-data/top_hat_transcript_alignment/tophat_out_${output%.fastq.gz} -p 4 /home/maen5548/genome-analysis-2019/data/derived-data/bowtie_index/scaffold-11_pilon_corrected_2019-04-11.fasta $file $file2`
`done`

The alignments were then merged and then sorted using samtools to create a reference transcriptome assembly using Trinity as follows (In the folder containing the alignment files):

`samtools merge merged_tophat_align_2019-05-02.bam *.bam`

`samtools sort merged_tophat_out.bam -o sorted_merged_tophat_align_2019-05-02.bam`

For trinity we used a genome guided assembly with our genome assembly as reference:

`Trinity --genome_guided_bam /home/maen5548/genome-analysis-2019/data/derived-data/top_hat_transcript_alignment_sorted/sorted_merged_tophat_align_2019-05-02.bam --genome_guided_max_intron 10000 --max_memory 20G --CPU 4 --output /home/maen5548/genome-analysis-2019/data/derived-data/trinity_transcriptome_assemblies/trinity_transcriptome_assembly_out_merged_2019-05-02`

To get a hint of the transcriptome assembly transrate was used to get some basic statistics on the assembly (This was in reality performed at a later stage, but it should have been performed here):

`transrate --assembly Trinity-GG.fasta`

## Annotation
### Transcriptome and protein evidence
The annotation was performed using the assembled transcriptome and protein from a related species _G. arboreum_ as evidence and the maker2 pipeline. First we need to create control files for maker by running:

`maker -CTL`

This creates three files:

maker_bopts.ctl
masker_exe.ctl
maker_opts.ctl
 
The maker_opts.ctl file was altered like this:

`genome= /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_pilon_corrected_2019-04-11.fasta`

Specifying the genome to be annotated.

`est=/home/maen5548/genome-analysis-2019/data/derived-data/trinity_transcriptome_assemblies/trinity_transcriptome_assembly_out_merged_2019-05-02/Trinity-GG.fasta`

Specifying the transcriptome assembly used as evidence for the annotation.

`protein= #/home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/g_arboreum_proteins.fasta`

Specifying protein fasta files to be used as evidence. This is a set of 34303 protein sequences from G. arboreum from NCBI.

`est2genome=1`
`protein2genome=1`

In the folder with the control files maker was run:

`maker`

This produces a .maker.output folder. In this folder the following series of commands were run:

`gff3_merge -d scaffold-11_pilon_corrected_2019-04-11_datastore_index.log`

A new folder was created and following commads run in there:

`maker2zff scaffold-11_pilon_corrected_2019-04-11.all.gff`
`fathom genome.ann genome.dna -validate > snap_validate_output.txt`

This outputs necessary files for later steps, and we get information on how many genes were predicted and if there are any errors that need to be removed. We got the result 752 genes, 752 OK, 263 warnings, 0 errors.

Further commands produce the export.ann and export.dna files necessary for SNAP and AUGUSTUS:

`fathom genome.ann genome.dna -categorize 1000`
`fathom uni.ann uni.dna -export 1000 -plus `
`forge export.ann export.dna`

### SNAP
Next step would be to create an HMM using these files and SNAP. This was done by running:

`hmm-assembler.pl /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_pilon_corrected_2019-04-11.fasta . > scaffold-11_pilon_corrected_2019-04-11.hmm`

Maker was then run, changing the maker_opts.ctl file to only use the hmm for predictions. However, this resulted in 0 genes after performing the susequent steps from above. The reason for this remains unknown, as the files that are used to create genome.ann and genome.dna are not empty, while these become empty. 

Because of a miss in communication, we did not perform an assembly evaluation, but at this point where things started to not work, we did put our assembly through Quast, which revealed that our assembly was quite fragmented compared to the one from the original paper, consisting of about 700 contigs, this also revealed that the parameter correctedErrorRate probably should not have been lowered, since my assembly was even more fragmented than others with the same scaffold. The scaffold from the paper is in fact 1 contig. To see if this could be the reason behind SNAP failing, we used the scaffold from the paper instead(https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?tool=portal&save=file&log$=seqview&db=nuccore&report=fasta&id=1242929165&extrafeat=null&conwithfeat=on&hide-cdd=on). However, this did not solve the problem. But we continued with this as our assembly anyway in hopes that we could avoid more seemingly arbitrary errors.

Because of this we moved on with the initial prediction to use in the gene predictor AUGUSTUS.

### AUGUSTUS
The file format need to be changed from ZFF to GBK for AUGUSTUS to work with. This was done with a imported perl script:

`zff2augustus_gbk.pl > augustus.gbk`

We split the set randomly into training and test set via:

`perl randomSplit.pl augustus.gbk 100`

We then train our hmm model, specifying species as arabidopsis, a relative to durian. We then test our model, saving the results for later comparison.

`etraining --species=arabidopsis augustus.gbk.train`
`augustus --species=arabidopsis augustus.gbk.test | tee first_training.out`

The parameters of the model is optimized with the following command:

`optimize_augustus.pl --species=arabidopsis augustus.gbk.train`

This is supposed to take a while, but we experianced extreme computation time, we recieved time-out after 20h on 4 cores. This lead us to believe that there is something wrong. With time running out and no apparent solutions for neither the problems with SNAP or AUGUSTUS, we in discussion with the TAs decided to download the annotation from the paper at NCBI (https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?tool=portal&save=file&log$=seqview&db=nuccore&report=gff3&id=1243892975&). This would hopefully allow for less problems with further analyses and allow us to finish in time. We also downloaded the corresponding file with protein sequnces(https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?tool=portal&save=file&log$=seqview&db=nuccore&report=fasta_cds_aa&id=1243892975&), and loaded to EGGnogMapper for protein identification.

This however meant that we needed to perform a new alignment with tophat, since our previous tophat alignments were based on our genome assembly, whereas the gff3 annotation file we downloaded is based on the 1 contig assembly from the paper. The steps from above, with bowtie indexing, tophat alignment and sorting was performed for the assembly from the paper.

## Differential expression analysis
The next step was to do RNA-seq reads map counting with htseq-count. This counts the mapped reads from our transcriptome alignments for each feature(gene eg.) that is contained in the annotation file. htseq-count requires gtf format of the annotation, so our gff3 file was converted using cufflinks:

`gffread sequence.gff3 -T -o scaffold-11.gtf`

We then proceeded to htseq-count, but all reads were mapped to __no_feature initially. This was later discovered to rise from a name mismatch between the bam files with our alignments and the gft file. The scaffold name was formatted differently. Thus, that name was changed for all rows in the gtf files in a text editor(Notepad++). htseq-count was then performing correctly using following command to count on all alignment files:

`for file in /home/maen5548/genome-analysis-2019/data/derived-data/sorted_tophat_from_paper/*`
`do`
        `output=$(basename $file)`
        `htseq-count \`
        `-r pos \`
        `-o /home/maen5548/genome-analysis-2019/analysis/htseq_count_output/htseq_output_$output \`
        `-f bam \`
        `-t CDS \`
         `$file \`
        `/home/maen5548/genome-analysis-2019/analysis/annotation_from_paper/scaffold-11.gtf > htseq_count_text_$output`
`done`
  
Note that samtools default is to sort by coordinates on the chromosome, so this has to be specified with -r pos, since htseq has default sorting by name. The option -t decides which feature is taken into account. This was set to CDS, in retrospect this should probably have been set to exon, as this seems to be standard and the coorect way in a differential expression analysis, m-RNA are basically comprised of exons.

To perform the actual differential expression analysis based on the counts, we wrote an R script using the Dseq2 package. See script differential_expression_GA_2019.R for details.