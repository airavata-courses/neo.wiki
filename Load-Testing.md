# Load Testing for each Microservice

Load testing of our system is being done to evaluate the performance of our system under real-life load conditions and to test the limits of our system.

We have implemented load testing for all our microservices via each exposed API route of our application.

These API routes are as follows:

1.	History Route (Registry and DB Service)
2.	Landing Route (Frontend Service)
3.	Login Route (Auth Service)
4.	Metadata Route (Metadata Service)
5.	Widget Route (Data Service)

For each microservice, we primarily observe the “Aggregate Graph” and “Response Time Graph” results to understand throughput and error rates of our load testing.
This is analyzed after incrementally increasing replica count to 1, 3 and 5 instances per service in each service’s Kubernetes deployment configuration.

As needed for each service, we have included additional graphs to analyze the performance.

### History (Registry + DB Service)

#### Replica Count 1

![image](https://user-images.githubusercontent.com/35288428/157560209-06e7e2c4-615a-4c77-846d-55926a5a3fc0.png)<br>

250,000 requests with 0% error rate and low response time<br>
![image](https://user-images.githubusercontent.com/35288428/157560249-ed736fd1-3f85-49f1-ab50-280c80430948.png)<br>
![image](https://user-images.githubusercontent.com/35288428/157560258-faa4adb0-bb2b-4f0b-b3d5-1bc162ac0506.png)<br>

#### Replica Count 3
![image](https://user-images.githubusercontent.com/35288428/157560279-df4726b1-cc18-4fb5-968f-343ce21aa22f.png)<br>

Load: 50,000 samples (2500 users with a loop count of 200)<br>
Throughput increased to 501.7/sec with a low error rate of 0.04<br>
![image](https://user-images.githubusercontent.com/35288428/157560321-3580893c-f31a-4b8e-b46c-a8218dd1332b.png)
![image](https://user-images.githubusercontent.com/35288428/157560336-a12f48aa-414c-43cd-9268-4dabf209b8a8.png)
![image](https://user-images.githubusercontent.com/35288428/157560347-6cdd199d-67cf-4302-87c5-f95fd3a6e665.png)

#### Replica Count 5
![image](https://user-images.githubusercontent.com/35288428/157560375-82a03cb3-f4f8-40bc-812a-fd31bb7cdda7.png)<br>

Load balanced among 3 instances of each service as seen below.<br>
![image](https://user-images.githubusercontent.com/35288428/157560429-2518fe45-429c-4372-9488-06f54d8a216a.png)<br>
![image](https://user-images.githubusercontent.com/35288428/157560493-06c274bf-a975-4120-8028-a5c37f9fb697.png)
![image](https://user-images.githubusercontent.com/35288428/157560504-567afd04-ffb7-44b8-a5f4-11a8c02f5808.png)

### Landing (UI) Service
#### Replica Count 1
![image](https://user-images.githubusercontent.com/35288428/157560541-0401e9f8-68de-497f-9745-6a99fbc864d4.png)
![image](https://user-images.githubusercontent.com/35288428/157560550-6885a392-da75-4151-8d4a-bff496c8aa3e.png)

#### Replica Count 3
![image](https://user-images.githubusercontent.com/35288428/157560588-506e5f43-ff79-467d-9201-108e2e42477a.png)
![image](https://user-images.githubusercontent.com/35288428/157560601-c12e47df-882e-41df-885b-7c35cd507142.png)

#### Replica Count 5
![image](https://user-images.githubusercontent.com/35288428/157560636-3233e0fc-e16a-4f30-8f68-ce8f5dba9970.png)
![image](https://user-images.githubusercontent.com/35288428/157560643-f029d5b6-7859-499d-b421-511cc23d5a89.png)

### Login (Auth + User Service)
#### Replica Count 1
![image](https://user-images.githubusercontent.com/35288428/157560841-0b527f81-dbec-4249-b39f-d04bddbcf8d9.png)
![image](https://user-images.githubusercontent.com/35288428/157560849-384ca5fe-6963-4c6a-a791-927e62b9f24e.png)


#### Replica Count 3
![image](https://user-images.githubusercontent.com/35288428/157560855-0bdb919c-8c2b-472b-825e-e175ed1d7b0b.png)
![image](https://user-images.githubusercontent.com/35288428/157560859-fda2446d-79f2-4840-87d6-5894001b50e2.png)


#### Replica Count 5
![image](https://user-images.githubusercontent.com/35288428/157560870-3bde64ec-0c83-4cb4-ac6e-1909676cd511.png)
![image](https://user-images.githubusercontent.com/35288428/157560875-0d995aab-26eb-42d1-9c8a-38625ea09388.png)


### Metadata (Metadata Service)
#### Replica Count 1
![image](https://user-images.githubusercontent.com/35288428/157560895-e5fe01c5-3ccf-4b50-9ed3-c6500f66bd54.png)
![image](https://user-images.githubusercontent.com/35288428/157560905-ccb9a860-5e64-4022-9d65-4a4aa52c454e.png)


#### Replica Count 3
![image](https://user-images.githubusercontent.com/35288428/157560920-737e23d2-5b4f-468d-b1ef-0f597b987f3a.png)
![image](https://user-images.githubusercontent.com/35288428/157560928-29faf962-fcdd-4667-9958-9be387687ae0.png)


#### Replica Count 5
![image](https://user-images.githubusercontent.com/35288428/157560943-ddd29f5c-abde-4946-9ea9-7909f2199cca.png)
![image](https://user-images.githubusercontent.com/35288428/157560952-75b37052-ace6-4f8e-a854-77a263456d89.png)



### Widget (Data Service)
#### Replica Count 1
Tested our data service with replica count 1 and a load of 50 users requesting the graph.
With 1 instance, we observed that the data service eventually (after 28 requests in this case). This occurs because the data service maxes out the RAM allocated to its pod (5000Mi in our case) and restarts, resulting in the rejection of subsequent requests to this pod.

![image](https://user-images.githubusercontent.com/35288428/157561078-a21029e0-ab79-400d-808a-64848590446c.png)<br>

Response time dropped as a result of pod restarting.

![image](https://user-images.githubusercontent.com/35288428/157561140-7a537a71-352e-4f77-82da-729851cb327a.png)<br>
![image](https://user-images.githubusercontent.com/35288428/157561146-7b4fc065-85e4-41a5-ac58-fa2ffae4b4fa.png)<br>


#### Replica Count 3
Increasing the replicas to 3 helped improve the throughput from 15.4/min to 20.2/min and decreased the error rate significantly from 44% to 6%. This is because 1 pod restarting does not make the service unavailable.<br>

![image](https://user-images.githubusercontent.com/35288428/157561171-b0fd4a7e-e887-4b6b-a422-0874f6418876.png)<br>
Response time remained approximately the same throughout execution.<br>
![image](https://user-images.githubusercontent.com/35288428/157561182-1f7363ca-6e58-4c6d-bfbd-7f7efa568c90.png)<br>



#### Replica Count 5
![image](https://user-images.githubusercontent.com/35288428/157561191-fc157d34-6bc9-4ea4-8287-cd683e76f79d.png)<br>
![image](https://user-images.githubusercontent.com/35288428/157561199-4f3825cb-9433-412b-bdd8-64506e4978e2.png)<br>
![image](https://user-images.githubusercontent.com/35288428/157561206-c319fcb1-5a25-4345-a623-507348f03c72.png)<br>








