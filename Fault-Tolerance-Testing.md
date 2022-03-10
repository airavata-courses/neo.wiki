# Fault Tolerance Testing

We performed fault tolerance testing with a replica count of 3 for the data microservice – our heaviest microservice.
We manually deleted 1 pod while testing for 100 user threads via JMeter to evaluate the performance when 1 pod is down. 

As expected, our throughput remained the same (20.4/min) even after deleting 1 pod as Kubernetes respawned a new pod to maintain the total number of replicas specified in the deployment YAML. 

The service experienced an error of 4% as the response time of this service is high (8-10 seconds under normal conditions). Hence when a pod was deleted, the services in it’s queue were rejected, resulting in error.

Below is the demonstration of our fault tolerance testing.
Deleting 1 pod manually:

![image](https://user-images.githubusercontent.com/35288428/157563576-7c9bd406-2e74-4e5d-afe5-54328e92c54f.png)

After deletion, new replica of pod is created by K8s:

![image](https://user-images.githubusercontent.com/35288428/157563611-3e3f20d2-9300-4770-9d1a-0df010f79eb8.png)

Aggregate graph results after deletion of pod:

![image](https://user-images.githubusercontent.com/35288428/157563617-07a2b5a4-5d64-479b-a94b-6fe200c43137.png)

Throughput impact due to deletion remained negligible, however the error rate went up to 4% due to the pod restarting.

![image](https://user-images.githubusercontent.com/35288428/157563678-308b9fed-c647-40d4-9f36-bd3631b56560.png)

Response time after deleting 1 pod during execution of requests

![image](https://user-images.githubusercontent.com/35288428/157563726-25bc0203-6693-462b-88e2-810836bf8b0e.png)
