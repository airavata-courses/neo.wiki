# Spike Testing

Spike testing measures our system behavior in time of sudden change in traffic. 
Our application was able to cope with change and performed as anticipated with some latency added in response time. 

For our widget service, we raised the thread group to a maximum of 20 threads and kept the load for 60 seconds with these parameters, this resulted in a latency rise for some time and the system was able to go back into the general state without any failures.

Below are the results of our spike testing performed for each microservice.
Below results show that each microservice is spike tolerant and functions as expected when there is a surge of requests.
(Testing performed via Ultimate Thread Group plugin in JMeter)

### History (Registry + DB Service)

![image](https://user-images.githubusercontent.com/35288428/157563164-84641046-0d1f-4cd0-997c-499c32fa5762.png)

![image](https://user-images.githubusercontent.com/35288428/157563172-967e7ae3-c7b8-4199-9c5f-c1e0739ed80e.png)

![image](https://user-images.githubusercontent.com/35288428/157563180-2ec492c3-cea8-4891-b634-0c1792153350.png)

### Landing (UI Service)

![image](https://user-images.githubusercontent.com/35288428/157563223-44a45bf4-c263-44dc-965a-01b8712306fe.png)

![image](https://user-images.githubusercontent.com/35288428/157563237-35d1c430-052b-4b2d-8b41-b337aad7b5b6.png)

![image](https://user-images.githubusercontent.com/35288428/157563245-54462d7c-bd97-4e8c-bd27-9d798f69acec.png)

![image](https://user-images.githubusercontent.com/35288428/157563253-e8e22255-0b30-4e32-8895-f8cb96a5ccec.png)

### Login (Auth + User Service)

![image](https://user-images.githubusercontent.com/35288428/157563292-bac15fb3-e711-4573-88b9-9fd58733e8fb.png)

![image](https://user-images.githubusercontent.com/35288428/157563302-713dc4ff-2702-42b5-9d57-effa31a8ecad.png)

![image](https://user-images.githubusercontent.com/35288428/157563312-413e0a85-529e-48cc-81f1-d5176eefa051.png)

![image](https://user-images.githubusercontent.com/35288428/157563337-188c3d22-ec21-401f-8bfc-67b2f603bb89.png)

### Widget (Data Service)

![image](https://user-images.githubusercontent.com/35288428/157563370-2e9558dd-6fa9-401f-a082-e78bf9b0f931.png)

![image](https://user-images.githubusercontent.com/35288428/157563380-e68024bc-06b1-44d8-9aac-30efeaacdd7a.png)

![image](https://user-images.githubusercontent.com/35288428/157563390-a1b8ae01-5643-43f4-919b-53686068e523.png)

### Metadata (Metadata Service)

![image](https://user-images.githubusercontent.com/35288428/157563414-65d16d61-5d50-400a-9a1a-69b42ada08d1.png)

![image](https://user-images.githubusercontent.com/35288428/157563421-ab6417df-609f-4049-8b45-8eaaa1f60b68.png)

![image](https://user-images.githubusercontent.com/35288428/157563430-f59a4396-c271-4cc5-a1d9-dc38fdd6912f.png)
