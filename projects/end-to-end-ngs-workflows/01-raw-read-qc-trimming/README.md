# 01 — Raw-read QC and trimming

**Dataset:** SRR9075827; paired-end practical. **Tools:** SRA Toolkit 3.4.1, FastQC 0.13.0, Trimmomatic 0.39.

Trimmomatic settings recorded: `LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50`.

| Metric | Count | Percent |
|---|---:|---:|
| Input read pairs | 961,462 | — |
| Both surviving | 908,217 | 94.46% |
| Forward only | 32,664 | 3.40% |
| Reverse only | 17,342 | 1.80% |
| Dropped | 3,239 | 0.34% |

These are previously recorded run statistics. Add the original Trimmomatic log and raw/trimmed FastQC HTML/ZIP reports before marking this workflow fully reproducible.

Workflow: retrieve SRA → confirm paired FASTQ → FastQC raw → interpret quality/adapters/GC → Trimmomatic → FastQC trimmed → compare reports. Do not treat every FastQC warning as automatic failure; interpret each module in context.
