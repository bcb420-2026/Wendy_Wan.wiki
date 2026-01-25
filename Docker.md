## About
This entry details the important terms and methods to set up a Docker container for BCB420. Sections Include:
* [1. Terms](#1-terms)
* [2. Links](#2-links)
* [3. How to setup](#3-how-to-setup)

## 1. Terms
**Container** - Instance of an image.

**Image** -  Container blueprint.

**Volumes** - Mechanisms to store results from a container. 
* Use the <code>-v</code> parameter to specify the exact path of the directory you want to map to your container.

**Port forwarding** - Open communication by mapping a port in the container to the host.

###  Dockerfile
set of commands to create the image.  

Commands include:
* FROM - which operating system to start from. What is your base.
* RUN - execute a given command
* COPY - copy local files into the new container
* CMD - to specify default parameters for the container
* ENTRYPOINT - specify scripts to be run at image creation

## 2. Links

[Docker Hub](https://hub.docker.com/) - Repo of Docker images

### Instances

[Rocker](https://rocker-project.org/) - Docker instance configured to run R and Rstudio and various other flavours.  
[Bioc](https://www.bioconductor.org/help/docker/) - docker instance configured to run R and contain different sets of commonly used Bioconductor packages.

## 3. How to setup

1. Pull bcb420 docker image:

&emsp;&emsp;`docker pull risserlin/bcb420-base-image:winter2026`

2. Run the docker container:

&emsp;&emsp;`docker run -e PASSWORD=changeit  -v ${pwd}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026`

&emsp;&emsp;_note: changed <code>"$(pwd)"</code> to <code>${pwd}</code> for Windows OS_

3. Access [http://localhost:8787/](http://localhost:8787/) through the browser and sign into the R Studio server