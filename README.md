# rifaximin-liver-rnaseq
# Rifaximin SSD × Ethanol: Liver RNA-seq Analysis

Differential expression analysis of mouse liver RNA-seq from a study of rifaximin SSD and binge ethanol drinking (Wolstenholme lab, VCU). Companion code for the report *Liver RNA-seq Analysis of Rifaximin SSD and Ethanol: Pipeline Validation and Library-Prep Batch Handling*.

> **Note:** `rifaximin_liver_analysis.R` is a **reconstructed** script. Parts of the original R session history were lost, so the code was rebuilt from the session record. Expected values from the original runs are noted in comments after each result.

## What the script does

| Section | Purpose | Report |
|---|---|---|
| 1 | Checks the original result tables and shows both sexes shared one dispersion estimate | Building the Analysis |
| 2 | Refits DESeq2 separately by sex (vehicle vs. low dose, `~ group`) | Table 3, Figure 1 |
| 3 | Permutation test (shuffled group labels, 10 runs) | Permutation Test |
| 4 | Batch correction with ComBat-seq | Table 7 |
| 5 | Batch modeled as a covariate in the design (`~ batch + group`) | Table 7 |
| 6 | Checks of possible causes of the p-value ramp | Table 4 |
| 7 | Simulated null data at the study design (6 per group, 20 runs) | Table 4, Figure 2 |

## Inputs (not included)

The data are unpublished and are **not** in this repository. The script expects:

- `data/*.csv`: the original DESeq2 result tables (Section 1)
- `data/counts/salmon.merged.gene.SummarizedExperiment.rds`: nf-core/rnaseq Salmon gene counts
- `data/samplesheetLiver.csv`: sample metadata (`sample`, `mouse`, `ethanol`, `ABX`, `sex`)

Outputs are written to `output/`.

## Requirements

R with the Bioconductor packages `DESeq2`, `sva` (ComBat-seq) and `edgeR`.

## Upstream processing

Raw reads were processed with nf-core/rnaseq (STAR alignment, Salmon quantification) before this script.
