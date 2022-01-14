# Journal Entry 1 - Account Set Up
## Objective
To set up my repository, personal page info, and get started on journal entries.
Estimated Duration: 1 hour
Actual Duration:

## Procedure
1. Join bcb420-2022 GitHub and initialize Wiki and Journal pages.
2. Install docker.
3. Run a container: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`
4. Open web browser and go to localhost:8787, enter username as 'rstudio' and password as 'changeit'



## Results

## Conclusion and Outlook 

### Notes
Docker terminology:
- Images: blueprints of app, basis of containers (you 'pull' an image)
- Containers: created from Docker images and runs the app (you create a container by using 'docker run')

## References