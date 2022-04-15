**Infrastructure Deployment (Infra-as-code):**

We are creating our infrastructure with a Kubernetes cluster consisting of 1 master and 2 worker nodes on JetStream VMs. We are no longer using Exosphere and have automated the build of our entire infrastructure using OpenStack API, openrc.sh, Terraform and Ansible playbooks. Our Kubernetes cluster configuration has been done using a custom Kubespray configuration. 

**Jenkins CI/CD:** 

We have containerized all our services and used Docker Hub to store our images at https://hub.docker.com/r/neoairavataproject/. We have used Jenkins for creating our CI/CD pipeline. Each microservice has its own Jenkinsfile. Our CI/CD pipeline involves running our test suite, building the Docker images, and utilizing the Kubernetes deployment and service YAML files to deploy our pods and create specified replicas on our production Kubernetes cluster. We have configured Jenkins with webhooks in GitHub. Thus, our pipeline is triggered on every new commit, and based on a successful build, the images are deployed on the Kubernetes cluster on our Jetstream machines. 

For reference, all branches ending with “-milestone3” are currently being configured in Jenkins.  

Visit the below repository readme for details of VM and kubernetes setup:-
[VM and Kubernetes Setup](https://github.com/airavata-courses/neo/blob/feature-kubernetes-cluster-deployment-config/README.md)

![image](https://user-images.githubusercontent.com/35288428/162116302-35d734f6-7ce1-4f12-b576-1037302255af.png)

**Issues:**
* https://github.com/airavata-courses/neo/issues/56 
* https://github.com/airavata-courses/neo/issues/23 
* https://github.com/airavata-courses/neo/issues/19 
* https://github.com/airavata-courses/neo/issues/21 
* https://github.com/airavata-courses/neo/issues/56 
* https://github.com/airavata-courses/neo/issues/66 