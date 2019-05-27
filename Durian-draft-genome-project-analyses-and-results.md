# Assembly evaluation
After an assembly has been made, it is important to evaluate the results. A key feature to look at are how fragmented the assembly is. This can be represented by statistics such as N50, and also plots over cumulative contig length. In this project the final genome assembly was evaluated using QUAST, a web based tool that gives the statistics mentioned above and more.

## Results
The following are the results from QUAST. The assembly is to my knowledge not disastrous with a N50 of 291731 and no contigs under 1000 bp long. However, compared to the the assembly from the paper, which is a single contig it is very fragmented. It was expected to be more fragmented, since in the article they claim they performed an assembly with CANU but discarded it because it was more fragmented than the FALCON assembly. We discarded our assembly in belief that it was how fragmented it was that caused the problems we experienced with the annotation. This however turned out not to be the problem, and I think our original assembly was actually to be considered at least workable.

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

![Cumulative length](https://github.com/MathiasEngstrom/code-GA/blob/master/cumulative_length.PNG)
Figure 1: Cumulative length of the assembly contigs.

# FastQC evaluation of transcriptome reads
We evaluated the reads quality on one of the transcriptome samples, before and after trimming. This is done to make sure that our reads are of sufficient quality to not provide false information. Trimming removes adapter sequences and the end of reads, which is of poorer quality. We should thus see an improved quality after trimming.

## Results
From the plots provided from FastQC we concluded that the reads were of quite good quality, but deteriorating at the end of the sequence (Figure 2), trimming improved the quality (Figure 3).

![](https://github.com/MathiasEngstrom/code-GA/blob/master/untrimmed_fastqc.PNG)
Figure 2: Quality score per base before trimming. We want to be within the green zone.

![](https://github.com/MathiasEngstrom/code-GA/blob/master/trimmed_fastqc.PNG)
Figure 3: Quality score per base after trimming. We want to be within the green zone.
# Annotation
To find out the functions of the genome, i.e genes etc., we perform a genome annotation. This uses the transciptome and related protein evidence to create models to assign putative genes. It is quite hard to postulate hypothesis for what we might find, since we only have a subset of the entire genome. Things to expect however are general genes necessary for metabolism, and since we are working with a plant, a good sign that we have sensible results would be genes related to photosynthesis, assuming that these are in our part of the genome. This would be performed using the maker2 pipeline, which consists of series of steps to train and improve the models used for gene prediction.

## Results
We experienced much difficulties with the software in this analysis. Seemingly random we got 0 genes when using the SNAP hmm model to predict genes. Initially, the only result we got was about 700 genes predicted using the transcriptome and about 34 000 protein sequnces from a related species _G. arboreum_. We initially thought to proceed with only this prediction, but reasoned that it would be more educational to have a annotation which would provide more sensible results. Also we were running out of time and we were uncertain wheter our annotation would work further on. We thus proceeded to use the annotation from the paper to avoid further problems that could cause us to not finish in time. We also downloaded the derived protein sequences that the genes encoded, to perform a functional annotation with EGGnog. This resulted in 2105 identified protein orthologs out of the 2145 sequences submitted. As suspected many of these were enzymes related to metabolism, for example carbohydrate related enzymes.

# Transcriptome assembly evaluation
Like with the genome assembly, it is important to perform a quality assesment of the transcriptome assembly. Similar properties can be investigated to asses how fragmented the assembly is etc. These basic statistics only give a brief sanity check, and more analyses should in practise be performed to asses the quality.

## Results
An interesting metric to look at is the number of contigs, which indicates that the number of transcripts seems to be within a reasonable span, not extremly large or extremly small, less than 500 and more than 100 000 is implausable according to transrate, however this is of course highly dependent on organism.
The following output was generated from transrate:

Contig metrics:

n seqs                        24280

smallest                        201

largest                       19410

n bases                    27272827

mean len                    1123.26

n under 200                       0

n over 1k                      7176

n over 10k                       34

n with orf                     5259

mean orf percent              34.04

n90                             403

n70                            1174

n50                            2463

n30                            3743

n10                            6153

gc                             0.37

bases n                           0

proportion n                    0.0

# Differential gene expression analysis
A common analysis to investigate differences between samples is differential gene expression analysis. This tells us how the genome is expressed in for example different tissues, refelcting the function of these tissues. We decided to perform an analysis to investigate the expression differences between the four different tissues in our samples. These were root, stem, aril and leaf. Again it is hard to hypothsize what we would encounter since we did not have the entire genome. Results that would make sense however, could include chlorophyll related genes being upregulated in the leaves, enzymes related to production of smelly substances in the fruit etc. A common and nice way to present this is by a heatmap. The level of expression is based on the number of reads mapped to each feature of the genome.

## Results
I counted features CDS with htseq-count, after later research I believe this is incorrect, and it should have been exon instead, unfortunately there was no time to redo the analysis. We ended up producing a heatmap (Figure 4) for the top 35 most differentially expressed genes. We then investigated some of these to see what kind of function these had, and if it made sense with the expression levels in each tissue. Nice examples which could easily be interpreted was the high expression of LOC111283711 chlorophyll a-b binding protein P4, chloroplastic-like in the leaves. The leaves are mainly responable for sugar synthesis through photosynthesis, which utilizes the light-capturing chlorophyll. More interesting
genes that were over-expressed in the fruit were:

gene−LOC111278395: Endoglucanase-like. Connected to cell wall restructuring, which can be related to fruit ripening.


gene−LOC111276214: Myo inositol oxidase-like. Involved in controlling the level of myo inositol in plants. Myo inositol is involed in phosphate storage, a vital nutrient that is packed during seed formation.

The samples were also clustered(using heirarchical clustering) based on the expression. This resulted in two main branches, with the aril(fruit) smaple in one and the rest in the other. Further subclasses were stem and root which were seperated from the leaf. One should be careful to interpret this but this classification seems quite intuative.

![](https://github.com/MathiasEngstrom/code-GA/blob/master/heat_map_final_GA_2019.PNG)
Figure 4: Heat map over the top 15 most differentially expressed genes. Blue-white-red signifies under-equal-over expression compared to mean.

