### Team:
* Nirav Raje (nraje@iu.edu)
* Rajdeep Singh Chauhan (rajchauh@iu.edu)
* Shashank Jain (shasjain@iu.edu)

# Milestone 1 Deliverables:

1. [README.md](https://github.com/airavata-courses/neo/blob/dev/README.md)
   
   This README.md contains all steps and system requirements to install and run this application on any local machine.

   All our microservices are hosted on the [neoairavata](https://hub.docker.com/u/neoairavataproject) Docker hub repository.

   **Note:** Each microservice's Docker image has been built with multi-arch support for ```linux/arm64``` and ```linux/amd64```.
   Based on the user's machine (arm64 or amd64 arch), the appropriate Docker image gets pulled by docker-compose.

2. [Milestone 1 Release Branch](https://github.com/airavata-courses/neo/tree/dev)

   The [dev](https://github.com/airavata-courses/neo/tree/dev) branch contains the ```docker-compose.yml``` configuration file which will pull, build and run all images from our 
   [neoairavata](https://hub.docker.com/u/neoairavataproject) public repository on Docker Hub.

   Our UI service is exposed on port 4200 in the Docker container and maps to port 4200 of localhost.
   Hence, UI of our application can be accessed from: ```http://localhost:4200```

   [Here is the link](https://github.com/airavata-courses/neo/releases/tag/v1) to the actual release for reference.

   In this release, we have created pull requests to merge our work in the ```feature``` set of branches into the corresponding ```dev``` 
   set of branches.

   After the peer-review process is done, we will move forward with merging the same into our ```dev``` set of branches, after making any 
   necessary changes based on the peer-review feedback.

3. **Microservices:**
- [UI Service](https://github.com/airavata-courses/neo/tree/feature-UI)
- [Gateway Service](https://github.com/airavata-courses/neo/tree/feature-gateway)
- [Auth Service](https://github.com/airavata-courses/neo/tree/feature-auth-service)
- [Data Processing Service](https://github.com/airavata-courses/neo/tree/feature-data-preparation-siphon)
- [User Service](https://github.com/airavata-courses/neo/tree/feature-user-register-service)
- [Registry Service](https://github.com/airavata-courses/neo/tree/feature-registry-service)
- [Metadata Service](https://github.com/airavata-courses/neo/tree/feature-metadata)
- [Database Service](https://github.com/airavata-courses/neo/tree/feature-database-service)
