# Scheduling: nodeSelector, node affinity, taints and tolerations

The training handout covers selecting nodes by labels, preferred node affinity, and taints/tolerations.

Apply a label to a lab worker (example):

```bash
kubectl label node k8s-worker1 workload-tier=demo
kubectl get nodes --show-labels
```

Validate and apply one scheduling example at a time:

```bash
kubectl apply --dry-run=client -f node-selector.yaml
kubectl apply -f node-selector.yaml
kubectl get pods -o wide -l app=nginx-node-selector
```

Taint example (use only on a disposable lab node):

```bash
kubectl taint nodes k8s-worker2 dedicated=demo:NoSchedule
kubectl taint nodes k8s-worker2 dedicated=demo:NoSchedule-
```

A toleration permits a Pod to schedule onto a node with a matching taint; it does not force the Pod onto that node. Node affinity can be required or preferred depending on the rule used.
