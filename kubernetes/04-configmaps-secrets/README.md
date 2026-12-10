# ConfigMaps and Secrets

The training handout uses ConfigMaps for non-sensitive configuration and Secrets for sensitive values. Keep environment-specific properties outside the application image where possible.

```bash
kubectl apply -f configmap.yaml
kubectl get configmaps
kubectl describe configmap app-config
```

Secret example workflow:

```bash
cp secret.example.yaml secret.yaml
# Edit secret.yaml locally and replace placeholders.
kubectl apply -f secret.yaml
kubectl get secrets
```

Never commit `secret.yaml`. Base64 encoding is not encryption. Restrict RBAC access to Secrets and configure encryption at rest for cluster data where required. Avoid printing Secret values in screenshots or logs.
