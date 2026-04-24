# Manual Scheduling (Labels and Selectors)


# Taints and Tolerations


# Node Affinity


#### Show Pod Labels
```
kubectl get pods nginx-pod --show-labels
```

#### Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)

```
kubectl run nginx --image=nginx --dry-run=client -o yaml
```

#### Create a deployment

```
kubectl create deployment --image=nginx nginx
```

Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)

```
kubectl create deployment deployment-name --image=nginx nginx --dry-run=client -o yaml
```

#### Generate Deployment YAML file (-o yaml). Don’t create it(–dry-run) and save it to a file.


```
kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml
```

#### Make necessary changes to the file (for example, adding more replicas) and then create the deployment.

```
kubectl create -f nginx-deployment.yaml
```


OR

In k8s version 1.19+, we can specify the --replicas option to create a deployment with 4 replicas.

kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml

#### Delete and Replace a Pod 
kubectl replace --force -f nginx.yaml

#### Labels and Selectors
 kubectl get pods --selector env=dev
 k get all --selector env=prod,bu=finance,tier=frontend

 #### Change image in a Deployment
 ```
kubectl set image deploy/nginx-deploy nginx=nginx:1.9.1
 ```

 #### Rollout History for deployment 
 ```
kubectl rollout history deploy/nginx-deploy
 ```
 #### Rollout Undo
 ```
kubectl rollout undo deploy/nginx-deploy

 ```
#### Taint and Toleration
Nodes are Tainted, Pods are Tolerated

```
kubectl taint nodes node-name key=value:taint-effect

kubectl taint nodes node01 spray=mortein:NoSchedule

```
#### Untaint a Node
```

kubectl taint nodes node01 spray=mortein:NoSchedule-
```
#### Taint effect
- NoSchedule
- PreferNoSchedule
- NoExecute

#### Node selector

```
# Label Node
kubectl label nodes node-name label-key=label-value

kubectl label nodes node-1 size=Large

```
#### Delete Label on a Node
```
kubectl label nodes node-1 size-
```

#### Node Affinity
Ensures Pods a hosted on a particular node
```

```
# Node name vs Node Selector vs Affinity
- nodeName: bypasses the scheduler and assigns a pod to a node
- nodeselector: assigns pods to nodes that matches certain labels
- nodeAffinity: extends nodeSelector i.e can indicate if a rule is soft or preferred.

