# Namespaces

Namespaces group namespaced Kubernetes resources. The handout demonstrates creating and deleting namespaces imperatively and with a manifest.

```bash
kubectl get namespaces
kubectl apply -f namespace.yaml
kubectl get pods -n afzal-lab
kubectl get all -n afzal-lab
```

Deleting a namespace deletes the namespaced resources it contains. Inspect the namespace before deleting it.


Before applying manifests that create Pods, replace `replace-with-your-dockerhub-username` in the image reference with your actual Docker Hub username. See `../../docker/apps/afzal-webapp/README.md`.
