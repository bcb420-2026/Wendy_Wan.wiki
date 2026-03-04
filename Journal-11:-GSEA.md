_Estimated: 2h, Actual: 3h, Start Date: 2025-03-03, End Date: 2025-03-03_

## About

This entry follows the exploration of using GSEA to perform to perform a gene-set enrichment analysis from the [tutorial provided](https://baderlab.github.io/CBW_Pathways_2024/gsea-lab.html) as well as answers to the BCB420 GSEA [homework assignment](#homework-assignment).

# Files Required

1. Rank file (.rnk)
2. Pathway definition file (.gmt)

## Rank File (`.rnk`)

1. A score `(-log10(pvalue) * sign(logFC))` was calculated from differential expression results. It is used to rank the genes from top up-regulated to top down-regulated (all genes have to be included).
2. Then select the gane names and score columns and save the file as tab delimitec with the extension `.rnk`.

## Pathway definition file (`.gmt`)

This file is the pathway database. For the analysis from the tutorial, it can be downloaded from this [link](http://baderlab.org/GeneSets), which contains gene-sets obtained from MsigDB-c2 and Hallmarks, NCI, Biocarta, IOB, Netpath, HumanCyc, Reactome, Panther, Pathbank, WikiPathways and the Gene Ontology (GO) databases.

The .gmt is a tab delimited text file which contains one gene-set per row. For each gene-set (row), the first 2 columns contain the name and the description of the gene-set and the remaining columns contain the list of genes included in the gene-set. It is possible to create a custom gene-set using Excel or R.

# GSEA Analysis

## 1. Load Data

1. Click ‘Load data’ icon
2. In the central panel, select ‘Method 1’ and ‘Browse for files’.

## 2. GseaPreRanked

Choose the following for the available fields under _Required Fields_:

1. **Gene sets database**: Select 'Local GMX/GMT' tab and select the downloaded.gmt file
3. **Number of permutations**: to **100** just for this tutorial. 
    * The number of permutations is the number of times that the gene-sets will be randomised to create a null distribution to calculate the FDR.
    * _Note: Use 2000 for my own data outside the tutorial_
4. **Ranked list**: select the rank file.
5. **Collapse/Remap to gene symbols**: Change to No_collapse.
    * My rank file already contains the gene symbols, so no need for GSEA to try and convert probe names to gene symbols.

Choose the following for the available fields under _Basic Fields_: 

1. **Analysis name**: change to a meaningful name specific to analysis (eg. Basal_vs_Classical_edgeR). Name will be used as the directory name.
2. **Max size**: default is 500. Exclude larger sets by setting to **200**.
3. **Min size**: default is 15. Include smaller sets by setting to **10**.

_Tip: Set **Enrichment Statistics** field to **p2 **to add more weight on the most top up-regulated and top down-regulated. P2 is a more stringent parameter and it will result in less gene-sets significant under FDR < 0.05._

4. Then click _Run _button

## 2. Results

Click on _Success_ or the `index.html` file in the result folder to launch the results in HTML format in the browser. When examining the results, look for:

1. Check the number of genesets used for the analysis.
    * _Tip: A small number (a few hundred gene sets if using BaderLab gene sets) could indicate an issue with identifier mapping._

2. Check the number of sets that have FDR less than **0.25** to determine what thresholds to start with in creating the enrichment map. For robust data we can set thresholds of FDR less than **0.05 or lower**.

3. Click **Snapshots** to see the trend for the top 20 genesets. Positive phenotype should distribution skewed to left (+ve) and negative phenotype is skewed to right (-ve).

4. Click **enrichment results in TSV** to explore tabular format of results.

# Homework Assignment

I'm given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). A GSEA preranked analysis was performed using the following parameters:

1. [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
2. [genesets from the baderlab geneset](https://download.baderlab.org/EM_Genesets/September_01_2025/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt) (collection from September 1 2025, containing GO biological process, no IEA and pathways)
3. maximum geneset size of **200**
4. minimum geneset size of **15**
5. gene set permutation

## Explain the reasons for using each of the above parameters.

1. **mesenchymal vs immuno rank file**: This file contains the scores of all the genes, `(-log10(pvalue) * sign(logFC))`, calculated from differential expression results. 
2. **genesets from the Baderlab geneset**: This file is the pathway database, which contains gene-sets obtained from MsigDB-c2 and Hallmarks, NCI, Biocarta, IOB, Netpath, HumanCyc, Reactome, Panther, Pathbank, WikiPathways and the Gene Ontology (GO) databases.
3. ** maximum geneset size of 200**: Excludes larger sets
4. **minimum geneset size of 15**: Includes moderately small sets
5. **gene set permutation**: The number of times that the gene sets will be randomised to create a null distribution to calculate the FDR.

## What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? 

The top gene set returned for the Mesenchymal subtype is **HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**. And the top gene set returned for the Immunoreactive subtype is **HALLMARK_INTERFERON_ALPHA_RESPONSE**.

### What is its p-value, ES, NES and FDR associated with it?

**HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**
* **p-value**: 0.000
* **ES**: 0.86
* **NES**: 2.57
* **FDR**: 0.000

**HALLMARK_INTERFERON_ALPHA_RESPONSE**
* **p-value**: 0.000
* **ES**: -0.85
* **NES**: -2.92
* **FDR**: 0.000

### How many genes are in its leading edge?

**HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**: There are 85 genes (152 \* 0.56) in its leading edge.

**HALLMARK_INTERFERON_ALPHA_RESPONSE**: There are 59 genes (82 \* 0.72) in its leading edge.

### What is the top gene associated with this geneset?

**HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**: FBN1

**HALLMARK_INTERFERON_ALPHA_RESPONSE**: PROCR