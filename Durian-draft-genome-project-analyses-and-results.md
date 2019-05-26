# Assembly evaluation
After an assembly has been made, it is important to evaluate the results. A key feature to look at are how fragmented the assembly is. This can be represented by statistics such as N50, and also plots over cumulative contig length. In this project the final genome assembly was evaluated using QUAST, a web based tool that gives the statistics mentioned above and more.

## Results
The following are the results from QUAST. The assembly is to my knowledge not terrible with a N50 of 291731 and no no contigs under 1000 bp long. However, compared to the the assembly from the paper, which is a single contig it is very fragmented. It was expected to be more fragmented, since in the article they claim they performed an assembly with CANU but discarded it because it was more fragmented than the FALCON assembly. We discarded our assembly in belief that it was how fragmented it was that caused the problems we experienced with the annotation. This however turned out not to be the problem, and I think our original assembly was actually to be considered quite adequate.

Statistics without reference	scaffold_11_pilon_corrected
contigs	790

contigs (>= 0 bp)	790 

contigs (>= 1000 bp)	790

contigs (>= 5000 bp)	756

contigs (>= 10000 bp)	597

contigs (>= 25000 bp)	177

contigs (>= 50000 bp)	74

Largest contig	1615666

Total length	33673363

Total length (>= 0 bp)	33673363

Total length (>= 1000 bp)	33673363

Total length (>= 5000 bp)	33551360

Total length (>= 10000 bp)	32247369

Total length (>= 25000 bp)	25590272

Total length (>= 50000 bp)	22262514

N50	291731

N75	26009

L50	29

L75	164

GC (%)	30.89

Mismatches
	
N's	0

N's per 100 kbp	0


![](https://imgur.com/a/7dQsDwA)

# FastQC evaluation of transcriptome reads
We evaluated the reads quality on one of the transcriptome samples, before and after trimming. This is done to make sure that our reads are of sufficient quality to not provide false information. Trimming removes adapter sequences and the end of reads, which is of poorer quality. We should thus see an improved quality after trimming.

## Results
From the plots provided from FastQC we concluded that the reads were of good quality even before trimming, but trimming also improved the quality.

# Annotation
To find out the functions of the genome, i.e genes etc., we perform a genome annotation. This uses the transciptome and related protein evidence to create models to assign putative genes. It is quite hard to postulate hypothesis for what we might find, since we only have a subset of the entire genome. Things to expect however are general genes necessary for metabolism, and since we are working with a plant, a good sign that we have sensible results would be genes related to photosynthesis, assuming that these are in our part of the genome. This would be performed using the maker2 pipeline, which consists of series of steps to train and improve the models used for gene prediction.

## Results
We experienced much difficulties with the software in this analysis. Seemingly random we got 0 genes when using the SNAP hmm model to predict genes. Initially, the only result we got was about 700 genes predicted using the transcriptome and about 34 000 protein sequnces from a related species _G. arboreum_. We initially thought to proceed with only this prediction, but reasoned that it would be more educational to have a annotation which would provide more sensible results. Also we were running out of time and we were uncertain wheter our annotaion would work further on. We thus proceeded to use the annotation from the paper to avoid further problems that could cause us to not finish in time. We also downloaded the derived protein sequences that the genes encoded, to perform a functional annotation with EGGnog. This resulted in 2105 identified protein orthologs out of the 2145 sequences submitted. As suspected many of these were enzymes related to metabolism, for example carbohydrate related enzymes.

# Differential expression analysis



