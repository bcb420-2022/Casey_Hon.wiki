# Journal Entry 1 - Account Set Up
## Objective
To set up my repository, personal page info, and get started on journal entries.
Estimated Duration: 1 hour
Actual Duration:

## Procedure
1. Join bcb420-2022 GitHub and initialize Wiki and Journal pages.
2. Install docker.
3. Run a container: `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`

3. Clone the repository by running git inside container with this command: `docker run --name repo alpi
ne/git clone https://github.com/docker/getting-started.git`
4. Build Docker image with this command: `docker build
 -t docker101tutorial`
5. Run a container: `run -d -p 80:80 --name docker-tutoria
l docker101tutorial`
6. Save Docker image to enable future users to be able to run the image in any destination machine.

## Results

## Conclusion and Outlook 

### Notes
Docker terminology:
- Images: blueprints of app, basis of containers (you 'pull' an image)
- Containers: created from Docker images and runs the app (you create a container by using 'docker run')

## References