# 05 — RNA-seq gene and transcript quantification

**Inputs in Day 7 guide:** prepared BAM/BAI pairs for `SRR12576412` and `SRR12576415`, plus `gencode.v19.annotation.gtf`. Tools: SAMtools, Subread/featureCounts and StringTie. This practical begins with prepared BAMs; read alignment is not part of this module.

Workflow: verify BAM/BAI/GTF → inspect BAMs → featureCounts gene-level counts using exon features grouped by gene_id → StringTie reference-guided quantification (`-G`, `-e`) per sample → prepDE.py3 gene/transcript count matrices → transcript-to-gene mapping → validate matrix/sample labels.

The Day 7 slides use drug-sensitive versus drug-resistant cancer cells as a teaching example. Accession numbers alone do not establish group labels. Confirm the sample metadata before differential expression; never assign conditions by accession order.
