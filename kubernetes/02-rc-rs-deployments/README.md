# ReplicationController, ReplicaSet and Deployment

The handout covers controller-managed Pods, self-healing and scaling. The ReplicationController manifest is included only to illustrate the legacy resource. ReplicaSet and Deployment examples use `apps/v1` and matching selectors/Pod labels.

```bash
kubectl apply --dry-run=client -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl get deployment,replicaset,pods -l app=afzal-webapp-deployment
kubectl scale deployment afzal-webapp-deployment --replicas=3
kubectl rollout status deployment/afzal-webapp-deployment
kubectl delete -f deployment.yaml
```

Use Deployments for most stateless application workloads. They provide declarative rollout and rollback management.


Before applying manifests that create Pods, replace `replace-with-your-dockerhub-username` in the image reference with your actual Docker Hub username. See `../../docker/apps/afzal-webapp/README.md`.
