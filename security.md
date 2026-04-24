# Certificates
- Certificates with public keys have a .crt or .pem extension
- Certificates with private keys have a .key or -key.pem

#### Types of Certificates
1. Server Certificates
2. Root Certificates (Certificate of the Certificate Authority)
3. Client Certificates

#### View and Decrypt Certificates
Step 1
- Check the spec field for the location of the certificate
```
cat /etc/kubernetes/manifests/kube-apiserver.yaml
```
Step 2
Decrypt the certificate with openssl
```
cd /etc/kubernetes/pki

openssl x509 -in apiserver-etcd-client.crt -text -noout

```
Step 3
- Check that the certificates are not expired
- Check that they are issued by the right issuer
- Check the names and Alternate names is correct
- Check the organisation field as well

### Troubleshooting
1. Check the logs of the various control plane pods
```
kubectl logs etcd-master
```
2. If kubectl is not working, because ETCd or APIserver is down  use **crictl**
```
# View running containers
crictl ps -a

# View container logs
crictl logs c0nta1n3r1D
```

# Certificate Signing Request
#### Create Certificate
This is used to validate a certificate for authentication.

```
# Generate a Key
openssl genrsa -out ca.key

# Generate a Certificate Signing Request
openssl req -new -key ca.key -out ca.csr -subj "/CN=KUBERNETES-CA"

# Sign the Certificate
openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt

```

# Create a Certificate for the Admin User
```
# Generate Keys
openssl genrsa -out admin.key 2048

# Generate Certificate Signing Request
openssl req -new -key admin.key -subj "/CN=kube-admin" -out admin.csr

# Sign the Certificate
openssl x509 -req -in admin.csr -CA ca.crt -CAkey ca.key -out admin.crt

```

# Manage Certificates

## Generate Certificate for a new Admin User
1. User Creates a Key
```
openssl genrsa -out jane.key 2048
```
2. Generate a Certificate Signing Request
```
openssl req gen -new -key jane.key -subj "/CN=jane" -out jane.csr

# Encode CSR in base64
cat jane.csr | base64
```

3. Sign the CSR with the Certificate authorities Private key and Root Certificate

#### Note 
- The CA Server is just a pair of Key and Certificate located in the cluster
- Kubeadm places these key and certificate on the master node. Hence the master node is a CA Server
```
# Create csr.yaml then add base64 encoded csr to spec.request

kubectl apply -f csr.yaml
kubectl get csr

# Approve CSR
kubectl certificate approve jane

# Decode the Certificate
kubectl get csr jane -o yaml

echo "ba5364" | base64 --decode

```
#### NOTE
- The Controller Manager is responsible for signing the Certificate
- Hence the location of the CA Private key and Certificate is sprecified in "/etc/kubernetes/manifests/kube-controller-manager.yaml"

# Kubeconfig
- By default the Kubectl tool looks for a config file in this directory "~/.kube/config"
- All the options for validating and authentication are specified in the config file.

## KubeConfig File
The KubeConfig File has three sections
- Clusters
- Contexts
- Users

#### Clusters
- These include clusters for diffrent Cloud Providers or Environments 

# Role and Role Bindings
```
kubectl create role dev
kubectl create rolebinding dev-bind
```

# Cluster Role
```
kubectl create clusterrole admin
kubectl create clusterrolebinding admin-bind
```

# Service Accounts and Tokens
```
kubectl create serviceaccount my-sa
kubectl create token my-sa
```

# Docker Security  
```
# Add to spec.containers
securityContext:
  runAsUser: 1000
  capabilities:
    add: ["MAC_ADMIN"]

```
# 
