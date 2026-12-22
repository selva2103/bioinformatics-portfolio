# 04 — E. coli SNP identification and annotation

**Separate practical:** the Day 5 setup specifies *E. coli* K-12 MG1655 with `GCF_000005845.2_ASM584v2_genomic.fna` and `ecoli_bcftools_csq.gff3`. Its run accession is not stated in the setup guide.

This is not the same reference setup as track 03 (OH-17-16416 / GCA_020349125.1). Keep them separate unless sample/reference compatibility is confirmed.

Intended workflow: verify reads and K-12 reference → QC/trim as appropriate → BWA alignment → SAMtools BAM processing → BCFtools variant calling → filter demonstration thresholds QUAL ≥30 and DP ≥10 → consequence annotation using matching GFF3 → summarise SNPs/indels. These thresholds are practical examples, not universal cut-offs. Do not infer clinical significance from this bacterial exercise.
