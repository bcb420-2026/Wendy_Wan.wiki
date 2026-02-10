_Estimated: 20h, Actual: 21h, Start Date: 2025-02-03, End Date: 2025-02-10_

## About

This journal entry serves as a documentation of my progress throughout assignment 1 that are not able to be communicated in the final Rmd notebook that is submitted.

# Feb 03 - Data Selection

- Initially wanted a dataset associated with DCIS, but the one I chose unfortunately did not have a citation upon Professor Isserlin's review. 
- Then, started looking for a dataset. I knew I wanted something related to SARS-CoV-2 because it’s basically defined our lives for the last few years.
- Found GSE147507 (Blanco-Melo et al., 2020). The paper is huge—it has ferrets, human cell lines, and patient lung samples.
- Decided to focus only on the NHBE (Series 1) samples.
- Spent way too much time wrestling with getGEOSuppFiles(). Eventually realized the authors uploaded a massive human count matrix for all their experiments combined, so I had to figure out how to pull just the 6 samples I needed.

# Feb 06 - Data Cleaning

- Started formatting the table. I used grep to isolate the Series1_NHBE samples (3 Mock, 3 Infected).
- Checked for duplicate gene symbols and NA values. Luckily, the authors gave us a pretty clean table with HGNC symbols already mapped. **ID Mapping not needed!**
- Looking at the initial boxplot, the distributions were all over the place with tons of zeros. Used `filterByExpr` in **edgeR**. It cut the gene list down from ~21k to ~12k. It feels like a lot was removed, but the "noise" is gone now.

# Feb 07 - Normalisation

- Applied TMM normalization. The pre-norm density plot was a mess—the peaks didn't line up at all.
- My samples separated perfectly by condition in MDS plot. Mock samples are at the bottom left, and Infected are on the right. No outliers to remove, which is a relief.

# Feb 09 - DE Analysis

- Ran the Quasi-Likelihood (QL) pipeline. I chose this because the rubric asks for a "rigorous" approach, and QL is better for small sample sizes.
- The volcano plot is heavily skewed to the right. Almost everything is up-regulated. This makes sense for a viral "cytokine storm".
- Found 109 statistically significant differentially expressed genes.
- For the heatmap, the Z-score scaling really shows the contrast. The "Infected" replicates look like a solid block of red compared to the blue "Mock" baseline.