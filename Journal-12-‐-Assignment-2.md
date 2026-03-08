_Estimated: 20h, Actual: 25h, Start Date: 2026-02-24, End Date: 2026-03-10_

# About

This journal entry documents my journey through Assignment 2.

# Thresholded over-representation analysis

My process of running the Thresholded Over-Representation Analysis (ORA) using the `gprofiler2` package in R, following the CBW Workshop tutorial. I used the 109 significant genes identified in my first assignment (SARS-CoV-2 infected NHBE cells) to see which biological pathways are being "hit" the hardest.


## Setting up the Query

I had to make sure I wasn't just copy-pasting genes into the g:profiler website anymore. I used the `gost()` function as shown in the workshop notes. I separated my genes into up-regulated (88) and down-regulated (21) since running them together can sometimes overshadow the signal of the smaller group.

## Parameters

I followed the tutorial's advice on the following settings:

* Sources: I stuck to GO:BP, REAC, and WP.
* IEA: I set `exclude_iea = TRUE`. I want the high-quality stuff, not just computer-predicted hits.
* Filtering: I had to filter the `term_size` between 3 and 250. If I didn't, the top results were just vague terms like "Biological Process" or "Metabolism".

## Encountering `NULL`

When I ran the down-regulated set (the 21 genes), I got a `NULL `result at first. I was confused at first but then remembered to relax the threshold to 0.1 just to see if anything was there, and a few pathways popped up. This confirmed that with only 21 genes, the statistical power is just really low for a standard ORA.

## Reflecting on the ORA

Using the R package `gprofiler2` is way better than the website because I can just re-run the chunk if I find a typo in my gene list.

# Non-thresholded gene set enrichment analysis

## Using the GSEA CLI

I decided to run GSEA 4.4.0 through the command line in R rather than just using the desktop app GUI. It took way longer to set up than I expected because of path errors . I had to update my YAML parameters a couple times just to get the script to find the different files.

## GMT Version Issues

I tried using the most recent March 2026 GMT file from BaderLab, but it kept throwing Error 6102 (duplicate gene set names). I almost spent an hour writing a deduplication script, but then I tested the September 01, 2025 version instead. It loaded perfectly without any deduplication hacks, so I stuck with that.

## Comparing the methods

The difference is quite big between an ORA, which found 772 upregulated and 0 downregulated pathways, and a GSEA, which found 1,603 significant upregulated pathways and actually recovered 14 downregulated ones ($FDR < 25\%$).Seeing those 14 pathways in the "na_neg" phenotype was a relief since it proves there is a suppressed signal involving things like FGFR signaling and mitotic division, it's just too subtle for a simple hypergeometric test.

## Reflecting on the GSEA

GSEA feels much more robust because it uses all 12,039 genes instead of just my "best" 109. It’s a bit finicky to get the CLI working in the Rmd, but the index.html report it spits out is much more detailed than the g:Profiler output.
