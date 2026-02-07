_Estimated: 2h, Actual: , Start Date: 2025-02-07, End Date: 2025-02-07_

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





