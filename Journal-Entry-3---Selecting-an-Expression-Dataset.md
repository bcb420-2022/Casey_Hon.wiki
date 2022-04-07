# Journal Entry 3 - Selecting an Expression Dataset
## Objective
To find an interesting expression dataset for use in Assignment 1.

Estimated Duration: 0.5 hours

Actual Duration: 4 hours

## Procedure
1. Used GEO DataSet Browser to identify dataset of interest.
2. Initialized RNotebook for Assignment.

## Results
* Tried to use the GEOmetadb package from Lecture 3 but was having issues with installing due to timeout error, so opted for browser version instead.

Dataset of interest: [GSE101521: Whole-transcriptome brain expression and exon-usage profiling in major depression and suicide](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE101521)

* **Insight!** I had a hard time identifying one that fit into the Assignment requirements without properly understanding how to read the GEO Accession pages and identifying the number of biological replicates, etc. So it took me a couple tries to get a dataset approved.
* What helped was sorting the datasets by "Expression profiling by high throughput sequencing" as the _Experiment Type_ and then checking the _Samples_ to see whether there were biological replicates. I also looked over the Supplementary Data files when choosing a dataset to see what the data looked like to ensure they were mapped to unique identifiers and had enough replicates.
* I also clarified what biological replicates means, which is groups of samples that have the same condition or control. In my case, the classification is non-psychiatric controls (CON, N=29), DSM-IV major depressive disorder suicides (MDD-S, N=21) and MDD non-suicides (MDD, N=9). 

* EDIT: I ended up having to change my dataset (_again..._) to: [GSE165708: Epigenetic impairment and blunted transcriptional response to Mycobacterium tuberculosis of alveolar macrophages from persons living with HIV (RNA-Seq)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE165708)

Link to RNotebook: [https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd](https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd)