## Overview - JMeter Testing for Custos Deployment using Custos Python SDK

#### Testing Strategy
* We performed load testing, stress testing, and failure point detection for the Custos microservices using JMeter.
* In our approach, we have first tried to identify the point of failure for each microservice/management client by increasing the concurrent load on each microservice. We observed that all microservices/endpoints could handle a load of 100 services well. 
* We slowly increased the concurrent thread count in increments of 50 and noted the point where the requests started failing and demonstrated a significant increase in error rate.
* After noting down the maximum concurrent thread count the service could handle, we increased the loop count in JMeter for stress testing. We have stress tested the services with requests ranging from 2500 to 5000 (ramp-up period of 1 second) where we had 100-150 concurrent threads running.


## User Management Client - Find Users by Count
**Tested Functionality:** find_users() by limit

### Failure Point Detection with 300 concurrent threads in JMeter
* The find_users() gRPC servicer in the user management client was able to handle a load of up to 150 concurrent threads with 0% error and 200 concurrent threads with a low error rate of 1.16%.
* However, when we increased the load to 300 concurrent threads, the error rate went up to 82% as the pods started restarting after processing just 30 requests.
* Hence, our failure point for this endpoint is about 300 concurrent requests.

#### Result Table
Pods started restarting after processing just 30 requests when a load of 300 concurrent requests was enforced

![results table 300 requests - failure point](https://user-images.githubusercontent.com/35288428/166871668-e8968a90-63d4-45b2-a542-9e01020120e7.png)

#### Summary Report
300 concurrent requests, ~82% error rate

![300 requests summary report - 82 error](https://user-images.githubusercontent.com/35288428/166871514-1de9844a-df79-486b-a862-3c46ec5de04c.png)

### Stress Testing (1000 requests)
#### Aggregate Graph - Throughput: 15.8/min, Error %: 1.20%
![aggregate graph](https://user-images.githubusercontent.com/35288428/166875247-fee1b56f-6502-4834-bc1c-b5d1d6a062c7.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166875411-854c4485-b347-4a2b-ab58-146f9949e5d1.png)

## User Management Client - Create User
**Tests following functionalities:** Register User, Enable User, Add User to Group, Share Entity with Users

### Failure Point Detection
* The gRPC servicer endpoints corresponding to register_user(), enable_user(), add_user_to_group(), share_entity_with_users() performed well with concurrent request load of 100, 150, and 200, but started failing after 250 requests.
* There was a spike in the error rate from 2% at 200 to 78% at 300.

#### Result Table

![create user results table 300 requests](https://user-images.githubusercontent.com/35288428/166874428-11148ebf-ba1c-4d85-be7a-c598ce9d5f3f.png)

#### Summary Report
Error rate increased from 2% at 200 requests to 78% at 300.

![summary report 300 requests 78 error rate](https://user-images.githubusercontent.com/35288428/166874437-40faeac8-8f2a-4151-bde5-b366db59fbf7.png)

#### Aggregate Graph - Throughput: , Error %: 
![aggregate graph](https://user-images.githubusercontent.com/35288428/166876252-89876986-b2cb-4652-830c-57de28126b1c.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166876295-8e23a340-2b6c-44b7-bd6f-d7398fe592cc.png)

## User Management Client - Update User
**Tested Functionality:** update_user_profile()

### Failure Point Detection

#### Result Table
![update user requests failing after 101](https://user-images.githubusercontent.com/35288428/166876388-dee4f8a5-c5eb-4523-ae7f-c62fffc7b273.png)

#### Summary Report
![userupdate 300 error rate is 70](https://user-images.githubusercontent.com/35288428/166876408-dd5ce6ba-acc5-4e4d-9392-250d8245fd4e.png)

### Stress Testing (x requests)

#### Aggregate Graph - Throughput: , Error %: 
![aggregate graph 500 requests](https://user-images.githubusercontent.com/35288428/166876434-8db70440-2f05-45b9-8034-2a96bdac589b.png)

#### Response Time Graph
![response time graph 500 requests](https://user-images.githubusercontent.com/35288428/166876448-2a54b8de-1531-4a25-bcbe-ebc3e3c2ad19.png)

