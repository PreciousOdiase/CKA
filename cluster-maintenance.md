# Upgrading a cluster
#### Pod eviction timeout
This is time the master node waits for a pod to comeup before considering the node as dead and rescheduling it.
```
kubectl drain node1
# Note nodes are marked as unSchedulable when drain command is used

```
During a drain;
- Pods are evicted from the node and if they are created by a replicaset they are created on a new node.
- The node remains unSchedulabe after maintenance or updates when the **drain** commands is used
 
- To mark the node as Schedulable, use:

```
kubectl uncordon node1
```
- The rescheduled pods to not return back to the previous node after uncordon

#### To manually mark a node as unSchedulable us cordon
```
kubectl cordon node2
```
# Kubeadm
Upgrade a Cluster
- Kubernetes supports 3 previous relases from the most recent
- Other K8s components version cannot be grater than the apiserver version
- kubectl version can be one version greater or less than the apiserver version.

### Note:
After upgrading Master node component with kubeadm, the kubelet on the worker node can only be upgraded manually.
```
kubeadm upgrade plan


```
1. First upgrade kubeadm tool
```
apt-get upgrade -y kubeadm=1.12.0-00
```
2. Next, upgrade master node components
```
kubeadm upgrade apply v1.13.4
```
3.``` kubectl get nodes``` still shows old version on master node
  - Upgrade worker node components
  ```
apt-get upgrade -y kubelet=1.12.0-00

systemctl restart kubelet
  ```
---

# Backup Resource Configs

```
kubectl get all --all-namespaces -o yaml > all-deployed-services.yaml
```

# Backup EtcD

```
etcdctl snapshot save snapshot.db

```
# Restore EtcD
- Stop kube-apiserver
```
systemctl stop kube-apiserver
```
- Restore Command
```
etcdctl snapshot restore snapshot.db --data-dir /var/lib/etcd-from-backup
```
