# Kubernetes manifest practice

Apply manifests from a Kubernetes administration machine with a correctly configured `kubectl` context. Start with a disposable namespace, inspect all resources and clean up after each exercise.

Useful checks:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
kubectl apply --dry-run=client -f path/to/manifest.yaml
kubectl diff -f path/to/manifest.yaml
```

Not every learning topic in the handout includes a complete YAML example. Where the handout describes only a concept or assignment (HPA, EFK, StatefulSet, Helm monitoring), the repository includes a README rather than pretending a complete original manifest was supplied.
