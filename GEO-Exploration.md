Estimated: 5h, Actual: h, Start Date: 2025-01-24, End Date: 2025-01-25
### Gene Expression Omnibus (GEO)
a public repository for expression data: [https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/)

### GEO Datatypes
* **GSE — Series**: links related samples and describes the study; may include archives of raw/processed files.
* **GSM — Sample**: per‑sample description and data; each GSM belongs to exactly one platform (GPL).
* **GPL — Platform**: array/sequencer description; many GSMs can map to a single GPL.
* **GDS — Dataset**: curated collections of comparable samples on the same platform with uniform processing.

## Setting up `Geometadb`

### Install required packages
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

### Get the SQLite Database
```
library(GEOmetadb)
if (!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
file.info('GEOmetadb.sqlite')
```

### Connect to Database
```
library(DBI)
library(RSQLite)
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

### Explore Tables and Fields
```
dbListTables(con)
dbListFields(con, 'gse')
```

## 
