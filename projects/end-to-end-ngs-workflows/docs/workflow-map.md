# NGS workflow map

```text
A. Raw-read QC: SRA/FASTQ → FastQC → Trimmomatic or Cutadapt → FastQC

B. Microbial assembly: FASTQ → QC/trimming → Unicycler → Prokka → QUAST + CheckM2

C. E. coli OH-17-16416 alignment (SRR6671556; GCA_020349125.1):
   paired FASTQ → BWA-MEM2 → SAMtools → sorted/indexed BAM → alignment QC

D. Separate E. coli K-12 SNP practical (GCF_000005845.2 + matching GFF3):
   verified reads → BWA → SAMtools → BCFtools calling/filtering → annotation

E. RNA-seq quantification (SRR12576412/15 prepared BAMs + GENCODE v19):
   BAM → featureCounts → StringTie → prepDE gene/transcript matrices
```

These are separate tracks, not one automatically concatenated experiment. A true end-to-end run requires compatible sample IDs, reference/annotation, metadata and verified outputs at each transition.
