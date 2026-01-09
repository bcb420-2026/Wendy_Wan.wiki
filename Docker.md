# Docker!

## Terms
Container - Instance of an image.  
Image -  Container blueprint.  
Volumes - Mechanisms to store results from a container.  
Port forwarding - Open communication by mapping a port in the container to the host.  

### Dockerfile
set of commands to create the image.  

Commands include:
* FROM - which operatiing system to start from. What is your base.
* RUN - execute a given command
* COPY - copy local files into the new container
* CMD - to specify default parameters for the container
* ENTRYPOINT - specify scripts to be run at image creation

## Links

[Docker Hub](https://hub.docker.com/) - Repo of Docker images

### Instances

[Rocker](https://rocker-project.org/) - Docker instance configured to run R and Rstudio and various other flavours.  
[Bioc](https://www.bioconductor.org/help/docker/) - docker instance configured to run R and contain different sets of commonly used Bioconductor packages.

# How to setup

Pull bcb420 docker image:  
`docker pull risserlin/bcb420-base-image:winter2026`  

Run the docker container:  
`docker run -e PASSWORD=changeit  -v ${pwd}":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026`

_note: changed `"$(pwd)"` to `${pwd}`_