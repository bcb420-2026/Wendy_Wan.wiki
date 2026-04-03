_Estimated: 2h, Actual: 2.5h, Start Date: 2025-02-07, End Date: 2025-02-07_

## About

This entry goes into the process of normalising bulk RNA expression data to account for:
1. Technical variation
    * different sequencing depths (library sizes)
    * batch effects (day, reagent, operator)
    * gene length and GC content biases
2. Biological variation
    * condition, tissue, genotype
    * treatment, disease status

# Inspecting data distributions

Before choosing a normalisation method, inspect data distributions.

## Setup

```
library(GEOquery)
library(knitr)
library(dplyr)
library(tibble)
if(!require(tidyverse)){
  install.packages("tidyverse",dependencies = FALSE)
}
library(tidyverse)
library(readr)


```

## Boxplots

Check the distribution of gene expression levels (on a $\log_2$ scale) across your samples. It helps you see if the samples are comparable or if there are technical outliers.

```
library(tidyverse)

# suppose 'mat' is a gene x sample matrix (numeric)
plot_box <- function(mat, main = "", ylab = "log2(counts+1)") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = sample, y = value)) +
    geom_boxplot(outlier.size = 0.2) +
    theme_bw() +
    theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1)) +
    labs(title = main, x = "Sample", y = ylab)
}

plot_box(x[,2:ncol(x)])
```

## Density Plots

It is used alongside the boxplot to visualise the distribution of gene expression across your samples. Specifically, it shows you the shape of the data, helping you identify if your samples have similar profiles or if some are "shifted."

```
plot_density <- function(mat, main = "") {
  df <- as.data.frame(mat)
  df_long <- df |>
    mutate(gene = rownames(df)) |>
    pivot_longer(-gene, names_to = "sample", values_to = "value") |>
    mutate(value = log2(value + 1))

  ggplot(df_long, aes(x = value, colour = sample)) +
    geom_density() +
    theme_bw() +
    labs(title = main, x = "log2(counts+1)", y = "Density") +
    guides(colour = "none")
}

plot_density(x[,2:ncol(x)])
```

# Normalisation methods

Different assays require different methods.

## Library-size scaling

The simplest approach is to divide each sample by its total counts (or reads) to account for sequencing depth. There are other versions of this type of normalisation (RPKM, FPKM, TPM, …) - all of them aim to normalise for library size (the number of reads in a given experiment), but some incorporate additional factors as well.

- Counts-per-million (CPM) - normalises for just library size.
- **Transcripts-per-million (TPM)** - normalises for gene length, then library size. 
- FPKM/RPKM (Fragments Per Kilobase of transcript per Million/Reads Per Kilobase of transcript per Million)- similar, but one uses reads and the other fragments. normalises for gene length and library size at the same time. 
_TPM is preferred._

## Distribution-based normalisation

Methods like quantile normalisation force sample distributions to match and are common in microarrays.

## RNA-seq composition-aware methods

### Trimmed Mean of M-values (TMM) - edgeR

TMM computes scaling factors to adjust effective library sizes.
- looks at most genes, ignores the weird ones
- figures out how different the two samples really are, and uses that to scale the samples so they’re comparable.

```
library(edgeR)

dge <- DGEList(counts = counts)
dge <- calcNormFactors(dge, method = "TMM")
logcpm <- cpm(dge, log = TRUE, prior.count = 1)
```

### Relative Log Expression (RLE)  - DESeq2
This method uses a median-of-ratios approach.
- RLE finds what "most genes" are doing compared to a typical sample
- It adjusts each sample so that the median gene looks the same in all samples

```
library(DESeq2)

dds <- DESeqDataSetFromMatrix(countData = counts, colData = meta, design = ~ condition)
dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)
```

## Worked Example

1. Preview raw table
2. Boxplot + density plot
3. Convert the raw counts to CPM
4. Boxplot + density plot with CPM
5. Filter out lowly expressed genes
6. Boxplot + density plot with CPM + filtered
7. Create design matrix
```
samples <- colnames(x)[2:ncol(x)]
patient  <- unlist(lapply(samples,FUN = function(x){unlist(strsplit(x,split = "_"))[2]}))       
celltype <- unlist(lapply(samples,FUN = function(x){unlist(strsplit(x,split = "_"))[3]}))     
sample_data <- data.frame(samples, patient, celltype)


design <- model.matrix(~ 0 + celltype,data = sample_data)
rownames(design) <- sample_data$samples
colnames(design) <- paste0("celltype", levels(factor(celltype)))
design
```
8. Filter using design information -> Boxplot + density plot
```
to_remove_withdesign <- edgeR::filterByExpr(x_cpm,
                                            min.count = 3,
                                            design = design)
x_cpm_filtered_withdesign <- x_cpm[to_remove_withdesign,]

colnames(x_cpm_filtered_withdesign ) <- paste(sample_data$celltype,
                                              1:nrow(sample_data),sep = "_")

plot_box(x_cpm_filtered_withdesign,
         main = "CPM filtered out lowly expressed - \n - with design matrix")
```

## Normalise Dataset using TMM
```
library(edgeR)

dge <- DGEList(counts = x[,2:ncol(x)])
dge_filtered <- dge[filterByExpr(dge),]
dge_filtered  <- calcNormFactors(dge_filtered , method = "TMM")
norm_cpm <- cpm(dge_filtered , log = FALSE, prior.count = 1)

plot_box(norm_cpm)
plot_density(norm_cpm)
```

## Look at the distribution of samples in 2D space
```
y <- dge_filtered

plotMDS(y, top = 500, labels = colnames(y), 
       col = as.integer(y$samples$group))
legend("topright", legend = levels(y$samples$group),
       col = seq_along(levels(y$samples$group)), pch = 16, bty = "n")
```
Then incorporate the design into the process

## Normalise Dataset using RLE
```
library(DESeq2)

counts <- x[,2:ncol(x)]

keep <- rowSums(counts >= 10) >= 2
counts_filtered <- counts[keep, ]

dds <- DESeqDataSetFromMatrix(countData = counts_filtered, 
                              colData = sample_data,
                              design = design)
dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)

plot_box(norm_counts)
```

