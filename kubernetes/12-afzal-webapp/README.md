# Deploy Afzal Web App on Kubernetes

This example deploys the custom Nginx site from `docker/apps/afzal-webapp/`. It uses the original image built from this repository.

## Prerequisites

1. Build and test the image using the Dockerfile in `docker/apps/afzal-webapp/`.
2. Push it to a public Docker Hub repository under your own account.
3. Replace `replace-with-your-dockerhub-username` in `deployment.yaml` with your actual lowercase Docker Hub username.
4. Check that NodePort `30080` is free:

```bash
kubectl get svc -A
```

If `30080` is already allocated, select an unused port in the Kubernetes NodePort range (normally 30000-32767) and update `service-nodeport.yaml`.

## Deploy

From the repository root:

```bash
kubectl apply -f kubernetes/12-afzal-webapp/namespace.yaml
kubectl apply -f kubernetes/12-afzal-webapp/deployment.yaml
kubectl apply -f kubernetes/12-afzal-webapp/service-nodeport.yaml
kubectl rollout status deployment/afzal-webapp -n afzal-lab
```

## Verify

```bash
kubectl get pods -n afzal-lab -o wide
kubectl get deployment,service -n afzal-lab
kubectl describe service afzal-webapp-nodeport -n afzal-lab
```

Open this URL from a browser on the Windows host on the same network as the VM:

```text
http://192.168.64.10:30080/java-web-app/
```

Use the IP of one of your Kubernetes nodes. In the browser on Windows, `localhost` means Windows itself, not the Ubuntu VM. For the standalone Docker test on the same machine as the Docker daemon, use `http://localhost:8080/java-web-app/` instead.

## Cleanup

```bash
kubectl delete -f kubernetes/12-afzal-webapp/service-nodeport.yaml
kubectl delete -f kubernetes/12-afzal-webapp/deployment.yaml
kubectl delete -f kubernetes/12-afzal-webapp/namespace.yaml
```
