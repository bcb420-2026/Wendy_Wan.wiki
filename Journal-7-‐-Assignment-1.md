_Estimated: 20h, Actual: 21h, Start Date: 2025-02-03, End Date: 2025-02-10_

## About

This journal entry serves as a documentation of my progress throughout assignment 1 that are not able to be communicated in the final Rmd notebook that is submitted.

# Feb 03 - Data Selection

- Initially wanted a dataset associated with DCIS, but the one I chose unfortunately did not have a citation upon Professor Isserlin's review. 
- Then, started looking for a dataset. I knew I wanted something related to SARS-CoV-2 because it’s basically defined our lives for the last few years.
- Found GSE147507 (Blanco-Melo et al., 2020). The paper is huge—it has ferrets, human cell lines, and patient lung samples.
- Decided to focus only on the NHBE (Series 1) samples.
- Spent way too much time wrestling with getGEOSuppFiles(). Eventually realized the authors uploaded a massive human count matrix for all their experiments combined, so I had to figure out how to pull just the 6 samples I needed.