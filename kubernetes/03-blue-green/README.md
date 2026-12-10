# Blue-Green deployment pattern

The handout describes two application versions: Blue (current) and Green (new). Both Deployments can run at once; a Service selector determines which version receives traffic.

1. Replace the placeholder image references in both Deployment manifests with real images you own or are authorized to use.
2. Apply the Blue Deployment and verify its Pods.
3. Apply the Green Deployment and verify its Pods independently.
4. Test Green before switching traffic.
5. Change `live-service.yaml` selector from `version: blue` to `version: green`, then apply it.
6. To roll back, switch the selector back to `version: blue`.

```bash
kubectl apply -f blue-deployment.yaml
kubectl apply -f green-deployment.yaml
kubectl get pods -l app=webapp -o wide
kubectl apply -f live-service.yaml
kubectl get endpoints webapp-live
```

The manifest uses ClusterIP for portability in a local cluster. Add an Ingress, NodePort or cloud LoadBalancer according to your lab environment when external access is required.
