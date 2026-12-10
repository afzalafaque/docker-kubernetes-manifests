# Helm, Prometheus and Grafana

The training material describes Helm as a package manager for Kubernetes charts and introduces Prometheus for metrics collection and Grafana for dashboards/visualization.

Typical Helm workflow:

```bash
helm version
helm repo list
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack
```

Before installing, inspect the chart's current documentation and values. Chart names, repositories, release names and service names can change. Do not blindly reuse old `stable` repository commands or old default credentials from training notes.

The handout's example default Grafana credentials are not repeated here. Set/rotate credentials securely and never publish them.
