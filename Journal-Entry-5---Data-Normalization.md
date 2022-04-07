# Journal Entry 5 - Data Normalization

## Assignment #1

Objective: Normalize raw data to account for technical variation, and to prevent direct comparison of the multiple samples.

Estimated Duration: 1 hour

Actual Duration: 3 hours

## Procedure
1. Choose a normalization technique.
2. Create plots before normalization.
3. Normalize.
4. Create plots after normalization.
5. Create final result dataset.

## Results
* I chose TMM as the normalization technique based on the assumptions from Evans et al., 2018's paper on normalization methods. I found it difficult to understand the terminology but based on the lectures, it seems like TMM and RLE would both be admissible techniques that are good for RNA-seq data.
* The actual normalizing was very quick with the help of the edgeR package. However, calculating Poisson Distances when creating my MDS plot took a little longer than expected (around a minute?). I will also need to read up on why exactly Poisson Distances takes the un-normalized data, as well as why my MDS plot did not show clear clustering by sample groups.

## Conclusions and Outlook
* My report is found at: https://github.com/bcb420-2022/Casey_Hon/blob/main/A1_CaseyHon.html

## Notes
* Aim of normalization: to remove systematic technical effects that occur in the data to ensure that technical bias has minimal impact on the results 

## References
[[Robinson, M. D., Oshlack, A. A scaling normalization method for differential expression analysis of RNA-seq data (2010). Genome Biology 11:R25]]