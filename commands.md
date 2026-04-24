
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
#### Taint effect
- NoSchedule
- PreferNoSchedule
- NoExecute

#### Node selector

```
kubectl label nodes node-name label-key=label-value

kubectl label nodes node-1 size=Large

```

#### Node Affinity
Ensures Pods a hosted on a particular node
```

```

