# MySQL Deployment practice

This example follows the training assignment to deploy MySQL with a ConfigMap and Secret. Apply the ConfigMap and a locally-created Secret first, then deploy MySQL and its internal ClusterIP Service.

```bash
kubectl apply -f ../04-configmaps-secrets/mysql-configmap.yaml
cp ../04-configmaps-secrets/mysql-secret.example.yaml ../04-configmaps-secrets/mysql-secret.yaml
# Edit mysql-secret.yaml locally with non-reused lab-only values.
kubectl apply -f ../04-configmaps-secrets/mysql-secret.yaml
kubectl apply --dry-run=client -f mysql-deployment.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
kubectl get pods,svc -l app=mysql
```

**Storage warning:** `emptyDir` is temporary and loses data when the Pod is removed from its node. This manifest is a teaching example, not a production database deployment. For persistent database data, use a PersistentVolumeClaim/StorageClass, backups, resource planning and a database-specific operational design. Keep the Secret file out of Git.

The handout uses an older MySQL image example; this starter uses `mysql:8.4`. Confirm client/application compatibility before use.
