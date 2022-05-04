## Setting up Cert Manager, Keycloak, consul, vault and MySQL

1. Login into master instance and follow below steps:-

2. Create namespaces:-
```
kubectl create namespace keycloak
kubectl create namespace vault
kubectl create namespace custos
```

3. Clone the repository:-
> - Follow:-
```
git clone https://github.com/airavata-courses/scapsulators.git
cd scapsulators
git checkout custos-deployment-development
```

4. Deploy cert-manager:-
```
cd cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.0/cert-manager.yaml
```

![image](https://user-images.githubusercontent.com/16707567/166717889-9cddcf42-e799-4170-8c18-eea3c26fb056.png)

```
kubectl apply -f issuer.yaml
```

![image](https://user-images.githubusercontent.com/16707567/166718659-a0d4d34a-9684-4579-be28-52effa670523.png)

5. Deploy keycloak:-

```
cd ../keycloak/postgres

helm repo add bitnami https://charts.bitnami.com/bitnami

// Create PVs
kubectl apply -f pv.yaml,pv1.yaml,pv2.yaml
```

![image](https://user-images.githubusercontent.com/16707567/166719387-74054a69-acd9-4a41-9227-7ece5f031b67.png)

```
// deploy postgres
helm install keycloak-db-postgresql bitnami/postgresql -f values.yaml -n keycloak --version 10.12.3
```
![image](https://user-images.githubusercontent.com/16707567/166719834-99e361ea-65c2-4f34-a6f7-a0b0de91508d.png)

```
cd ..
kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/crds.yaml
kubectl create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/olm.yaml

git clone https://github.com/keycloak/keycloak-operator
cp operator.yaml keycloak-operator/deploy/
cd keycloak-operator
make cluster/prepare
kubectl apply -f deploy/operator.yaml -n keycloak
cd ..
kubectl apply -f keycloak-db-secret.yaml -n keycloak
kubectl apply -f custos-keycloak.yaml -n keycloak
```
![image](https://user-images.githubusercontent.com/16707567/166721240-cc4bcd98-477a-4775-aa66-8b791aa3ef55.png)

```
// Replace hostname in ingress.yaml
kubectl apply -f ingress.yaml -n keycloak

// get admin password
kubectl get secret credential-custos-keycloak -o yaml -n keycloak
echo "paste_password_base64" | base64 --decode
```

6. Deploy consul

> - Follow these steps on each node:-
```
cd /
sudo mkdir hashicorp
sudo mkdir hashicorp/consul
sudo mkdir hashicorp/consul/data
sudo chmod 777 -R hashicorp
```

> - After that on master:-
```
cd ~/scapsulators/consul
kubectl apply -f pv.yaml,pv1.yaml
kubectl apply -f storage.yaml
helm install consul hashicorp/consul --version 0.31.1 -n vault --values config.yaml
```

![image](https://user-images.githubusercontent.com/16707567/166723597-17a6a843-2bd3-44cb-91b5-9d3577ac072d.png)

7. Deploy vault
```
helm install vault hashicorp/vault --namespace vault -f values.yaml --version 0.10.0

// Change Hostname in ingress.yaml
// Deploy ingress
kubectl apply -f ingress.yaml -n vault
```
Open js-169-114.jetstream-cloud.org and follow instructions to unlease vault

![image](https://user-images.githubusercontent.com/16707567/166726539-0ce6db7e-4815-44ad-8af5-dfac443119c8.png)

![image](https://user-images.githubusercontent.com/16707567/166726678-4a1532b3-7df2-42cc-9841-4182ee7d19be.png)

![image](https://user-images.githubusercontent.com/16707567/166726920-6128a7f9-b5d3-4eb1-8376-429e36bc16c4.png)

Now we can see vault-0 is up:-
![image](https://user-images.githubusercontent.com/16707567/166727131-332c8b25-104c-4aa6-9d3a-06ab6e09533b.png)

8. Deploy MySQL

```
cd ../mysql
kubectl apply -f pv.yaml,pv1.yaml
helm install mysql bitnami/mysql -f values.yaml -n custos --version 8.8.8
```

![image](https://user-images.githubusercontent.com/16707567/166728307-89f73c0d-7028-4c2b-8f3c-19902444a238.png)

