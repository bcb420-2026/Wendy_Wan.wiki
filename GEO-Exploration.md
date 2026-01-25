Estimated: 5h, Actual: 8h, Start Date: 2025-01-24, End Date: 2025-01-25

## About
This entry outlines the process for completing the [**GEOmetadb Tutorial**](https://github.com/bcb420-2026/Exercise_Finding_Expression_data). Main sections include:
* [1. Introduction](#introduction)
* [2. Setting up `Geometadb`](#setting-up-geometadb)
* [3. Exercises](#exercises)
* [4. Thoughts and Conclusion](#thoughts-and-conclusions)

## 1. Introduction 

### 1.1 Gene Expression Omnibus (GEO)
a public repository for expression data: [https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/)

### 1.2 GEO Datatypes
* **GSE — Series**: links related samples and describes the study; may include archives of raw/processed files.
* **GSM — Sample**: per‑sample description and data; each GSM belongs to exactly one platform (GPL).
* **GPL — Platform**: array/sequencer description; many GSMs can map to a single GPL.
* **GDS — Dataset**: curated collections of comparable samples on the same platform with uniform processing.

## 2. Setting up `Geometadb`

### 2.1 Install required packages
```
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
if (!requireNamespace("GEOmetadb", quietly = TRUE))
  BiocManager::install("GEOmetadb")
if (!requireNamespace("DBI", quietly = TRUE))
  install.packages("DBI")
if (!requireNamespace("RSQLite", quietly = TRUE))
  install.packages("RSQLite")
if (!requireNamespace("dplyr", quietly = TRUE))
  install.packages("dplyr")
if (!requireNamespace("ggplot2", quietly = TRUE))
  install.packages("ggplot2")
```

### 2.2 Get the SQLite Database
```
library(GEOmetadb)
if (!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
file.info('GEOmetadb.sqlite')
```

### 2.3 Connect to Database
```
library(DBI)
library(RSQLite)
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

### 2.4 Explore Tables and Fields
```
dbListTables(con)
dbListFields(con, 'gse')
```

## 3. Exercises

Exploration of the `Geometadb` package and it's functionality could be found in the [GEO_exploration.Rmd](/tree/main/Wendy_Wan/homework/geo/GEO_exploration.Rmd)

### 3.1 Chapter 6 Exercises Answers

Attempts to obtain `glp.title`, `glp.technology` and `glp.organism` data from the following GEO Series returned `NA`. They were subsequently looked up using the GSE IDs on the web.

### 3.1.1 GEO Series GSE201427
```
sql <- "SELECT * FROM gse WHERE gse.gse = 'GSE201427'"
rs <- dbGetQuery(con, sql)
```
* **Data Type**: Illumina HiSeq 4000, high-throughput sequencing
* **Disease/Model**: Homo sapiens
* **# of Samples**: 8
* **# Control/# Disease**: 5/3

### 3.1.2 GEO Series GSE166530
```
sql <- "SELECT * FROM gse WHERE gse.gse = 'GSE166530'"
rs <- dbGetQuery(con, sql)
```
* **Data Type**: Illumina NovaSeq 6000, high-throughput sequencing
* **Disease/Model**: Homo sapiens
* **# of Samples**: 41
* **# Control/# Disease**: 5/36

### 3.1.3 GEO Series GSE162183
```
sql <- "SELECT * FROM gse WHERE gse.gse = 'GSE162183'"
rs <- dbGetQuery(con, sql)
```
* **Data Type**: Illumina NovaSeq 6000, high-throughput sequencing
* **Disease/Model**: Homo sapiens
* **# of Samples**: 6
* **# Control/# Disease**: 3/3

### 3.1.4 GEO Series GSE186458
```
sql <- "SELECT * FROM gse WHERE gse.gse = 'GSE186458'"
rs <- dbGetQuery(con, sql)
```
* **Data Type**: Illumina NovaSeq 6000, high-throughput sequencing
* **Disease/Model**: Homo sapiens
* **# of Samples**: 253
* **# Control/# Disease**: NA (All healthy)

### 3.1.5 GEO Series GSE264108
This dataset cannot be found through the `Geometadb` package due to its recency and the package not yet being updated. Upon running the following code, the most recent GEO experiment submitted was 2024-02-29.
```
dbGetQuery(con, "SELECT gse, title, submission_date FROM gse ORDER BY submission_date DESC LIMIT 1")
```

## 4. Thoughts and Conclusion
Following the GEOmetadb Tutorial has taught me very rudimentary SQL syntax, which I should further familiarise myself with through self-exploration. The lack of the final GEO dataset also serves as a reminder that not every experiment will be available through the package, and certain GSE codes may be outdated.

