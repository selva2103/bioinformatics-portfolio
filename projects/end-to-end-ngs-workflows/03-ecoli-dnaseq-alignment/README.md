# 03 — E. coli DNA-seq read alignment

From the Shodhaka alignment setup manual:
- Run: `SRR6671556`
- Organism/strain: *Escherichia coli* OH-17-16416
- Reference assembly: `GCA_020349125.1`
- FASTA: `GCA_020349125.1_PDT000284893.2_genomic.fna`
- Environment: WSL2, Ubuntu 24.04
- BWA-MEM2 training executable reports 2.2.1 (archive named 2.3); SAMtools 1.19.2; HTSlib 1.19.

Workflow: verify matching trimmed paired FASTQ → verify pre-indexed reference package → BWA-MEM2 alignment → SAMtools SAM-to-BAM → sort/index → alignment statistics. Keep reference FASTA and its matching index files together. The manual lists expected outputs such as `SRR6671556_sorted.bam` and `SRR6671556_stats.txt`; these are not proof that outputs already exist here. Keep large BAM/reference files outside GitHub and record provenance/checksums.
