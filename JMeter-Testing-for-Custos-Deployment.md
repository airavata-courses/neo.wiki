## Overview - JMeter Testing for Custos Deployment using Custos Python SDK

#### Testing Strategy
* We performed stress testing and load testing on the Custos microservices using JMeter. The purpose of stress testing is to detect the failure point for the Custos services. We keep increasing the number of concurrent user threads till the service fails. 
The purpose of load testing is to inspect the performance of the system when it has been subjected to a significant load of requests over a certain amount of time.
* In our approach, we have first tried to identify the point of failure for each microservice/management client by increasing the concurrent load on each microservice. We observed that all microservices/endpoints could handle a load of 100 concurrent threads well. 
* We slowly increased the concurrent thread count in increments of 50 and noted the point where the requests started failing and demonstrated a significant increase in error rate.
* After noting down the maximum concurrent thread count the service could handle, we increased the loop count in JMeter for stress testing. We have stress tested the services with requests ranging from 2500 to 5000 (ramp-up period of 1 second) where we had 100-150 concurrent threads running.

#### Contents
- [Find Users by Limit](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#user-management-client---find-users-by-count)
- [Create User](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#user-management-client---create-user)
- [Update User](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#user-management-client---update-user)
- [Create Group](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#group-management-client---create-group)
- [Add User to Group](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#group-management-client---add-user-to-group)
- [Create Entity](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#entity-management-client---create-entity)
- [Share Entity with Users](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#sharing-management-client---share-entity-with-users)
- [Share Entity with Groups](https://github.com/airavata-courses/neo/wiki/JMeter-Testing-for-Custos-Deployment#sharing-management-client---share-entity-with-groups)

***
## User Management Client - Find Users by Limit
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

### Stress Testing (5000 requests; 100 threads)
#### Aggregate Graph - Throughput: 6.5/sec, Error %: 0
![aggregate graph](https://user-images.githubusercontent.com/35288428/166880803-9b10a64e-16d7-4787-ab7a-99302c0c9f00.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166880819-efab7d2e-3206-4991-b077-bc54cae25236.png)

***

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

#### Aggregate Graph - Throughput: 15.8/min, Error %: 1.20
![aggregate graph](https://user-images.githubusercontent.com/35288428/166875247-fee1b56f-6502-4834-bc1c-b5d1d6a062c7.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166876295-8e23a340-2b6c-44b7-bd6f-d7398fe592cc.png)

***

## User Management Client - Update User
**Tested Functionality:** update_user_profile()

### Failure Point Detection
With a load of 300 concurrent requests, failures started appearing after processing 100 requests as can be seen below.

#### Result Table
![update user requests failing after 101](https://user-images.githubusercontent.com/35288428/166876388-dee4f8a5-c5eb-4523-ae7f-c62fffc7b273.png)

#### Summary Report
![userupdate 300 error rate is 70](https://user-images.githubusercontent.com/35288428/166876408-dd5ce6ba-acc5-4e4d-9392-250d8245fd4e.png)

### Stress Testing (500 requests; 100 threads)

#### Aggregate Graph - Throughput: 28.8/min, Error %: 0
![aggregate graph 500 requests](https://user-images.githubusercontent.com/35288428/166876434-8db70440-2f05-45b9-8034-2a96bdac589b.png)

#### Response Time Graph
![response time graph 500 requests](https://user-images.githubusercontent.com/35288428/166876448-2a54b8de-1531-4a25-bcbe-ebc3e3c2ad19.png)

***

## Group Management Client - Create Group
**Tested Functionality:** create_group()

### Failure Point Detection
Failure point was seen at a load of 300 concurrent requests, after processing 62 requests successfully.

#### Result Table
![300 request - results table- 68 error rate](https://user-images.githubusercontent.com/35288428/166877002-c7084d99-5394-480e-bd80-40df4b658a8b.png)

#### Summary Report
![summary report 300 request 68 error rate](https://user-images.githubusercontent.com/35288428/166877014-9e971538-2db3-4fad-ab7e-184e529d2960.png)

### Stress Testing (2500 requests; 50 threads)

#### Aggregate Graph - Throughput: 4.0/sec, Error %: 0 
![aggregate graph](https://user-images.githubusercontent.com/35288428/166877041-1adfc14f-0d26-4718-9acf-2798d818e8b7.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166877062-dbd65893-9341-4ed4-a2a2-7fbbc712e0af.png)

***

## Group Management Client - Add User to Group
**Tested Functionality:** add_user_to_group()

### Failure Point Detection
* With 150 concurrent requests, the error rate was around 0.67%.
* With 300 concurrent requests, the error rate was around 6.67%.
* With 1000 concurrent requests, the error rate spike up to ~70%.

#### Result Table
![results table 300 requests 6 67 error rate](https://user-images.githubusercontent.com/35288428/166877193-8376db91-5847-4e27-9baa-f62364a645e3.png)

#### Summary Report

150 requests
![summary report 150 requests 0 67 error rate](https://user-images.githubusercontent.com/35288428/166877272-a89625df-e035-4719-a39b-1fb386073494.png)

300 requests
![summary report 300 requests 6 67 error rate](https://user-images.githubusercontent.com/35288428/166877334-bc99b2fa-e081-489a-937a-899df908ef9c.png)

1000 requests
![summary report 1000 requests 70 error rate](https://user-images.githubusercontent.com/35288428/166877352-d8c98731-d74d-44b6-ace6-020d37fd9034.png)


### Stress Testing (5000 requests; 250 threads)

#### Aggregate Graph - Throughput: 8.4/sec, Error %: 0 
![5000 stress test aggregate graph](https://user-images.githubusercontent.com/35288428/166877429-990ca9fa-488e-4cfb-9131-02f7262bde43.png)

#### Graph Results
![5000 graph results](https://user-images.githubusercontent.com/35288428/166877379-2c417f71-74ce-4285-951a-55725ca09037.png)

***

## Entity Management Client - Create Entity
**Tested Functionality:** create_entity()

### Failure Point Detection
* With 150 concurrent requests, the error rate was around 1.33%.
* With 300 concurrent requests, the error rate spiked up to ~44%.

#### Result Table
![resutls table 300 requests 44 error rate](https://user-images.githubusercontent.com/35288428/166877598-7f940ff5-1aca-4582-a90b-d558fa3e1046.png)

#### Summary Report
150 requests
![150 requests 1 33 error rate](https://user-images.githubusercontent.com/35288428/166877610-a7a8dfee-690a-4dab-a72c-dcb486da94c7.png)

300 requests
![summary report 44 error rate](https://user-images.githubusercontent.com/35288428/166877647-cea8741c-364c-47ed-a2e9-f5d5df8ef165.png)


### Stress Testing (1000 requests; 125 threads)

#### Aggregate Graph - Throughput: 1.6/sec, Error %: 0
![aggregate graph 1000](https://user-images.githubusercontent.com/35288428/166877671-63e15a83-4cd7-4ac1-837c-37ffcf97c80d.png)

#### Response Time Graph
![response time graph 1000](https://user-images.githubusercontent.com/35288428/166877681-e4083718-572e-42d5-af58-9d8ba835baae.png)

***

## Sharing Management Client - Share Entity with Users
**Tested Functionality:** share_entity_with_users()

### Failure Point Detection
With 300 concurrent requests, a breaking point was observed after 72 requests were processed.

#### Result Table
A large batch of requests failed after 72. 
![results table 300 breakpoint](https://user-images.githubusercontent.com/35288428/166878035-489f2f90-e8c5-4761-99f8-2319cc1f1fa8.png)

#### Summary Report
![300 summary report - error rate 61](https://user-images.githubusercontent.com/35288428/166878048-d614b4d1-bca0-4279-aaa3-89a5d1ab7374.png)

### Stress Testing (1000 requests; 50 threads)

#### Aggregate Graph - Throughput: 2.6/sec, Error %: 0
![aggregate graph](https://user-images.githubusercontent.com/35288428/166878059-1b2e8db3-f220-4fce-82c9-686170e0cfa6.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166878076-8ed49b12-7afb-4979-b5f1-263a9bcbac84.png)

***

## Sharing Management Client - Share Entity with Groups
**Tested Functionality:** share_entity_with_groups()

### Failure Point Detection
With a load of 300 concurrent threads, requests started failing after processing 172.

#### Result Table
![300 requests breaking point](https://user-images.githubusercontent.com/35288428/166878351-8e5fbad1-e6f4-4054-bb3d-87db675bd268.png)

#### Summary Report
![300 requests 17 error rate](https://user-images.githubusercontent.com/35288428/166878364-5d0af69a-e94f-42b5-bc0f-2774e2919f63.png)


### Stress Testing (2000 requests; 150 threads)

#### Aggregate Graph - Throughput: 6.0/sec, Error %: 0
![aggregate graph](https://user-images.githubusercontent.com/35288428/166879294-56ba20fb-24e9-4f3f-b18b-7efaf7d355b9.png)

#### Response Time Graph
![response time graph](https://user-images.githubusercontent.com/35288428/166879307-caab7fa8-a3e5-4ad9-b1ca-b2c46aad749a.png)

***

## ABC Client - ABC
**Tested Functionality:** abc()

### Failure Point Detection

#### Result Table

#### Summary Report

### Stress Testing (x requests)

#### Aggregate Graph - Throughput: , Error %: 

#### Response Time Graph



