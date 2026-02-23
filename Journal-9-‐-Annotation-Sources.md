_Estimated: 1.5h, Actual: , Start Date: 2025-02-22, End Date: 2025-02-22_

## About

This entry shows the exploration of an annotation data set, ClinVar.

## What sort of data is it? What sort of information does it offer us?

ClinVar aggregates information about genomic variation and its relationship to human health (phenotypes).
- It provides clinical assertions about whether a specific genetic change is Pathogenic, Benign, or has Uncertain Significance.
- It offers a "consensus" view, showing whether different labs agree or disagree on how a mutation affects a patient.

## When and where was it published? Was it published?

ClinVar was launched in April 2013 by the National Center for Biotechnology Information (NCBI), which is part of the US National Institutes of Health (NIH). The primary publication describing it was published in Nucleic Acids Research ([Landrum et al., 2024](https://pubmed.ncbi.nlm.nih.gov/24234437/)).

## Is this annotation set updated regularly or is it a static source?

ClinVar is a regularly updated set with specific scheduled updates based on the data format and scope. For specific details on the schedule, click ([here](https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/)):

- **Web Access**: The website is updated weekly on Mondays.
- **Comprehensive Data Extractions**: Occurs weekly to ensure synchronisation between the web interface and downloaded XML files.
- **Archived Releases**: Comprehensive data releases are archived on the first Thursday of each month.
- Files containing disease names and gene-disease relationships are updated daily.

## Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

- Web Interface: https://www.ncbi.nlm.nih.gov/clinvar/ 
- FTP Download Site: https://ftp.ncbi.nlm.nih.gov/pub/clinvar/ 
- API Access: Via NCBI E-utilities and Entrez Direct

## How is the data formatted and released? Does it exist in some sort of standard file format?

ClinVar is released in several standardised formats:

- **XML**: The most comprehensive format for complete public data sets.
- **VCF (Variant Call Format)**: Used specifically for short variants.
- **TSV (Tab-Delimited)**: Used for summary data about variants, genes, and gene-disease relationships.
- **JSON**: Available for document summaries retrieved via the API.

## What identifiers are associated with these annotations?

ClinVar utilises several specific accessions and cross-references:

- VCV Accession: Identifies a variation record.
- RCV Accession: Identifies a specific variation-condition relationship.
- rs#: Cross-references to dbSNP identifiers.
- nsv: Cross-references to dbVar identifiers.
- Cross-links: The data is linked to NCBI Gene, OMIM, PubMed, and MedGen.