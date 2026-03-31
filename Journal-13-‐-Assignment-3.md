_Estimated: 15h, Actual: h, Start Date: 2026-02-28, End Date: 2026-03-31_

# About

This journal entry documents my journey through Assignment 3.

# Requirements/Instruction Confusion

Across the three assignments, I've noticed a disconnect and a lack of consistency in the instructions and requirements detailed in the rubrics. There are often references to instructions that did not exist, or inconsistencies among the 'Instructions', 'What to hand in', and 'Grading Rubric' sections. This problem was magnified in Assignment 3, where we had a limited amount of time to fully explain our analysis and workflow, but had to meet requirements. 

# Selectively choosing information

To condense Assignment 1 and Assignment 2 into a 5-minute presentation, it was difficult to pick and choose which figures and results I wanted to highlight and touch upon. Rehearsing multiple times to ensure a smooth flow and transition was essential in making the presentation clear as well as be concise when explaining the contents on the slide.

# Content

## Dataset

GSE147507 (Blanco-Melo et al., 2020)

Normal Human Bronchial Epithelial (NHBE) cell line: Primary cells isolated from human airway

6 Samples, 2 Conditions
- 3 Mock (Control)
- 3 Infected (SARS-CoV-2)

## Motivation 
- COVID-19 global pandemic disrupted our daily lives, and permanently altered societal structures worldwide.
- COVID-19 is an infectious disease caused by the SARS-CoV-2 virus.
- Blanco-Melo et al. compared the transcriptional response of SARS-CoV-2 with other respiratory viruses. Describes the imbalanced host response to SARS-CoV-2 drives the development of COVID-19.

## Research Question

How does the transcriptomic landscape of SARS-CoV-2 infected lung cells drive an imbalanced host response?

## Worflow

**Remove Low Read Counts**

filterByExpr from edgeR 
- Three-sample threshold

Check for duplicates
- Rows: genes
- Columns: samples

### Dataset Retrieval

### Normalisation and DE Analysis

1. Trimmed Mean of M-values (TMM)
2. Check for variance and negative binomial distribution relationship

### Non-Thresholded Analysis

- Gene Set Database: BaderLab Gene Sets (September 01, 2025)
- Gene Ontology Biological Processes (GO:BP), Reactome, WikiPathways, No electronic annotations

- Rank Score: −log⁡10(𝑃𝑉𝑎𝑙𝑢𝑒)∗𝑠𝑖𝑔𝑛(𝑙𝑜𝑔𝐹𝐶), 12,039 genes
- Permutations: 2,000
- Size limits: 15-200 genes/set

### Visualisation

**Enrichment Map**
- FDR Q-value cutoff: 0.1
- P-value Cutoff: 1.0
- Edges: Jaccard + Overlap Combined (0.6 cutoff)
- Clustering Algorithm: Markov Clustering (MCL)
- Labels: WordCloud, Max words per label: 3, Min word frequency: 3

# GSEA Results

5,213 gene sets
- 3,682 upregulated
- 1,531 dowregulated

FDR < 25%
- 806 upregulated
- 14 downregulated

## Top 5 Upregulated Pathways

| Gene set | Size | NES | FDR q-val
|---|---|---|---|
| HALLMARK_TNFA_SIGNALING_VIA_NFKB | 147 | 2.94 | 0.000
| HALLMARK_INTERFERON_GAMMA_RESPONSE | 135 | 2.80 | 0.000
| HALLMARK_INTERFERON_ALPHA_RESPONSE | 77 | 2.73 | 0.000
| INTERFERON   ALPHA BETA SIGNALING | 60 | 2.62 | 0.000
| NETWORK   MAP OF SARS COV 2 SIGNALING | 136 | 2.56 | 0.000

## Top 5 Downregulated Pathways

| Gene set | Size | NES | FDR q-val
|---|---|---|---|
| Fibroblast   growth factor receptor signaling pathway | 20 | -1.91 | 0.729
| Negative   regulation of mitotic nuclear division | 32 | -1.88 | 0.536
| Negative   regulation of chromosome segregation | 27 | -1.86 | 0.464
| Negative   regulation of nuclear division | 34 | -1.86 | 0.362
| Central   nervous system neuron development | 26 | -1.86 | 0.295

# Thresholded ORA and Comparison to Non-Thresholded

Data sources: GO Biological Process, Reactome, and WikiPathways
- exclude_iea = TRUE
- ordered_query = FALSE

Significance Threshold: Benjamini-Hochberg FDR 0.05

Gene set Size: 3-250 genes

Separate Queries: 
- 93 up-regulated - 772 significant pathways
- 16 down-regulated - zero significant pathways

# Themes and Analysis

## Protein Catabolism & Proteasome

### SARS‑CoV‑2 reprograms host cells, reshaping translation and proteostasis.
Ubiquitin–proteasome system hijacked for viral replication & assembly (Bojkova et al., 2020).
Viral protein production causes ER stress and unfolded protein response increasing degradation of misfolded/viral proteins (Gavilán et al., 2024)

### Interconnectivity to innate immune sensing cluster (TLR8)
Adaptor proteins and kinases downstream of TLR8 are activated, modified or turned off for immune related signaling (Cockram et al., 2021)

## TLR8 Signaling, MAPK Signaling, Interleukin 1 Production, TNFR Signalling and Tumor Necrosis Factor

TLR8 Detects SARS‑CoV‑2 ssRNA, activating NF‑κB and MAPK pathways, driving transcription of IL‑1β, IL‑6, IL‑8, TNF‑α and other cytokines that are central to cytokine storm and organ damage (Manik et al., 2021)
Cytokine storm: excessive inflammatory response

## Apoptosis Signaling Pathway

Imbalance of low interferons but high cytokines leads to the cytokine storm and tissue damage (Karki et al., 2022)







