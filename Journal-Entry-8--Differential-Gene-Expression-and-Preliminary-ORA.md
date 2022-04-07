# Journal 8 - Differential Gene Expression and Preliminary ORA 

## Assignment #2

HTML Notebook: https://github.com/bcb420-2022/Casey_Hon/blob/main/A2_CaseyHon.html

## Objective
To take the normalized expression data from Assignment #1, rank genes according to differential expression, and perform thresholded over-representation analysis to highlight dominant themes in your top set of genes.

Estimated Duration: 10 hours

Actual Duration: 25 hours

## Procedure
1. Decide on a model design to be used for calculating differential expression.
2. Fit a linear model to this design, then compute statistics of differential expression using Empirical Bayes Statistics (Ritchie et al., 2015).
3. Sort genes by lowest p-values.
4. Correct p-values with multiple hypothesis correction.
5. Show differentially-expressed genes with a volcano plot.
6. Visualize top hits with heat map.
7. Run a thresholded gene set enrichment analysis.
8. Interpret results.

## Results
* I picked to model by sample group since the MDS plot from A1 showed most "clear" clustering in this model compared to others.
* The null hypothesis in this case is that there is no differential expression across sample groups (healthy control, persons living with HIV, and pre-exposure prophylaxis).
* I used the Benjamini-Hochberg procedure for multiple hypothesis correction, which has sufficient false discovery rate.
* I chose to use Over-Representation Analysis (ORA) as the gene set enrichment analysis method since it is one of the most widely used and simple (Maleki et al., 2020). 
* Used the g:Profiler through R to conduct the ORA. This web browser and package is super well-developed and extremely quick, surprisingly.
* Deciding on which gene annotations to include in my g:Profiler analysis was a bit tricky. I decided to research a bit more on my data and it's associated paper to see what I should expect and to help filter out unnecessary gene annotation datasets, such as TRANSFAC which is for transcription factors that would not be relevant for my dataset.

## Conclusions and Outlook
This project was really interesting and I learned a lot about the process of discovering "interesting" genes. I am excited for the next step of further analysis.

**Insight!** Out of the three assignments, I felt most confident about this one (Assignment #2) because there was so much documentation online about differential gene expression/ORA, the steps to do so in R, and supporting forums as seen by my notes to help me understand what I was doing and why. I know bioinformatics is a "newer" field and so often I'll open a Biostars post and see it barely has any feasible answers or are super outdated from 2005. I'm excited to see the progress in the future and how much more efficient our work as bioinformaticians can get one day.

## Notes
What is differential expression?
Based on answer from Dan D in this [Biostars forum](https://www.biostars.org/p/110676/):
* you have two samples from a patient - one from a kidney tumour biopsy, the other from the patient's other kidney (healthy)
* expect that the samples have different amounts of certain mRNA transcripts, since the cells in each sample have different functions and thus transcribe different genes
* want to see which transcripts from the tumour are being produced at significantly higher or lower number in the tumour tissue compared to the healthy tissue
* these differences in transcript production comprise differential expression
* you would sequence the transcripts from the cells in each sample and then align the sequenced reads to the genome
* then see which regions of the genome have coverage, and compare the depth of coverage to see which regions have significantly different coverage depth
* then compare transcripts of interest against a database of known transcripts to determine the differentially expressed genes

What is over-representation analysis? (CCDL for ALSF, 2020).
* a method to determine if a set of genes shares more or fewer genes with gene sets/pathways than we would expect by chance
* pathway analysis = uses predetermined sets of genes that are related or coordinated in their expression in some way to interpret a high-throughput experiment
* The rationale for performing pathway analysis is that looking at the pathway-level may be more biologically meaningful than considering individual genes, especially if a large number of genes are differentially expressed between conditions of interest. 
* many relatively small changes in the expression values of genes in the same pathway could lead to a phenotypic outcome and these small changes may go undetected in differential gene expression analysis.


## References
CCDL for ALSF. Over-representation analysis - RNA-Seq [Web]. (2020). https://alexslemonade.github.io/refinebio-examples/03-rnaseq/pathway-analysis_rnaseq_01_ora.html#1_Purpose_of_this_analysis

Dan D. What is Differential Expression? Biostars [Web]. https://www.biostars.org/p/110676/

Maleki F, Ovens K, Hogan DJ and Kusalik AJ (2020) Gene Set Analysis: Challenges, Opportunities, and Future Research. Front. Genet. 11:654. doi: 10.3389/fgene.2020.00654

Ritchie ME, Phipson B, Wu D, Hu Y, Law CW, Shi W, Smyth GK (2015). “limma powers differential expression analyses for RNA-sequencing and microarray studies.” Nucleic Acids Research, 43(7), e47. doi: 10.1093/nar/gkv007.
