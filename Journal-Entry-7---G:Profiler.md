# Journal Entry 7 - G:Profiler
## Objective
To run a g:profiler enrichment analysis.

Estimated Duration: 2 hours

Actual Duration: 2 hours

## Procedure
1. Inputted list of genes from genelist.txt into g:profiler, and selected the Benjamini-Hochberg FDR option for the Significance threshold parameter, and GO biological process, Reactome, and WikiPathways as the Data sources.
2. Looked at Detailed Results tab to see the sorted list of terms for each data source.
3. Referred to [Over-representation analysis (ORA) practical lab: g:Profiler](https://bioinformaticsdotca.github.io/Pathways_2019_Module2_Lab-GProfiler) from a Bioinformatics.ca workshop to get the following legend:
*  T = gene set size
* Q = gene list size
* TnQ = number of genes that overlap between our gene list and the tested gene-set
* U = number of genes in the background
4. Changed settings for size of geneset by adjusting the Term size paramter from 5 to 200.

## Results
* There were two genes that were flagged as ambiguous: HLA-DQA1 and SIGLEC5 (each gene mapped to two different Ensembl IDs). I ignored this but want to note that if I instead choose the Ensembl ID with the most GO annotations for both, the results differed slightly. _The answers below reflect the results when the ambiguous query genes are ignored._

**1. What is the top term returned in each data source?**
* For GO biological process (GO:BP): immune system process
* For Reactome (REAC): Immune System
* For WikiPathways (WP): TYROBP causal network in microglia

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

Based on the T values of the top term:
* GO:BP size = 2748
* REAC size = 2041
* WP size = 63

**3. How many genes from our query are found in the above genesets?**

Based on the TnQ values of the top term:
* GO:BP: 287
* REAC: 218
* WP: 27

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
Yes, the results changed:

| Geneset | Top term | Number of genes in geneset | Size of intersection | 
| ---- | ----------- | -----------| ----------- | 
| GO:BP | antigen processing and presentation | 127 | 43 |
| REAC | Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell | 181 | 46 |
| WP | TYROBP causal network in microglia | 63 | 27 |

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

The 4 subtypes are: “Differentiated,” “Immunoreactive,” “Mesenchymal,” and “Proliferative” based on the Verhaak et al. 2012 paper. Based on the names of the terms, there are a lot that are related to the immune system, immunity, immunoregulatory interactions, or something along those lines. Therefore I think the list represents the Immunoreactive subtype.

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

Yes, it is annotated in the "response to stimulus," "response to stress," "cellular response to stimulus," and "positive regulation of biological process" pathways in GO:BP. It's not annotated in the other two genesets. 

## Conclusions and Outlook
g:Profiler was a really easy way to perform the gene set enrichment analysis with just the list of genes. It's great to see that they regularly update data from Ensembl's database too so users can be assured the mapping is up to date.

## Notes/References
Verhaak, Roel G W et al. “Prognostically relevant gene signatures of high-grade serous ovarian carcinoma.” The Journal of clinical investigation vol. 123,1 (2013): 517-25. doi:10.1172/JCI65833