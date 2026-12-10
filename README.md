# Docker & Kubernetes Manifests Lab

A personal learning repository for Dockerfiles, Docker Compose examples and Kubernetes YAML manifests.

This repository organizes the topics from my Docker and Kubernetes training into reusable examples, short explanations and practice commands. It is intended for learning and lab practice; review image versions, resource limits, storage, security and networking before using any example outside a disposable lab.

## Repository contents

### Docker

- Dockerfile instructions and command reference
- Dockerfiles for a basic image, Java WAR, Spring Boot JAR, Python Flask and Angular frontend
- Docker networking and volume practice
- Docker Compose example for an application and MySQL
- Docker Swarm command reference

### Kubernetes

- Pods, Services and Namespaces
- ReplicationController (legacy), ReplicaSet and Deployment
- Blue-Green deployment pattern
- ConfigMaps and Secrets
- MySQL Deployment and Service example
- Node selectors, node affinity, taints and tolerations
- Liveness and readiness probes
- HPA, Helm, Prometheus/Grafana and EFK learning notes

## Personal Afzal web application

This repository includes a small static web page branded as **Afzal's DevOps Lab**. It is built into an Nginx container from source files in `docker/apps/afzal-webapp/`; it uses an original image built from this repository rather than a prebuilt training image. The Kubernetes example is in `kubernetes/12-afzal-webapp/`.

Start with `docker/apps/afzal-webapp/README.md` to build the image, test it locally, push it to your own public registry, and deploy it to Kubernetes. Replace the Docker Hub username placeholder in the Kubernetes Deployment before applying it.

## Suggested learning order

1. Read `docs/dockerfile-instructions.md` and `docs/docker-commands-network-volumes.md`.
2. Review the examples under `docker/dockerfiles/`.
3. Explore `docker/compose/spring-boot-mysql/`.
4. Start with `kubernetes/00-pods-services/` and `kubernetes/01-namespaces/`.
5. Continue through controllers, Blue-Green, ConfigMaps/Secrets and scheduling.
6. Run each manifest in a test namespace and capture your own terminal evidence.

## Quick start

Clone the repository:

```bash
git clone https://github.com/afzalafaque/docker-kubernetes-manifests.git
cd docker-kubernetes-manifests
```

Inspect Dockerfiles or manifests before building/applying them. For example:

```bash
docker build -t hello-dockerfile ./docker/dockerfiles/01-ubuntu-basics
kubectl apply --dry-run=client -f kubernetes/00-pods-services/pod.yaml
```

`kubectl apply --dry-run=client` validates the manifest on the client; it does not deploy resources. For a real deployment, first confirm the current Kubernetes context and namespace.

## Important safety notes

- Never commit passwords, API keys, registry credentials, kubeconfigs, private keys, Kubernetes `admin.conf`, or live bootstrap tokens.
- Kubernetes Secret data is not made safe merely by Base64 encoding. Use local-only values, secret management, and encryption at rest as appropriate.
- `.env` and local Secret files are ignored by `.gitignore`; commit only the `.example` templates.
- The Pod, ReplicaSet, Deployment and Namespace examples use the custom `afzal-webapp` image built from `docker/apps/afzal-webapp`. Build and push it to your own registry before applying those manifests.
- The training material includes older examples (for example Python 3.6, MySQL 5.7, old Compose v1 and `latest` tags). The Dockerfiles/Compose example in this repository use safer or clearer templates where practical. Check application/runtime compatibility before use.
- ReplicationController is included only as a legacy learning example. Prefer Deployments for ordinary stateless workloads.
- A `LoadBalancer` Service requires a cloud provider integration or a local load-balancer implementation. It does not automatically create an external IP on a plain VMware kubeadm cluster.
- The HPA notes require a metrics API (commonly Metrics Server) and CPU/memory requests on target containers.

## Relationship to the training material

These are my own reorganized learning notes and example manifests based on the Docker installation and Kubernetes tutorial handouts from Ashok IT. This repository is not the institute's official repository and is not affiliated with Ashok IT.

Training reference repository: https://github.com/ashokitschool/kubernetes_manifest_yml_files

## Author

Afzal Afaque — https://github.com/afzalafaque
