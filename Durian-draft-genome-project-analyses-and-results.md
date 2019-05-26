# Assembly evaluation
After an assembly has been made, it is important to evaluate the results. A key feature to look at are how fragmented the assembly is. This can be represented by statistics such as N50, and also plots over cumulative contig length. In this project the final genome assembly was evaluated using QUAST, a web based tool that gives the statistics mentioned above and more.

## Results
The following are the results from QUAST. The assembly is to my knowledge not terrible with a N50 of 291731 and no no contigs under 1000 bp long. However, compared to the the assembly from the paper, which is a single contig it is very fragmented. It was expected to be more fragmented, since in the article they claim they performed an assembly with CANU but discarded it because it was more fragmented than the FALCON assembly. We discarded our assembly in belief that it was how fragmented it was that caused the problems we experienced with the annotation. This however turned out not to be the problem, and I think our original assembly was to be considered quite adequate.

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

![](<blockquote class="imgur-embed-pub" lang="en" data-id="scelDpc"><a href="https://imgur.com/scelDpc">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>)
