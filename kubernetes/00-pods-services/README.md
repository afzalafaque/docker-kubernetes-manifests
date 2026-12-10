# Pods and Services

The handout introduces a Pod as the smallest deployable Kubernetes unit and describes ClusterIP, NodePort and LoadBalancer Services. The sample manifests here reproduce the Java web app training example with a Pod and a NodePort Service.

```bash
kubectl apply --dry-run=client -f pod-and-service.yaml
kubectl apply -f pod-and-service.yaml
kubectl get pods,svc
kubectl get pods -o wide
kubectl logs afzal-webapp-pod
```

A standalone Pod is useful for learning but does not provide Deployment-style self-healing. Prefer a Deployment for ordinary stateless applications. NodePort is exposed on each node's IP at the chosen port; confirm firewall/security-group rules and use only in a controlled lab.

A ClusterIP Service is internal to the cluster. A LoadBalancer Service needs a provider or load-balancer implementation capable of assigning an external address.


Before applying manifests that create Pods, replace `replace-with-your-dockerhub-username` in the image reference with your actual Docker Hub username. See `../../docker/apps/afzal-webapp/README.md`.
