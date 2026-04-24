# 🧠 CKA (Certified Kubernetes Administrator) – Complete Topic & Command List
## 1️⃣ Cluster Architecture, Installation & Configuration (≈25%)
### Core Topics

- Kubernetes architecture

  - Control Plane: kube-apiserver, etcd, controller-manager, scheduler

  - Worker Node: kubelet, kube-proxy, container runtime

- Installing a cluster with kubeadm

- Upgrading Kubernetes clusters

- Managing etcd (backup & restore)

- Cluster certificates & authentication

- Node roles & labels

#### Must-Know Commands
```
kubeadm init
kubeadm join
kubeadm upgrade plan
kubeadm upgrade apply

kubectl get nodes
kubectl describe node <node>
kubectl label node <node> key=value
kubectl taint nodes <node> key=value:NoSchedule

etcdctl snapshot save backup.db
etcdctl snapshot restore backup.db
```

## 2️⃣ Workloads & Scheduling (≈15%)
### Core Topics

- Pods

- ReplicaSets

- Deployments

- StatefulSets

- DaemonSets

- Jobs & CronJobs

- Labels & selectors

- Node selectors

- Node affinity / anti-affinity

- Taints & tolerations

- Resource requests & limits

- Pod priority & preemption

### Must-Know Commands
```
kubectl run nginx --image=nginx
kubectl get pods
kubectl describe pod <pod>
kubectl delete pod <pod>

kubectl create deployment nginx --image=nginx
kubectl scale deployment nginx --replicas=3
kubectl rollout status deployment nginx
kubectl rollout undo deployment nginx

kubectl get ds
kubectl get statefulsets
kubectl get jobs
kubectl get cronjobs
```

## 3️⃣ Services & Networking (≈20%)
### Core Topics

- Service types:

  - ClusterIP

  - NodePort

  - LoadBalancer

- DNS in Kubernetes

- CoreDNS

- Network Policies

- Pod-to-Pod communication

- Ingress & Ingress Controllers

- CNI basics (Calico, Flannel, etc.)

#### Must-Know Commands

```
kubectl expose pod nginx --type=ClusterIP --port=80
kubectl get svc
kubectl describe svc <service>

kubectl get endpoints
kubectl get ingress
kubectl describe ingress <ingress>

kubectl get networkpolicy
kubectl apply -f network-policy.yaml
```

## 4️⃣ Storage (≈10%)
### Core Topics

- Volumes

- PersistentVolumes (PV)

- PersistentVolumeClaims (PVC)

- StorageClasses

- Dynamic provisioning

- Access modes:

  - ReadWriteOnce

  - ReadOnlyMany

  - ReadWriteMany

#### Must-Know Commands

```
kubectl get pv
kubectl get pvc
kubectl describe pv <pv>
kubectl describe pvc <pvc>

kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
kubectl get storageclass
```

## 5️⃣ Troubleshooting (≈30%) ⭐ MOST IMPORTANT
### Core Topics

- Pod crashes (CrashLoopBackOff)

- Image pull errors

- Node NotReady

- Failed scheduling

- Network issues

- Service not reachable

- Control plane failures

- Logs & events

- Debugging containers

### Must-Know Commands (CRITICAL)

```
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> -c <container>

kubectl exec -it <pod> -- /bin/sh
kubectl get events --sort-by=.metadata.creationTimestamp

kubectl get nodes
kubectl describe node <node>

kubectl get componentstatuses
kubectl get cs
```

## 6️⃣ Security (≈20%)
### Core Topics

- RBAC:

  - Roles

  - ClusterRoles

  - RoleBindings

  - ClusterRoleBindings

- Service Accounts

- Secrets

- ConfigMaps

- SecurityContext

- PodSecurityStandards

- API access control

#### Must-Know Commands

```
kubectl get sa
kubectl create sa my-sa

kubectl get roles
kubectl get rolebindings
kubectl get clusterroles
kubectl get clusterrolebindings

kubectl create secret generic my-secret --from-literal=key=value
kubectl get secrets
kubectl describe secret my-secret

kubectl create configmap my-config --from-literal=key=value
kubectl get configmaps
```


## 7️⃣ YAML & Imperative Skills (EXAM ESSENTIAL)
#### You MUST be fast at:

- Writing Pod, Deployment, Service YAML

- Editing live resources

- Switching namespaces

- Using --dry-run to generate YAML

#### Must-Know Commands
```
kubectl apply -f file.yaml
kubectl delete -f file.yaml
kubectl edit deployment nginx

kubectl create deployment nginx --image=nginx \
  --dry-run=client -o yaml > deploy.yaml

kubectl config get-contexts
kubectl config use-context <context>
kubectl get pods -n kube-system
```

## 8️⃣ Time-Saving Exam Tips (VERY IMPORTANT)

#### Memorize these:

```
alias k=kubectl
export do="--dry-run=client -o yaml"
k get po
k get svc
k describe po

##
k create ns dev $do

```

