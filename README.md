# Loki-k8s

Kubernetes deployment manifests for Grafana Loki using Kustomize. Loki centralizes logs from distributed systems and makes them easy to query, correlate, and analyze alongside metrics and traces.

## Repository Structure

```
Loki-k8s/
├── README.md
└── Loki/
    ├── base/                    # Base Kubernetes manifests
    │   ├── kustomization.yaml   # Kustomize configuration
    │   ├── namespace.yaml       # Loki namespace
    │   ├── serviceaccount.yaml  # Service account
    │   ├── configmap.yaml       # Loki configuration
    │   ├── pvc.yaml             # Persistent volume claim
    │   ├── deployment.yaml      # Loki deployment
    │   └── service.yaml         # Loki service
    └── overlays/                # Environment-specific configurations
        ├── dev/                 # Development environment
        ├── staging/             # Staging environment
        └── prod/                # Production environment
```

## Prerequisites

- Kubernetes cluster (v1.21+)
- kubectl configured to access your cluster
- Kustomize (v4.0+) or kubectl with kustomize support

## Deployment

### Development Environment

```bash
kubectl apply -k Loki/overlays/dev
```

### Staging Environment

```bash
kubectl apply -k Loki/overlays/staging
```

### Production Environment

```bash
kubectl apply -k Loki/overlays/prod
```

## Environment Configurations

| Configuration | Dev | Staging | Prod |
|---------------|-----|---------|------|
| Replicas | 1 | 2 | 3 |
| CPU Request | 50m | 100m | 250m |
| CPU Limit | 250m | 500m | 1000m |
| Memory Request | 128Mi | 256Mi | 512Mi |
| Memory Limit | 256Mi | 512Mi | 1Gi |
| Storage | 5Gi | 20Gi | 50Gi |
| Retention | 72h | 168h | 720h |
| Log Level | debug | info | warn |

## Accessing Loki

After deployment, Loki is accessible within the cluster at:

- **Dev**: `http://dev-loki.loki-dev:3100`
- **Staging**: `http://staging-loki.loki-staging:3100`
- **Prod**: `http://prod-loki.loki-prod:3100`

### Port Forwarding (for local access)

```bash
# Development
kubectl port-forward -n loki-dev svc/dev-loki 3100:3100

# Staging
kubectl port-forward -n loki-staging svc/staging-loki 3100:3100

# Production
kubectl port-forward -n loki-prod svc/prod-loki 3100:3100
```

## Integrating with Grafana

Add Loki as a data source in Grafana:

1. Navigate to Configuration > Data Sources
2. Click "Add data source"
3. Select "Loki"
4. Set URL to the appropriate service endpoint
5. Click "Save & Test"

## Sending Logs to Loki

Use Promtail, Fluentd, or Fluent Bit to ship logs to Loki. Example Promtail push URL:

```
http://<loki-service>:3100/loki/api/v1/push
```

## Customization

### Modifying Base Configuration

Edit files in `Loki/base/` to change the default configuration that applies to all environments.

### Environment-Specific Changes

Edit the respective overlay directory (`dev`, `staging`, or `prod`) to customize:

- **kustomization.yaml**: Namespace, labels, patches
- **deployment-patch.yaml**: Replicas, resources, affinity rules
- **pvc-patch.yaml**: Storage requirements
- **loki-config.yaml**: Loki-specific settings (retention, limits, log level)

## Verifying Deployment

```bash
# Check pods status
kubectl get pods -n loki-<env>

# Check Loki readiness
kubectl logs -n loki-<env> -l app.kubernetes.io/name=loki

# Test Loki API
kubectl exec -n loki-<env> deploy/<env>-loki -- wget -qO- http://localhost:3100/ready
```

## Cleanup

```bash
# Remove specific environment
kubectl delete -k Loki/overlays/<env>

# Remove all environments
kubectl delete -k Loki/overlays/dev
kubectl delete -k Loki/overlays/staging
kubectl delete -k Loki/overlays/prod
```

## Security Considerations

- Pods run as non-root user (UID 10001)
- Read-only root filesystem enabled
- All capabilities dropped
- Privilege escalation disabled
- Consider enabling `auth_enabled: true` in production for multi-tenant setups

## License

This project is provided as-is for educational and operational use.
