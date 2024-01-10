1. Downloaded [Docker](https://www.docker.com/products/docker-desktop/) on my Mac 
2. Went to the [BCB420 Docker Image site](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image)
3. Identified the tag required to pull the bcb420-base-image 

``docker pull risserlin/bcb420-base-image:winter2024-arm64``

4. Changed directory in terminal so I can run the container in the appropriate location
5. Ran the following command to run the container 

``docker run -e PASSWORD=**(replace with password)** -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64`` 

6. Went to my chosen web browser(i.e safari) and ran http://localhost:8787/
7. Entered rstudio as the username and entered the password mentioned in point 5