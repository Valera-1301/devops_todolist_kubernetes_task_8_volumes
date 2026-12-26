## Validate ConfigMap is Mounted as Files (and Order)

First, list the expected files defined in the ConfigMap. For example, if the ConfigMap contains:

```yaml
data:
  PYTHONUNBUFFERED: "1"
  APP_ENV: "production"
  LOG_LEVEL: "INFO"
```

then the mounted directory must contain exactly those files:

```bash
kubectl exec -n mateapp <pod-name> -- ls -1 /app/configs
```

Expected file list (order-independent):

```text
APP_ENV
LOG_LEVEL
PYTHONUNBUFFERED
```

Do **not** rely on the raw `ls` order. To verify the required order explicitly, compare the sorted output with the expected sorted list:

```bash
kubectl exec -n mateapp <pod-name> -- sh -c 'ls -1 /app/configs | sort'
```

Expected output:

```text
APP_ENV
LOG_LEVEL
PYTHONUNBUFFERED
```

Then verify each file’s content individually:

```bash
kubectl exec -n mateapp <pod-name> -- cat /app/configs/PYTHONUNBUFFERED
kubectl exec -n mateapp <pod-name> -- cat /app/configs/APP_ENV
kubectl exec -n mateapp <pod-name> -- cat /app/configs/LOG_LEVEL
```

Expected values:

```text
1
production
INFO
```

If your ConfigMap contains a different set of keys, replace the file names above with those keys and verify that **every key** appears as a file in `/app/configs` and that the sorted file list matches the sorted list of ConfigMap keys.
go