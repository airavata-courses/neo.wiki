# Milestone 1 Deliverables:

1. [README.md](https://github.com/airavata-courses/neo/blob/dev/README.md)

2. [Milestone 1 Release](https://github.com/airavata-courses/neo/tree/dev)

The ```dev``` branch contains the ```docker-compose.yml``` configuration file which will pull, build and run all images from our [neoairavata](https://hub.docker.com/u/neoairavataproject) public repository on Docker Hub.

Our UI service is exposed on port 4200 in the Docker container and maps to port 4200 of localhost.
Hence, UI of our application can be accessed from: ```http://localhost:4200```

3. **Microservices:**
- [UI Service](https://github.com/airavata-courses/neo/tree/feature-UI)
- [Gateway Service](https://github.com/airavata-courses/neo/tree/feature-gateway)
- [Auth Service](https://github.com/airavata-courses/neo/tree/feature-auth-service)
- [Data Processing Service](https://github.com/airavata-courses/neo/tree/feature-data-preparation-siphon)
- [User Service](https://github.com/airavata-courses/neo/tree/feature-user-register-service)
- [Registry Service](https://github.com/airavata-courses/neo/tree/feature-registry-service)
- [Metadata Service](https://github.com/airavata-courses/neo/tree/feature-metadata)
- [Database Service](https://github.com/airavata-courses/neo/tree/feature-database-service)
