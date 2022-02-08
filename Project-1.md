# Milestone 1 Deliverables:

1. [README.md](https://github.com/airavata-courses/neo/blob/dev/README.md)

2. [Milestone 1 Release](https://github.com/airavata-courses/neo/tree/dev)

The ```dev``` branch contains the ```docker-compose.yml``` configuration file which will pull, build and run all images from our [neoairavata](https://hub.docker.com/u/neoairavataproject) public repository on Docker Hub.

Our UI service is exposed on port 4042 in the Docker container and maps to port 4042 of localhost.
Hence, UI of our application can be accessed from: ```http://localhost:4042```

3. **Microservices:**
- [UI Service](https://github.com/airavata-courses/neo/tree/dev-UI)
- [Gateway Service](https://github.com/airavata-courses/neo/tree/dev-gateway)
- [Auth Service](https://github.com/airavata-courses/neo/tree/dev-auth)
- [Data Service](https://github.com/airavata-courses/neo/tree/dev-data-processing)
- [User Service](https://github.com/airavata-courses/neo/tree/dev-user)
- [Registry Service](https://github.com/airavata-courses/neo/tree/dev-registry)
- [Metadata Service](https://github.com/airavata-courses/neo/tree/dev-metadata)
