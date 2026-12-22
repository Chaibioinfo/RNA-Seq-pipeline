# RNA-Seq-pipeline
Reproducible Nextflow (DSL2) and Docker bulk RNA-seq pipeline (fastp → HISAT2 → featureCounts → DESeq2) supporting both end-to-end FASTQ processing and counts-only differential expression analysis with PCA and volcano plots.

# Bulk RNA-seq Pipeline (Nextflow DSL2 + Docker)

A reproducible, dual-mode bulk RNA-seq workflow built with **Nextflow (DSL2)** and **Docker Biocontainers**. It can run end-to-end from raw paired-end FASTQ files or jump straight into differential expression analysis (`DESeq2`) from an existing count matrix.

Tested on *Glycine max* (soybean) drought-stress RNA-seq data (`PRJDB11892` / `DRR303708`).

## Workflow Overview

1. **QC & Trimming** — `fastp`
2. **Alignment & Sorting** — `HISAT2` + `samtools sort`
3. **Gene Quantification** — `featureCounts` (`subread`)
4. **Differential Expression & Visualization** — `DESeq2` + `ggplot2` (`bin/run_deseq2.R`)

## Repository Structure

```text
.
├── main.nf              # Dual-mode Nextflow DSL2 pipeline
├── nextflow.config      # Docker Biocontainers and resource settings
└── bin/
    └── run_deseq2.R     # DESeq2 script (supports .csv and featureCounts .txt)

