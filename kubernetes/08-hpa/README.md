# Horizontal Pod Autoscaler (HPA)

The training handout introduces HPA as automatic scaling of Pod replicas based on observed resource utilization/metrics. It notes that HPA requires additional cluster configuration.

Before creating an HPA, verify:

- A metrics API provider (commonly Metrics Server) is installed and returning metrics.
- The target Deployment has CPU and/or memory resource requests.
- `kubectl top nodes` and `kubectl top pods` return metrics.
- Minimum/maximum replicas and target utilization are appropriate for the application.

The supplied handout describes HPA conceptually but does not include a complete HPA YAML manifest, so this directory intentionally contains a checklist rather than an invented copy of a course manifest.
