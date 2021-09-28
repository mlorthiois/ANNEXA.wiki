# Annotation quality report

See an [example of report](https://github.com/mlorthiois/ANNEXA/blob/master/examples/results/qc_gtf.pdf).

## At gene level

_Page 3: Number of genes_

Number of genes per biotypes and source. Here, 158 lncRNAs + 197 mRNAs genes from input
annotation, and 317 lncRNAs + 15 mRNAs novel genes annotated by ANNEXA.

_Page 4: Gene length distribution_

Distribution of gene lengths. Gene lengths is computed by summing exon lengths of the longest isoform.

_Page 5: Proportion of mono versus multi-isoform genes_

Proportion of genes with 1 versus at least 2 isoforms, according to biotype and source.

_Page 6: Distribution of gene counts_

Distribution of gene expression accross all sample bams.

_Page 7: Number of genes according to his number of samples with more than 1 count_

Number of genes expressed in n samples. Here, 81 novel lncRNAs are expressed in only 1 of the 3
samples, whereas 118 mRNAs from input annotation are expressed in 3 of the 3 sample bams.

_Page 8: Number of novel genes (log) based on isoform number and number of samples with at least 1
count_

Distribution of the number of isoforms according to the number of samples. Here, genes expressed in
1 of 3 samples are maily composed of 1 isoform, and are sometimes 3 isoforms, whereas in genes
expressed in 3 samples are more often composed of 2 or more isoforms.

_Page 10: Number of 5' and/or 3' gene extensions_

Number of gene from input annotation that have a 5' and/or a 3' gene extension thanks to novel
isoforms.

_Page 11: Distribution of gene extensions lengths_

Distribution of gene extensions lengths of gene from input annotation with novel isoforms.

## At transcript level

_Page 13: Number of transcripts_

Number of transcripts, according to biotype and source, which are already in the input annotation
(darker), novel isoforms of known genes (intermediate) and novel transcripts from novel gene
(lighter).

_Page 14: Transcript length distribution_

Same as page 4 on transcript level.

_Page 15: Proportion of mono versus multi exonic transcripts_

Proportion of transcripts with 1 versus at least 2 exons, according to source and biotype.
