This page provides a brief overview of some Docker-related files in DataSpread-Workbench.

**Docker Compose** is a command-line tool for managing mulitple Docker containers.  Users can create and manage mulitple Docker containers with a single command `docker-compose up` by writing a yml file with these container definitions.

- [Deployment/docker-compose.yml][docker-compose-yml]
    
    This file contains configuration of three containers: **dataspreadbackend**, **dataspreadfrontend**, and **mysql_db**. You can read the file to learn more about these containers.

    Note：
    1. **dataspreadbackend** depends on **mysql_db**. 
    
        **dataspreadfrontend** depends on **dataspreadbackend**.
    2. The port of **dataspreadbackend** is 8081. 
       
       The port of **dataspreadfrontend** is 3002.

    
A **Dockerfile** is a text file that contains all of the commands that a user could use to assemble an image from the command line. The most common way to create images in Docker is via a **Dockerfile**, as Docker can build images automatically by reading the instructions contained in a **Dockerfile**.

- [DataspreadFrontend/Dockerfile][frontend-dockerfile]
    
    The file uses multi-stage builds, specifying `node:14` and `nginx:alpine` as the image sources, and executes a series of commands to build the frontend image.

- [DataspreadBackend/Dockerfile][backend-dockerfile]

    The file uses multi-stage builds, both specifying `ubuntu:20.04` as the image sources, and executes a series of commands to build the backend image.

You can read these two files to learn more information.
    
[docker-compose-yml]:https://github.com/DataSpread-Workbench/Deployment/blob/master/docker-compose.yml
[frontend-dockerfile]:https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/Dockerfile
[backend-dockerfile]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/Dockerfile
