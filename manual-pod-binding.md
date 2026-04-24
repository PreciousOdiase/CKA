# CKA Task: Manually Bind a Pod to a Node

## Goal
Create a Pod and manually bind it to a specific node using the Kubernetes **Binding API** (not `nodeName`).

---

## Step 1: Create a Pod that stays Pending

The pod must **not** be scheduled automatically.

```yaml
# web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: default
spec:
  schedulerName: manual
  containers:
  - name: nginx
    image: nginx
```
Apply the pod:
```
kubectl apply -f web.yaml
```
Verify it is pending:
```
kubectl get pod web
```

## Step 2: Start the Kubernetes API proxy
```
kubectl proxy --port=8001
```

## This allows access to the API server without certificates or tokens.

Step 3: Create the Binding object (JSON)
```
{
  "apiVersion": "v1",
  "kind": "Binding",
  "metadata": {
    "name": "web"
  },
  "target": {
    "apiVersion": "v1",
    "kind": "Node",
    "name": "cka-cluster-worker2"
  }
}
```

Save as:

binding.json

## Step 4: Bind the Pod to the Node
```
curl -X POST \
  -H "Content-Type: application/json" \
  --data @binding.json \
  http://127.0.0.1:8001/api/v1/namespaces/default/pods/web/binding
```

Expected response:

HTTP 201 Created

## Step 5: Verify the result
```
kubectl get pod web -o wide
```

Expected:

STATUS: Running
NODE: cka-cluster-worker2
