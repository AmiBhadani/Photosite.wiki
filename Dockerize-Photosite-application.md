## Dockerize Photosite application
* Once the Docker is installed and running successfully in your machine, Create a docker file.
* A Dockerfile is a way to describe a docker image that contains all the commands that you would need to install the programs and libraries.
* Dockerfile starts with a basic image, in this case, we're using ruby:3.0.0-alpine and write the code to install all dependencies of the application to run successfully.
* Build docker image-> After creating docker file build docker image using command docker build -t photosite-app .
* Run docker image and give name to docker container usind command : docker run -it -p 3000:3000 - -name photosite-container photosite-app
* Push this container to docker hub
    * Create an account on docker hub.
    * Make repository in docker hub(here my repository name is photosite)
    * Log in to docker using docker login
    * Now push docker container to docker hub repository using command : docker push abhadani/photosite
* After successfully pushed to docker container, image will be publicly available under your repository.
* Users can pull the Photosite rail applications image to their computer and can run that application.