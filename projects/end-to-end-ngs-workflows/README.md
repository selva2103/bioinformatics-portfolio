# End-to-End NGS Workflows

A reproducible portfolio of NGS training and internship workflows. The tracks below use different datasets and must remain separate unless sample identity, organism, reference assembly and annotation are confirmed compatible.

## Workflow tracks

1. **Raw-read QC and trimming** — SRR9075827; SRA Toolkit → FastQC → Trimmomatic → FastQC. Recorded paired-end trimming summary is documented in track 01; original reports still need to be added.
2. **Microbial assembly and annotation** — internship workflow exposure: FastQC → Cutadapt → Unicycler → Prokka → QUAST → CheckM2. Dataset accession and run-level results still need recovery.
3. **E. coli DNA-seq alignment** — SRR6671556, E. coli OH-17-16416, reference GCA_020349125.1; BWA-MEM2 → SAMtools.
4. **Separate E. coli K-12 SNP practical** — reference GCF_000005845.2 plus ecoli_bcftools_csq.gff3; BWA → SAMtools → BCFtools. The run accession is not identified in the setup guide. Do not merge with track 03.
5. **RNA-seq quantification** — prepared BAMs SRR12576412 and SRR12576415 plus GENCODE v19 GTF; featureCounts → StringTie → prepDE matrices. Sample condition labels must be verified before differential expression.

## Layout

- `01-raw-read-qc-trimming/`
- `02-microbial-assembly-annotation/`
- `03-ecoli-dnaseq-alignment/`
- `04-ecoli-snp-identification-annotation/`
- `05-rnaseq-quantification/`
- `metadata/` — dataset and software manifests
- `environment/` — software/environment provenance
- `logs/` — execution logs
- `docs/` — workflow map

## Data policy

Store scripts, small text summaries, metadata, diagrams and selected report screenshots in GitHub. Do not commit large raw FASTQ, BAM, reference-index or bulky annotation files. Keep them in local/external storage and record accession, source, filenames and checksums. Never upload human genomic data or confidential internship data to this public repository. Only label a stage completed after running and validating it.
