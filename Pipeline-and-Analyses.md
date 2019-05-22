# Organisation
First a file system was created that contained three mayor directories:
* data, containing raw-data and derived-data directories. The raw-data with all the raw sequence reads, pac-bio, illumina and transcriptome reads. The derived-data with all assemblies and other data produced from the raw-data.
* analyses, containing the results from analyses such as genome annotation, quality controls etc.
* code-GA, containing all shell scripts that were used to run all programs. Connected to github.

# Assemblies and analyses
## Genome assembly
###  Long read assembly with Canu
The genome assembly was done with canu using default settings, except for correctedErrorRate parameter which was set to 1% below default, as suggested by the documentation if you had very high coverage which we had, 150x. The following code was ran:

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

The file was then sorted and indexed which is required by pilon:

The bam file was then used in pilon together with the original assembly running the following code:

## Transcriptome assembly
#Trimming
One pair of reads were untrimmed and was therefore trimmed in paired mode using trimmomatic as follows:

blala

# Mapping 
The trimmed paired-end transcripts first have to be mapped individually to the corrected genome assembly using Tophat. Before aligning with Tophat the aligment file was indexed with bowtie by running:

blalba

Tophat was run as follows, creating alignment bam files for each of the transcrit data, stem, root, aril from King Musang and blabla:

bla bla

The alignments were then merged using samtools to create a reference transcriptome assembly using Trinity as follows:

bla bla

## Annotation
The annotation was performed using the assembled transcriptome and protein from a related species G. blabla as evidence and the maker2 pipeline. First we need to create control files for maker by running:

`maker -CTL`

This creates three files:

maker_bopts.ctl
masker_exe.ctl
maker_opts.ctl
 
The maker_opts.ctl file was altered like this:
`genome= /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_from_paper.fasta`
Specifying the genome to be annotated

`est=/home/maen5548/genome-analysis-2019/data/derived-data/trinity_transcriptome_assemblies/trinity_transcriptome_assembly_out_merged_2019-05-02/Trinity-GG.fasta`
Specifying the transcriptome assembly used as evidence for the annotation.

`protein= #/home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/g_arboreum_proteins.fasta`
Specifying protein fasta files to be used as evidence. This is a set of 34303 protein sequences from G. arboreum from NCBI.

`est2genome=1`
`protein2genome=1`

In the folder with the control files maker was run:

`maker`

This produces a .maker.output folder. In this folder the following series of commands were run:

`gff3_merge -d my_assembly_datastore_index.log`

A new folder was created and following commads run in there:

`maker2zff my_assembly.all.gff`
`fathom genome.ann genome.dna -validate > snap_validate_output.txt`

This outputs necessary files for later steps, and we get information on how many genes were predicted and if there are any errors that need to be removed. We got the result 752 genes, 752 OK, 263 warnings, 0 errors.

Further commands produce the export.ann and export.dna files necessary for SNAP and AUGUSTUS:

`fathom genome.ann genome.dna -categorize 1000`
`fathom uni.ann uni.dna -export 1000 -plus `
`forge export.ann export.dna`

Next step would be to create an HMM using these files and SNAP. This was done by running:

`hmm-assembler.pl /home/maen5548/genome-analysis-2019/data/derived-data/pilon_corrected_assembly/scaffold-11_pilon_corrected_2019-04-11.fasta . > scaffold-11_pilon_corrected_2019-04-11.hmm`

Maker was then run, changing the maker_opts.ctl file to only use the hmm for predictions. However, this resulted in 0 genes after performing the susequent steps from above. The reason for this remains unknown, as the files that are used to create genome.ann and genome.dna are not empty, while these become empty. Because of this we moved on with the initial prediction to use in the gene predictor AUGUSTUS.

The file format need to be changed from ZFF to GBK for AUGUSTUS to work with. This was done with a imported perl script:

`zff2augustus_gbk.pl > augustus.gbk`

We split the set randomly into training and test set via:

`perl randomSplit.pl augustus.gbk 100`

We then train our hmm model, specifying species as arabidopsis, a relative to durian. We then test our model, saving the results for later comparison.

etraining --species=arabidopsis augustus.gbk.train
augustus --species=arabidopsis augustus.gbk.test | tee first_training.out


