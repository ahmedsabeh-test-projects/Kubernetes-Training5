# Configuring a MySQL Pod using ConfigMap and Secret

## Overview
This project demonstrates how to deploy a MySQL Pod in Kubernetes using ConfigMaps and Secrets to manage environment variables securely. The deployment includes a namespace, resource quotas, a ConfigMap for database configuration, and a Secret for storing passwords.

## Prerequisites
- A running Kubernetes cluster
- `kubectl` CLI installed and configured
- Basic knowledge of Kubernetes objects

## Steps to Deploy MySQL

### 1. Create a Namespace
```sh
kubectl create namespace ivolve
```
Verify the namespace:
```sh
kubectl get namespaces
```

### 2. Apply Resource Quota
Create a file `resource-quota.yaml`:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mysql-quota
  namespace: ivolve
spec:
  hard:
    cpu: "2"
    memory: "4Gi"
    pods: "5"
```
Apply the resource quota:
```sh
kubectl apply -f resource-quota.yaml
```
Verify:
```sh
kubectl get resourcequota -n ivolve
```

### 3. Create a ConfigMap for MySQL Database and User
Create a file `mysql-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-config
  namespace: ivolve
data:
  MYSQL_DATABASE: "mydatabase"
  MYSQL_USER: "myuser"
```
Apply the ConfigMap:
```sh
kubectl apply -f mysql-configmap.yaml
```
Verify:
```sh
kubectl get configmap -n ivolve
kubectl describe configmap mysql-config -n ivolve
```

### 4. Create a Secret for MySQL Root and User Passwords
Create a file `mysql-secret.yaml`:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: ivolve
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: bXlwYXNzd29yZA==  # Base64 encoded value of "mypassword"
  MYSQL_PASSWORD: bXlwYXNzd29yZA==  # Base64 encoded value of "mypassword"
```
Apply the Secret:
```sh
kubectl apply -f mysql-secret.yaml
```
Verify:
```sh
kubectl get secret -n ivolve
kubectl describe secret mysql-secret -n ivolve
```

### 5. Deploy MySQL with ConfigMap and Secret
Create a file `mysql-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  namespace: ivolve
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:5.7
          resources:
            requests:
              cpu: "0.5"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
          envFrom:
            - configMapRef:
                name: mysql-config
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_ROOT_PASSWORD
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_PASSWORD
          ports:
            - containerPort: 3306
```
Apply the deployment:
```sh
kubectl apply -f mysql-deployment.yaml
```
Verify:
```sh
kubectl get pods -n ivolve
kubectl describe pod -n ivolve
```

### 6. Exec into the MySQL Pod and Verify Configuration
Find the running MySQL Pod:
```sh
kubectl get pods -n ivolve
```
Exec into the pod:
```sh
kubectl exec -it <MYSQL_POD_NAME> -n ivolve -- bash
```
Login to MySQL:
```sh
mysql -u myuser -p
```
(Enter the password: `mypassword`)

Verify database:
```sql
SHOW DATABASES;
SELECT USER FROM mysql.user;
```
Exit:
```sql
EXIT;
```
```sh
exit
```

## Cleanup
To delete all created resources:
```sh
kubectl delete namespace ivolve
```

## Conclusion
This setup demonstrates how to securely configure a MySQL database in Kubernetes using ConfigMaps and Secrets. It ensures environment variables are managed efficiently and securely.

---

