# HELM

```
helm search hub wordpress
```

```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

```
helm install my-release bitnami/wordpress
```

```
helm list

```

```
helm uninstall my-release

```
#### Update Repositories
```
helm repo update
```

## Customize Chart Parameters

```
helm install --set wordpressBlog="Helm Tutorials" my-release bitnami/wordpress
```

```
helm install --values custom-values.yyaml my-release bitnami/wordpress
```

```
helm pull bitnami/wordpress

```
```
helm pull --untar bitnami/wordpress
ls

```

```
helm install my-release ./wordpress
```

## Lifecycle Management of Helm Chart

```
helm install nginx-release bitnami/nginx --version 7.1.0
```

```
kubectl get pod
kubectl describe pod
```

```
helm upgradee nginx-release bitnami/nginx
```
```
helm list
helm history nginx-release

```

```
helm rollback nginx-release 1
```
