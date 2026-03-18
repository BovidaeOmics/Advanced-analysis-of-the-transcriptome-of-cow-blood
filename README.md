# Advanced RNA-seq Gene Expression Analysis Pipeline (Dairy Cattle)

This repository provides a complete RNA-seq downstream analysis workflow for cattle transcriptome studies. The pipeline includes gene expression quantification, PCA, differential expression analysis, functional enrichment, transcription factor discovery, co-expression network analysis, clustering, and immune cell deconvolution.

The workflow is designed for bulk RNA-seq data and supports reproducible research.



**Expressed Gene Identification**

Purpose:
Identify reliably expressed genes across samples using TPM normalization and prevalence filtering.

Input:
Mycount.table

* Geneid
* Gene length
* Raw read counts per sample

Main Steps:

1. Convert raw counts to RPK
2. Normalize RPK to TPM
3. Filter genes with:
   TPM ≥ 0.1
   Expressed in ≥20% of samples
4. Extract filtered gene count matrix

Output:
MyfilterTPM.xlsx
TPM matrix of expressed genes

MyTPMFilterGeneCount.xlsx
Raw count matrix of expressed genes

**Principal Component Analysis (PCA)**

Purpose:
Evaluate clustering patterns among samples and detect group effects.

Input:
Expressed gene count matrix
Sample metadata file (cowinfo.xlsx)

Analysis:

* PCA based on normalized expression matrix
* Samples colored by lactation stage
* Samples shaped by production group (LP vs HP)

Output:
PCA.pdf


**Differential Expression Analysis (Stage-wise LP vs HP)**

Purpose:
Identify differentially expressed genes between LP and HP cows at each lactation stage.

Method:
Differential expression analysis performed using DESeq2 negative binomial modeling.

Input:
Stage-specific count matrix
Sample group information

Filtering Criteria:
Adjusted p-value ≤ 0.05
Absolute log2 fold change ≥ 0.1

Output:
AllExpGenes.xlsx
All tested genes including non-significant genes

DEGs.xlsx
Significant differentially expressed genes only

**DEG Visualization**


Line Plot of DEG Numbers
Shows dynamic changes in DEG counts across lactation stages.

Output:
LinePlot.pdf

Volcano Plot
Displays statistical significance versus fold change.

Output:
DEGsVolcano.pdf

**Functional Enrichment Analysis**

Purpose:
Identify enriched biological functions and pathways associated with DEGs.

Method:
Functional enrichment performed using clusterProfiler.

 Gene Ontology (GO) Enrichment
Categories include:

* Biological Process
* Molecular Function
* Cellular Component

Output:
Degs_go.xlsx
Degs_go.pdf

 KEGG Pathway Enrichment
Pathway analysis based on KEGG database.

Output:
Degs_kegg.xlsx
Degs_kegg.pdf

**Stage-Specific DEG Analysis**

Purpose:
Identify genes specifically expressed at individual lactation stages.

Method:
Linear modeling using limma.

Output:
Stage-specific DEG result tables
Combined heatmap of stage-specific genes (heatmap.pdf)
Combined enrichment plots

**Transcription Factor Motif Analysis**

Purpose:
Identify transcription factor binding motifs enriched in DEGs.

Motif Discovery Tool:
HOMER motif discovery suite (Linux environment)

Analysis Steps:

1. Motif enrichment analysis
2. Motif result parsing in R
3. Motif logo visualization

Output:
homer_results.xlsx
TFsLog.pdf

**Weighted Gene Co-expression Network Analysis (WGCNA)**

Purpose:
Construct gene co-expression modules and identify trait-associated networks.

Method:
Network analysis performed using WGCNA.

Major Steps:

* Sample clustering and outlier removal
* Soft-threshold power selection
* Module detection
* Module merging
* Module–trait correlation analysis
* Hub gene network export for Cytoscape

Output:
Sample clustering plots
Soft threshold plots
Gene dendrograms
Module–trait relationship heatmap
Network files for Cytoscape
module_dataframe_gene.xlsx

**Time-Series Expression Clustering**

Purpose:
Cluster genes with similar expression patterns across lactation stages.

Method:
Soft clustering using Mfuzz.

Output:
Gene expression trend plots
Cluster heatmaps
MfuzzClusterResults.xlsx

**Bulk RNA-seq Cell Type Deconvolution**

Purpose:
Estimate immune cell composition from bulk transcriptome data.

Method:
Deconvolution performed using DWLS algorithm.
Single-cell reference signatures derived from Seurat.

Output:
Cell proportion matrix
Stacked bar plots of cell composition
Group comparison plots

**Statistical Analysis of Cell Proportions**

Purpose:
Compare immune cell composition differences between:

* LP vs HP groups
* Lactation stages

Methods:
Two-sample t-test
Multiple testing correction
Boxplot visualization

Output:
Group comparison boxplots
Stage comparison boxplots

**Software Environment**

R Packages:
openxlsx
ggplot2
DESeq2
limma
clusterProfiler
WGCNA
Mfuzz
ComplexHeatmap
tidyverse

External Tools:
HOMER (motif analysis)
Cytoscape (network visualization)

============================================================
