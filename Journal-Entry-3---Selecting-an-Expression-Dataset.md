# Journal Entry 3 - Selecting an Expression Dataset
## Objective
To find an interesting expression dataset for use in Assignment 1.

Estimated Duration: 0.5 hours

Actual Duration: 2 hours

## Procedure
1. Used GEO DataSet Browser to identify dataset of interest.
2. Initialized RNotebook for Assignment.

## Results
* Tried to use the GEOmetadb package from Lecture 3 but was having issues with installing due to timeout error, so opted for browser version instead.

Dataset of interest: [A leukemia-protective germline variant mediates chromatin module formation via transcription factor nucleation](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE162387)

* Had a hard time identifying one that fit into the Assignment requirements without properly understanding how to read the GEO Accession pages and identifying the number of biological replicates, etc. So it took me a couple tries to get a dataset approved.
* What helped was sorting the datasets by "Expression profiling by high throughput sequencing" as the _Experiment Type_ and then checking the _Samples_ to see whether there were biological replicates. I also looked over the Supplementary Data files when choosing a dataset to see what the data looked like to ensure they were mapped to unique identifiers and had enough replicates.

Link to RNotebook: [https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd](https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd)