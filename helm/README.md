### Install chart
```shell
helm install assistant ./science-server-on-flask \
  -n assistant \
  --values ./science-server-on-flask/values.yaml
```
### Show manifest
```shell
helm get manifest -n assistant science-server-on-flask
```
### Get pod logs
```shell
kubectl logs -n assistant science-server-on-flask-<ID>
```
### Describe pod
```shell
kubectl describe -n assistant pod/science-server-on-flask-<ID>
```
### Get pod events
```shell
kubectl events -n assistant science-server-on-flask-<ID>
```
### Verify external access
```shell
nc -vz $(minikube ip) 5000
```
### Stop finance predictor
```shell
kubectl -n assistant scale deployment science-server-on-flask --replicas 0
```
### Uninstall chart
```shell
helm uninstall -n assistant science-server-on-flask
```
