_Estimated: 2h, Actual: 5h, Start Date: 2025-03-01, End Date: 2025-03-01_

## About

This entry follows the exploration of using the [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) website to perform an Over-Representation Analysis (ORA) from the [tutorial provided](https://baderlab.github.io/CBW_Pathways_2024/gprofiler-lab.html) as well as answers to the BCB420 g:Profiler [homework assignment](#homework-assignment).

# What is G:Profiler?

g:Profiler performs a gene-set enrichment analysis using a hypergeometric test (Fisher’s exact test) with the option to consider the ranking of the genes in the calculation of the enrichment significance (minimum hypergeometric test).

## Input Query

* Gene list can be space-separated on one per line
* Input list can contain a mix of gene and protein IDs, symbols and accession numbers.
* Duplicated and unrecognised IDs will be removed automatically, and ambiguous symbols can be refined in an interactive dialogue after submitting the query.
* Driver terms in GO are highlighted.

## Parameters

* ****Significance threshold****: set to `Benjamini-Hochberg FDR`
* ****User threshold****: select 0.05 to return only pathways that are significant (FDR < 0.05).
    * _If g:Profiler does not return any results increase the threshold (0.1, then 1) to check that g:Profiler is running successfully but there are simply no significant results for your query._

****Under Data Sources Tab****:
* Unselect all gene-set databases by clicking the `clear all` button.
* ****Gene Ontology category****: check GO `Biological Process` and `No electronic GO annotations`(discard less reliable GO annotations that are not manually reviewed).
    * If g:Profiler does not return any results, uncheck the No electronic GO annotation option to expand annotations used in the test.
* ****Biological pathways category****: check `Reactome` and check `WikiPathways`.

### Post-Analysis Message
![message example](https://baderlab.github.io/CBW_Pathways_2024/Module2/gprofiler/images/gp4.png)

If the above message appears after clicking 'Run Query' - _Select the Ensembl ID with the most GO annotations (all)_, then do the following:
* For each ambiguous gene, select its correct mapping. Ambiguous mapping is often caused by multiple Ensembl ids for a given gene and are easy to resolve as a user.
* Rerun query.

## Understanding the Results

### Detailed Results Tab

The number of tables displayed corresponds to the number of data sources selected. Each row of the table contains:
* ****Term name****: gene-set name
* ****Term ID****: gene-set identifier
* ****Padj****: FDR value
* ****-log10(Padj)****: enrichment score calculated using the formula ``-log10(padj)``
* ****Variable number of gene columns****

### Stats Tab

Displays the gene set size (T), size of gene list (Q), the number of genes that overlap between the gene list and the tested gene-set (TnQ), as well as the number of genes in the background (U).

__Tip: Change the max Term size from 10000 to ****250**** and the min Term size from 1 to ****3****.__

## Saving the Results

Select ``GEM`` in the __Detailed Results__ panel to save the results in a text file in the ****Generic Enrichment Map**** format to be used downstream for visualisation in ``Cytoscape``.

## Get gmt file

1. ****Download pathway database files****: Click on the _combined name.gmt link_ to download a file named `combined name.gmt` containing a pathway database gmt file with all the available sources.

2. ****Concatenate GO:BP, Reactome and WikiPathways gmt files****: 
` cat hsapiens.GO:BP.name.gmt hsapiens.REAC.name.gmt hsapiens.WP.name.gmt > hsapiens.pathways.name.gmt
`

## Record g:Profiler version

In future publications, using the enrichment results, it is important to note the methods and the version of software used for any analysis. Additionally, to verify and re-run the analysis, it is important to use the same version as the initial analysis. Visit g:Profiler's [Archives](https://biit.cs.ut.ee/gprofiler/page/archives) page to revisit previous versions.

The g:Profiler version can be found:
* At the bottom of overview tab the version is listed
* Click on the Query Info tab to see all the parameters, including the g:Profiler version, used for the analysis

_Notes: Deciphering the version from the listed tag e111_eg58_p18_b51d8f08: e111 - Ensembl version 111, eg56 - Ensembl genomes version 58_

_Tip: Embed it in the g:Profiler geneset file name used for the analysis. Instead of naming the file `hsapiens.pathways.name.gmt`, name it `hsapiens.pathways_e111_eg58_p18_b51d8f08.name.gmt`_

** Loading and using a custom .gmt file and running the query

Uploading a custom gmt file enables us to use alternate pathway data sources not available in g:Profiler.

# Homework Assignment
The following analysis will use this list of genes, [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as the query set and run a g:Profiler enrichment analysis with the following parameters:

* Data sources: Reactome, Go biological process, and Wiki pathways
* Multiple hypothesis testing: Benjamini-Hochberg FDR 

## What is the top term returned in each data source?

The top term returned from each dataset:

1. GO:Biological Processes: **Immune system process**

2. Reactome: **Immune System**

3. Wiki pathways: **Allograft rejection**

## How many genes are in each of the above genesets returned?

The number of genes in each of the top 5 genesets from each dataset:

1. GO:Biological Processes: **Immune system process** contains 2871 genes

2. Reactome: **Immune System** contains 2085 genes

3. Wiki pathways: **Allograft rejection** contains 88 genes

## How many genes from our query are found in the above genesets?

1. GO:Biological Processes: **Immune system process** contains 292 genes from our query

2. Reactome: **Immune System** contains 220 genes from our query

3. Wiki pathways: **Allograft rejection** contains 32 genes from our query

## Changing geneset size settings

After changing the g:Profiler settings so that the returned genesets are between 5 and 200 genes in size, the results changed. Now the top term returned from each dataset is:

1. GO:Biological Processes: **positive regulation of T cell mediated cytotoxicity**

2. Reactome: **Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell**

3. Wiki pathways: **Allograft rejection**

## Which of the 4 ovarian cancer expression subtypes do you think this list represents?

The four molecular expression subtypes of high-grade serous ovarian cancer (HGSOC), as identified by The Cancer Genome Atlas (TCGA), are immunoreactive, mesenchymal, differentiated, and proliferative. I believe this list represents the immunoreactive subtype.

## Bonus
The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

The TFEC gene is not found in any of the pathways returned by g:Profiler for our query. It's associated with 


