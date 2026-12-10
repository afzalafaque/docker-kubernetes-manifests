# Liveness and readiness probes

The handout explains:

- **Liveness probe:** detects a container that is alive but no longer functioning; repeated failures can cause the container to restart.
- **Readiness probe:** determines whether a Pod should receive Service traffic; failed readiness removes it from ready endpoints.

The YAML is a template. Replace the image and health-check paths with endpoints implemented by your application. Do not apply it unchanged to an app that does not provide `/health/live` and `/health/ready`.
