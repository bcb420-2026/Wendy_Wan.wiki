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
    * _If g:Profiler does not return any results increase the threshold (0.1, then 1) to check that g:Profiler is running successfully but there are simply no significant results for your query._

**Under Data Sources Tab**:
* Unselect all gene-set databases by clicking the `clear all` button.
* **Gene Ontology category**: check GO `Biological Process` and `No electronic GO annotations`(discard less reliable GO annotations that are not manually reviewed).
    * If G:Profiler does not return any results, uncheck the No electronic GO annotation option to expand annotations used in the test.
* **Biological pathways category**: check `Reactome` and check `WikiPathways`.

### Post-Analysis Message
![message example](https://baderlab.github.io/CBW_Pathways_2024/Module2/gprofiler/images/gp4.png)

If the above message appears after clicking 'Run Query' - _Select the Ensembl ID with the most GO annotations (all)_, then do the following:
* For each ambiguous gene, select its correct mapping. Ambiguous mapping is often caused by multiple Ensembl ids for a given gene and are easy to resolve as a user.
* Rerun query.