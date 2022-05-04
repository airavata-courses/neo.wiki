## Deploy Custos following below steps:-

1. On local machine/VM, clone https://github.com/apache/airavata-custos.git
```
git clone https://github.com/apache/airavata-custos.git
cd airavata-custos
```

2. Perform below changes on it
> - in the root pom.xml:-
```
<vault.token>CHANGE_TO_VAULT_TOKEN</vault.token>
<vault.scheme>http</vault.scheme>
<vault.host>vault.vault.svc.cluster.local</vault.host>
<vault.port>8200</vault.port>
<vault.uri>http://vault.vault.svc.cluster.local:8200</vault.uri>

<iam.dev.username>admin</iam.dev.username>
<iam.dev.password>CHANGE_TO_KEYCLOAK_PASSWORD</iam.dev.password>

<custos.email.password>rajchauh@iu.edu</custos.email.password>

<spring.datasource.username>root</spring.datasource.username>
<spring.datasource.password>CHANGE_TO_MYSQL_PASSWORD</spring.datasource.password>

<docker.image.prefix>CHANGE_TO_DOCKER_USERNAME</docker.image.prefix>
<docker.image.repo>CHANGE_TO_DOCKER_USERNAME</docker.image.repo>

<host>js-169-114.jetstream-cloud.org</host>
<ssh.privatekey>/home/rajchauh/.ssh/id_rsa</ssh.privatekey>
<ssh.username>rajchauh</ssh.username>
```

> - In ```custos-core-services/utility-services/custos-configuration-service/pom.xml```

```
<skip>false</skip>
```

> - In ```custos-core-services/utility-services/custos-configuration-service/src/main/resources/*-dev-properties```

```
Change iam.server.url=https://{host}:30079/auth/
```

Same in ```custos-core-services/utility-services/custos-configuration-service/src/main/resources/*-staging-properties```

> - Comment from line 225 to 249 in ```custos-integration-services/tenant-management-service-parent/tenant-management-service/src/main/java/org/apache/custos/tenant/management/tasks/TenantActivationTask.java```

3. Login into master instance:-
```
//on home
mkdir custos
mkdir custos/artifacts
chmod 777 -R custos
```

Label all the nodes:-

```
kubect get nodes

// for each node_name
kubectl label nodes node_name custosServiceWorker="enabled"
```

4. Again from local machine, from root of airavata-custos repo:-

```
docker login

mvn clean install -P container

mvn dockerfile:push -P container

mvn antrun:run -P scp-to-remote
```

![image](https://user-images.githubusercontent.com/16707567/166766382-1d7551ca-1c66-4ae0-8b87-53456c7d91c1.png)
