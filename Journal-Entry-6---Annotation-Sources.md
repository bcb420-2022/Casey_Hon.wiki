# Journal Entry 6 - Annotation Sources
## Objective
Describe an annotation dataset that adds functional, process, location, disease status, etc to a set of genes.

Estimated Duration: 1 hour

Actual Duration: 1 hour

## Procedure
1. I looked through [PharmacoDB](https://pharmacodb.pmgenomics.ca/datasets) to identify the [CCLE](https://sites.broadinstitute.org/ccle) dataset. 

## Results
1. What sort of data is it? What sort of information does it offer us?
* [The Cancer Cell Line Encyclopedia (CCLE)](https://sites.broadinstitute.org/ccle/) is a project that aimed to genetically characterize 947 cancer cell lines from human cancer models. 
* In Phase I of the CCLE Project, cell lines were collected from publicly accessible cell line repositories from around the world. DNA and RNA was then extracted from each expanded cell line, and used to generate Affymetrix SNP 6.0 data, Affymetrix U133 2.0+ expression array data, point mutation profiles, and hybrid capture exon sequencing of known or putative cancer genes across the CCLE (Barretina et al., 2012). Pharmacologic testing was also performed on about half of the cell lines (479) with 24 different anti-cancer drugs.
* In Phase II of the project, Next-Gen sequencing was applied by RNA-seq, exome sequencing, mass reaction monitoring mass spec quantification, and reverse phase protein array analysis (Ghandi et al., 2019). 
* Phase III of the project is ongoing, but so far consists of Tandem-mass tagging mass spectrometry data (Nusinow et al., 2020). 

2.  When and where was it published? Was it published?
* The CCLE was first published in 2012 in Nature: [The Cancer Cell Line Encyclopedia enables predictive modelling of anticancer drug sensitivity](https://pubmed.ncbi.nlm.nih.gov/22460905/).
* There have been several publications following this on the data from each of the three phases so far. They started to publish as the CCLE Consortium too [Pharmacogenomic agreement between two cancer cell line data sets](https://pubmed.ncbi.nlm.nih.gov/26570998/).
* The latest publication is: [Quantitative Proteomics of the Cancer Cell Line Encyclopedia](https://pubmed.ncbi.nlm.nih.gov/31978347/).

3.  Is this annotation set updated regularly or is it a static source?
* It is updated regularly with new characterizations, as explained above. However, the set of cell lines is static (the same ~1000).

4.  Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
* The data, cell line annotations, and all new data (RNA expression, histone modification, proteomics, metabolomics) can be found on their [website](https://sites.broadinstitute.org/ccle/datasets) or on [DepMap](https://depmap.org/portal/download/). 

5.  How is the data formatted and released? Does it exist in some sort of standard file format?
* The data is in csv format. CSV (comma-separated values) is a very standard file format that uses commas as a delimiter between values.

6.   What identifiers are associated with these annotations?
* The dataset uses their own Cell Line names and associated CCLE Code as identifiers. 

## Conclusions and Outlook
This dataset looks interesting to use and it's impressive that the 1000-ish cell lines they started with can be continuously expanded on with more and more technologies to produce more data.

## Notes/References
Barretina, Jordi et al. “The Cancer Cell Line Encyclopedia enables predictive modelling of anticancer drug sensitivity.” Nature vol. 483,7391 603-7. 28 Mar. 2012, doi:10.1038/nature11003

Cancer Cell Line Encyclopedia Consortium. and Genomics of Drug Sensitivity in Cancer Consortium. “Pharmacogenomic agreement between two cancer cell line data sets.” Nature vol. 528,7580 (2015): 84-7. doi:10.1038/nature15736

Ghandi, Mahmoud et al. “Next-generation characterization of the Cancer Cell Line Encyclopedia.” Nature vol. 569,7757 (2019): 503-508. doi:10.1038/s41586-019-1186-3

Nusinow, David P et al. “Quantitative Proteomics of the Cancer Cell Line Encyclopedia.” Cell vol. 180,2 (2020): 387-402.e16. doi:10.1016/j.cell.2019.12.023