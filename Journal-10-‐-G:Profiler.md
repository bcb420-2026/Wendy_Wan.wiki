_Estimated: 2h, Actual: , Start Date: 2025-03-01, End Date: 2025-03-01_

## About

This entry follows the exploration of using the [G:Profiler](https://biit.cs.ut.ee/gprofiler/gost) website to perform an Over-Representation Analysis (ORA) from the [tutorial provided](https://baderlab.github.io/CBW_Pathways_2024/gprofiler-lab.html).

## What is G:Profiler?

G:Profiler performs a gene-set enrichment analysis using a hypergeometric test (Fisher’s exact test) with the option to consider the ranking of the genes in the calculation of the enrichment significance (minimum hypergeometric test).

### Input Query

* Gene list can be space-separated on one per line
* Input list can contain a mix of gene and protein IDs, symbols and accession numbers.
* Duplicated and unrecognised IDs will be removed automatically, and ambiguous symbols can be refined in an interactive dialogue after submitting the query.
* Driver terms in GO are highlighted.

### Parameters

* **Significance threshold**: set to `Benjamini-Hochberg FDR`
* **User threshold**: select 0.05 to return only pathways that are significant (FDR < 0.05).