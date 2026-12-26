# ToDo App with PersistentVolume, ConfigMap and Secret

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured

## Deploy All Resources

```bash
chmod +x bootstrap.sh
./bootstrap.sh
```

Or apply manually:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/configMap.yml
kubectl apply -f .infrastructure/secret.yml
kubectl apply -f .infrastructure/pv.yml
kubectl apply -f .infrastructure/pvc.yml
kubectl apply -f .infrastructure/deployment.yml
```

## Validate the Application is Running

```bash
kubectl get pods -n mateapp -l app=todolist
kubectl get deployment -n mateapp todoapp
kubectl get pv
kubectl get pvc -n mateapp
```

Expected: pods are `Running`, PVC is `Bound`, PV is `Bound`.

Port-forward to access the app locally:

```bash
kubectl port-forward -n mateapp deployment/todoapp 8080:8000
```

Open [http://localhost:8080](http://localhost:8080).

## Validate ConfigMap is Mounted as Files

```bash
kubectl exec -n mateapp <pod-name> -- ls -la /app/configs
kubectl exec -n mateapp <pod-name> -- cat /app/configs/PYTHONUNBUFFERED
```

Expected: the file `PYTHONUNBUFFERED` exists in `/app/configs` and contains `1`.

## Validate Secret is Mounted as a File

```bash
kubectl exec -n mateapp <pod-name> -- ls -la /app/secrets
kubectl exec -n mateapp <pod-name> -- cat /app/secrets/SECRET_KEY
```

Expected: the file `SECRET_KEY` exists in `/app/secrets` and contains the secret value.

## Validate PersistentVolume Mount

```bash
kubectl exec -n mateapp <pod-name> -- ls -la /app/data
```

Expected: `/app/data` is mounted and writable (PVC bound to PV).
