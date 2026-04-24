# Deployment Lifecycle
A Deployment creates a Replicaset, which in turns creates the neccessary pods.

#### Create
```
kubectl create -f deployment-definition.yaml
```
#### Get
```
kubectl get deplyments
```
#### Update
```
kubectl apply -f depoyment-definition.yaml

kubectl set image deployment/my-deployment nginx=nginx:1.9.1
```
#### Status
```
kubectl rollout status deployment my-deployment

kubectl rollout history deployment my-deployment
```
#### Rollback
```
kubectl rollout undo deployment/my-deployment
```

##### Environment and Commands

# ConfigMap
```
kubectl create configmap config-name --from-literal=key=value
```
```
kubectl create configmap app-config --from-file=app_config.properties
```

#### Declarative Approach
```
kubectl create -f config-map.yaml
```

# Secrets
```
kubectl create secret generic <name of secret> --from-file=hello.txt 
kubectl create secret generic <name of secret> --from-literal=key1=value1 
```
#### Declarative format
The data must be encoded beore running "kubectl apply"
```
# Encode Secret in base64 format
echo -n 'pa55w0rd' | base64
```

```
# Decode Secret from base64
echo -n 'pa55w0rd' | base64 --decode
```
## HPA
```
kubectl autoscale deployment my-app --cpu-percent=50 --min=1 --max=10
kubectl get hpa
```
