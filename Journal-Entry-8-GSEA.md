# Journal Entry 8 - GSEA
## Objective
Perform a GSEA preranked analysis for the mesenchymal and immunoreactive ovarian cancer subtypes.

Estimated Duration: 2 hours

Actual Duration: 3 hours

## Procedure
1. Install gsea jar and Java.
2. Download protocol files from Bader lab genesets.
3. Followed Enrichment Map Protocol up until step 2.5.
4. Interpret result files.

## Results
**1. Explain the reasons for using each of the above parameters.**

* The mesenchymal vs immuno ranks were used as the a priori gene sets that have been grouped together as they are involved in the same biological pathway in ovarian cancer based on the previous ORA analysis. In this case, the mesenchymal genes were modelled as significantly up regulated genes and the immunoreactive ones were down regulated. In other words, these are the two biological states, or phenotypes, that we are looking to see whether there are any differences between.
* The Bader Lab geneset was used as as the reference list, which is where GSEA would determine whether the members of the mesochymal and immunoreactive gene list are at the top or bottom of the baderlab gene list (Subramanian et al., 2005). The Bader lab genesets are compiled monthly and thus reflect the most up to date gene annotations. We only took the geneset with GO biological process because we know the data does not reflect pathways. We also excluded IEA, which are sets inferred from electronic annotation, making the geneset stronger so that it does not include source-less genes. 
* Maximum and minimum geneset sizes are used so that GSEA knows to ignore gene sets smaller than 15 or larger than 200. This is to normalize for variation in gene set sizes.
* Gene set permutation is used for statistical test calculations. By calculating the test statistics for each permutation of the gene set and then calculating a new statistic for each category, this allows for a more stringent assessment of significance and fewer false positives (GSEA, n.d.). 

**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**

**a. What is its pvalue, ES, NES and FDR associated with it.**

**b. How many genes in its leading edge?**

**c. What is the top gene associated with this geneset.**

* For the Mesenchymal subtype: I looked at the gsea report for positive scores. The top gene set returned was HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION.
    * a. The p-value is 0.0, ES is 0.8635254, NES is 2.5444539, and FDR is 0.0. I think the p-value and FDR are not actually absolute 0 but were rounded to 0.0.
    * b. 145
    * c. FBN1

* For the Immunoreactive subtype: I looked at the report for negative scores. The top gene set returned was HALLMARK_INTERFERON_ALPHA_RESPONSE.
    * a. The p-value is 0.0, ES is -0.85694104, NES is -2.8643172, and FDR is 0.0. Again I'm guessing the p-value and FDR were rounded to 0 and not absolute.

    * b. 79

    * c. PROCR


## Conclusions and Outlook
I found GSEA to be very user-friendly. For future reference, the User Guide is helpful: https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html

## Notes
* GSEA = gene set enrichment analysis, a computational method that determines whether an a priori defined set of genes shows statistically significant, concordant differences between two biological states (phenotypes).
* Method to identify classes of genes or proteins that are over-represented in a large set of genes or proteins, and may have an association with disease phenotypes

## References
GSEA. (n.d.) FAQ. https://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/FAQ#Why_does_GSEA_give_me_significant_results_with_gene_set_.28tag.29_permutation.2C_but_not_with_phenotype_permutation.3F

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., ... & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545-15550.