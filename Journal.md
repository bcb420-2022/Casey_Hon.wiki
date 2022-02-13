# Journal Entry 1 - Account Set Up
## Objective
To set up my repository, personal page info, and get started on journal entries.

Estimated Duration: 1 hour

Actual Duration: 1 hour

## Procedure
1. Join bcb420-2022 GitHub and initialize Wiki and Journal pages.
2. Install docker.
3. Run a container: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`
4. Open web browser and go to localhost:8787 and entered credentials.

## Results
- In Docker Desktop, I could see the container running in the Containers/Apps tab, and the bcb420-base-image in the Images tab to confirm these were working properly.

## Conclusion and Outlook 
This quick set up helped me get a overview of what Docker's purpose is and a basic workflow. I have definitely run into similar issues as the one outlined in the video, especially when I am in the middle of more than one project that may depend on a variety of different packages, or when using packages that are being updated in real time. I'm excited to see how to incorporate Docker into my future projects.

### Notes
Docker terminology:
- Images: blueprints of app, basis of containers (you 'pull' an image)
- Containers: created from Docker images and runs the app (you create a container by using 'docker run')

***
# Journal Entry 2 - Plagiarism and academic integrity
## Objective
To understand how to avoid plagiarizing and strategies to maintain academic integrity.

Estimated Duration: 0.5 hours

Actual Duration: 0.5 hour

## Procedure
1. Put a model for a reference of:

a) a procedure in the methods section of a journal article, as you would cite it in a technical report;

b) a piece of code you found in a StackOverflow article, as you would put it as a comment into computer code;

c) some contents from a classmate’s journal that you incorporate into your own journal.

## Results
a) According to [Lötscher et al., 2022](https://pubmed.ncbi.nlm.nih.gov/35051368/)

b) # Code inspired by [StackOverflow post](https://stackoverflow.com/questions/67222675/data-must-be-2-dimensional-e-g-data-frame-or-matrix-rshiny): 'data' must be 2-dimensional (e.g. data frame or matrix) RShiny answered by chemdork123.

c) Based on Casey Hon's Journal Entry 5. 

## References
* Lötscher, J., Martí i Líndez, A.-A., Kirchhammer, N., Cribioli, E., Giordano, G., Trefny, M. P., Lenz, M., Rothschild, S. I., Strati, P., Künzli, M., Lotter, C., Schenk, S. H., Dehio, P., Löliger, J., Litzler, L., Schreiner, D., Koch, V., Page, N., Lee, D., … Hess, C. (2022). Magnesium sensing via LFA-1 regulates CD8+ T&nbsp;cell effector function. Cell. https://doi.org/10.1016/j.cell.2021.12.039 
* chemdork123. 'data' must be 2-dimensional (e.g. data frame or matrix) RShiny. StackOverflow. https://stackoverflow.com/questions/67222675/data-must-be-2-dimensional-e-g-data-frame-or-matrix-rshiny

***
# Journal Entry 3 - Selecting an Expression Dataset
## Objective
To find an interesting expression dataset for use in Assignment 1.

Estimated Duration: 0.5 hours


Actual Duration: 0.75 hours

## Procedure
1. Used GEO DataSet Browser to identify dataset of interest.
2. Initialized RNotebook for Assignment.

## Results
Dataset of interest: [A leukemia-protective germline variant mediates chromatin module formation via transcription factor nucleation](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE162387)
* Had a hard time identifying one that fit into the Assignment requirements without properly understanding how to read the GEO Accession pages and identifying the number of biological replicates, etc.

Link to RNotebook: [https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd](https://github.com/bcb420-2022/Casey_Hon/blob/main/a1_casey.Rmd)

***
# Template Journal
## Objective
xxxxx
Estimated Duration:
Actual Duration:

## Procedure
1.

## Results


## Conclusions and Outlook

## Notes/References