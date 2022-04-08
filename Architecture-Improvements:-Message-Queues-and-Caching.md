**Fault-tolerance:** Our entire microservice architecture is running on a custom Kubernetes cluster with 1 master and 2 worker nodes and 3 replicas of each container, ensuring a fault-tolerant architecture. This has been deployed on Jetstream machines via OpenStack API, Terraform and Ansible. (Please see the [CI/CD](https://github.com/airavata-courses/neo/wiki/CI-CD) page for more details) 

**Message queues:** Our data-processing service is our heaviest service. We have used RabbitMQ as a message queue broker between our gateway and data-processing service for asynchronous communication. The gateway publishes requests to the RabbitMQ broker which are then consumed by the data-processing service. After data-processing completes processing the request, it publishes the results to the Redis service. Only after publishing the results to Redis, the consumer will send a “consumer acknowledgement” to RabbitMQ after which RabbitMQ can safely delete the request from the queue. 

We have configured the queues to be durable and messages to be persistent. Hence, if the consumer (data service) or RabbitMQ instance go down before the request is completely processed, the requests will still persist in the queue. 

**Caching:** We have added a Redis service “redis-service” which interacts with a Redis database instance “redis-neo”. After data-service completes processing a request, it publishes the output to the Redis service which then updates the Redis database. A request ID is being used as the key in Redis. Thus, when a request for NEXRAD or NASA data is made, Redis is queried. If there is a miss, the request is published to the RabbitMQ message queue for processing. The request ID is based on the input query parameters such as the station, date, property, time, etc. Thus, the same request, even from different users, would benefit from a faster response time due to caching. 

**Polling:** The client (FE) will poll for the data in Redis DB based on the request ID. Thus, the dependency of the frontend waiting for the response from our time-intensive data-processing service has been eliminated. Explicit polling for the processed data reduces the duration of the TCP handshake and request-response cycle between frontend and backend. 

**Updated Architecture:**

![Neo System Architecture - Milestone 3 drawio (2)](https://user-images.githubusercontent.com/35288428/162354864-9fe61268-78b2-4b7b-a24e-248ca28bed04.png)

**Issues:**
* https://github.com/airavata-courses/neo/issues/55 
* https://github.com/airavata-courses/neo/issues/54 