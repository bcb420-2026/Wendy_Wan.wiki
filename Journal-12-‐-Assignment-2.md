_Estimated: 20h, Actual: h, Start Date: 2026-02-24, End Date: 2026-03-10_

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

## Reflection

Using the R package `gprofiler2` is way better than the website because I can just re-run the chunk if I find a typo in my gene list.

