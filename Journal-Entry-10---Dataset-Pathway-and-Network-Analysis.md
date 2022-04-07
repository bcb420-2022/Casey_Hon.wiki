# Journal 10 - Dataset Pathway and Network Analysis

## Assignment #3

HTML Notebook: https://github.com/bcb420-2022/Casey_Hon/blob/main/A3_CaseyHon.html

## Objective
Perform non-thresholded pathway analysis on ranked data, then summarize and visualize results with Cytoscape and Enrichment map pipeline.

Estimated Duration: 10 hours

Actual Duration: 15 hours

## Procedure
1. Conduct non-thresholded gene set enrichment analysis with ranked set of genes from A2.
2. Install Cytoscape
3. Install EnrichmentMap as Cytoscape App.
4. Create an enrichment map.

## Results
* Followed this EnrichmentMap pipeline to create my networks: https://cytoscape.org/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/11/5
* To adjust to create a more visually-clear network, I followed this protocol: https://baderlab.github.io/EnrichmentMap_Protocol/b-organization-and-clarification-of-the-network.html
* Because some of my network groupings were too interconnected, I increased the edge cutoff to reduce the number of edges in the clusters.

* Used the AutoAnnotate and WikiPathways apps in Cytoscape.

## Conclusions and Outlook
I found Cytoscape and EnrichmentMap to be great to use especially with the pipeline documentation that guided me through the steps. The only thing I wonder is why there aren't legends automatically created, beyond just the initial EnrichmentMap ones. I also resorted to manually annotating nodes/edges but I wish there were easier, automated ways to annotate. I was also surprised that you could so easily move around the nodes/edges, and I wonder whether there would be any loss of information there?

**Insight!** I kept running into issues with file paths, which would work when I knit on my computer but not on Docker! I have to remember to not use absolute paths and instead replace with "./file-name"

## Notes
([Pathway Analysis vs Gene Set Analysis: What is the Difference and When Should I Use Each?](https://advaitabio.com/ipathwayguide/pathway-analysis-vs-gene-set-analysis/)
* Similarity - Both pathway analysis and gene set analysis aim to take gene expression levels and existing knowledge about the given organism to find underlying biological processes and mechanisms
* Differences:
> * Pathway = description of mechanisms or phenomena, usually visualized by a graph.
> > * Example: signaling, metabolic, etc.
> * Gene sets = unordered, unstructured collection of genes. Can be associated with a specific biological process (e.g. cell cycle), location (e.g. on a certain chromosome), disease (e.g. a cancer), or even a set of genes present in a certain pathway (e.g. 128 genes involved in KEGG cell cycle pathway).
> > * Nothing that actually defines a gene set, it could be completely arbitrary.

* When to use Pathway Analysis:
1. You want to know about how genes are known to interact
2. You want to take advantage of sizes and directions of measured expression changes (like with ORA)
3. You want to account for type and direction of interactions on a pathway
4. You want to predict or explain downstream or pathway-level effects
5. You are looking for mechanisms that are specifically affected in your experiment
6. You want your results to be based on most recent knowledge

* When to use Gene Set Analysis:
1. Want to get quick, easy-to-understand answers
2. You have arbitrarily defined gene sets

## References
Kucera, M.; Isserlin, R.; Arkhangorodsky, A., Bader, G. D. (2016). AutoAnnotate: A Cytoscape app for summarizing networks with semantic annotations. 5:1717. 10.12688/f1000research.9090.1

Martens, M.; Ammar, A.; Riutta, A.; Waagmeester, A.; Slenter, D. N.; Hanspers, K.; Miller, R. A.; Digles, D.; Lopes, E. N.; Ehrhart, F.; Dupuis, L. J.; Winckers, L. A.; Coort, S. L.; Willighagen, E. L.; Evelo, C. T.; Pico, A. R.; Kutmon, M. (2021). WikiPathways: connecting communities Nucleic Acids Research. 49(D1): D613–D621. doi.org/10.1093/nar/gkaa1024
