# Retail Store GitOps (`retail-store-sample-app-gitops`)

Argo CD GitOps repository and Azure DevOps bootstrap pipeline for configuring the private AKS cluster provisioned by `retail-store-infra` — including Karpenter node pools, Azure Disk storage classes, Gateway API + Envoy Gateway with Let's Encrypt TLS (Cloudflare DNS-01), database/monitoring operators, `NetworkPolicy` isolation, and External Secrets Operator (ESO) Key Vault synchronization.

---

## Repository Structure

```text
.
├── bootstrap-pipeline.yml              # Azure DevOps pipeline: tmpboot, KV seeding, Argo CD & ESO bootstrap
├── bootstrap/
│   ├── argocd-values.yaml              # Argo CD Helm values (pinned to CriticalAddonsOnly system pool)
│   └── root-app.yaml                   # App-of-Apps root Application scanning argocd-apps/
├── argocd-apps/                        # Argo CD Applications & ApplicationSets managed by root-app
│   ├── cert-manager.yaml               # cert-manager Helm chart (enableGatewayAPI: true, sync-wave: -3)
│   ├── cert-secret.yaml                # certmanager-secret Application syncing infrastructure/cert-manager/ (wave: 1)
│   ├── envoy-gateway.yaml              # Envoy Gateway controller (Helm)
│   ├── external-secrets.yaml           # External Secrets Operator (sync-wave: -2)
│   ├── gateway-api.yaml                # Kubernetes Gateway API standard CRDs (sync-wave: -3)
│   ├── gateway.yaml                    # GatewayClass + Gateway manifest sync (sync-wave: 0)
│   ├── karpenter-app.yaml              # AKSNodeClass + NodePools (sync-wave: -2)
│   ├── mariadb.yaml                    # mariadb-operator-crds (wave: -1) + mariadb-operator (wave: 0)
│   ├── postgres-operator.yaml          # CloudNativePG operator
│   ├── prometheus.yaml                 # kube-prometheus-stack
│   ├── rabbitmq-operator.yaml          # RabbitMQ Cluster Operator
│   ├── redis-operator.yaml             # OpsTree Redis Operator
│   ├── retail-store-app.yaml           # ApplicationSet for apps/retail-store (sync-wave: 2)
│   ├── retail-store-secrets.yaml       # ApplicationSet for apps/secrets (sync-wave: 1)
│   └── storage.yaml                    # Custom StorageClass sync (sync-wave: -3)
├── infrastructure/                     # Cluster-scoped & platform Kubernetes manifests
│   ├── cert-manager/
│   │   ├── cert-secret.yaml            # ExternalSecret syncing cloudflare-api-token into cert-manager namespace
│   │   └── cluster-issuer.yaml         # ClusterIssuer (letsencrypt-prod) using Cloudflare DNS-01
│   ├── gateway/
│   │   └── gateway.yaml                # GatewayClass (eg) + Gateway (retail-gateway, HTTP 80 + HTTPS 443 TLS)
│   ├── karpenter/
│   │   ├── aks-nodeclass.yaml          # Default AKSNodeClass (Ubuntu2204, 64Gi OS disk)
│   │   ├── nodepool-stateful.yaml      # Tainted On-Demand pool (workload=stateful:NoSchedule, WhenEmpty, 16 CPU / 96Gi)
│   │   └── nodepool-stateless.yaml     # Untainted pool (workload=stateless, WhenEmptyOrUnderutilized)
│   └── storage/
│       └── storageclass.yaml           # managed-csi-premium-retain (Premium_LRS, Retain, WaitForFirstConsumer)
├── platform/                           # Helm values overrides for platform operators
│   ├── cert-manager/values.yaml
│   ├── envoy-gateway/values.yaml
│   ├── external-secrets/values.yaml
│   ├── postgres-operator/values.yaml
│   ├── prometheus-operator/values.yaml
│   ├── rabbitmq-operator/values.yaml
│   └── redis-operator/values.yaml
├── environments/
│   └── prod/
│       └── config.yaml                 # Environment metadata (env, namespace, domain) for ApplicationSets
└── apps/
    ├── secrets/                        # Helm chart rendering ExternalSecrets per environment
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   └── templates/
    │       └── externalsecret.yaml
    └── retail-store/                   # Helm chart for microservices, stateful DBs, HTTPRoute & NetworkPolicies
        ├── Chart.yaml
        ├── values.yaml                 # Service configs, resources, probes & CI-updated imageTags
        └── templates/
            ├── _helpers.tpl
            ├── app-deployment.yaml     # Stateless microservice Deployments (ui, cart, catalog, checkout, orders)
            ├── cart-db.yaml            # DynamoDB Local StatefulSet (securityContext fsGroup/runAsUser 1000)
            ├── catalog-db.yaml         # MariaDB Galera CR + Database, User, Grant CRs
            ├── checkout-redis.yaml     # OpsTree RedisReplication (podSecurityContext 1000) + RedisSentinel
            ├── orders-db.yaml          # CloudNativePG Cluster (3 replicas)
            ├── orders-rabbitmq.yaml    # RabbitmqCluster (3 replicas)
            ├── httproute.yaml          # Gateway API HTTPRoute (<env>.<domain> -> ui:8080)
            ├── networkpolicies.yaml    # Default-deny Ingress + app/DB/operator/Envoy/Prometheus allow rules
            ├── pdb.yaml                # PodDisruptionBudgets
            ├── servicemonitor.yaml     # Prometheus ServiceMonitors
            └── services.yaml           # ClusterIP Services for stateless apps
```

---

## Prerequisites

- **Terraform Infrastructure (`retail-store-infra`):** `01-network`, `02-aks`, and `03-vault` deployed, and the `vault-handoff` pipeline artifact published.
- **Azure DevOps Service Connection:** `azure` (OIDC / Workload Identity).
- **Azure DevOps Variable Group (`retail-gitops-secrets`):** Provides `AZURE_PAT` for Argo CD to pull `retail-gitops` from Azure Repos.
- **Azure Key Vault Secret (`cloudflare-api-token`):** Scoped Cloudflare API token (`Zone:DNS:Edit`, `Zone:Zone:Read`) stored as `cloudflare-api-token` for Let's Encrypt DNS-01 validation.

---

## Bootstrap Pipeline (`bootstrap-pipeline.yml`)

Because the AKS cluster is private, its `system` node pool is tainted with `CriticalAddonsOnly=true:NoSchedule`, and Karpenter starts with `default_node_pools = "None"`, `bootstrap-pipeline.yml` runs the Day-1 sequence via `az rest` and `az aks command invoke`:

1. **Download `vault-handoff` & Export Variables:** Reads `UAMI_CLIENT_ID`, `UAMI_CLIENT_READER_ID`, `K8S_SA_NAME`, `K8S_SA_NAME_READER`, `TARGET_NS`, `AKS_CLUSTER_NAME`, `AKS_RESOURCE_GROUP_NAME`, `VAULT_URI`, `VAULT_NAME`, and `SECRET_NAMES`.
2. **Add Temporary `tmpboot` Node Pool:** Provisions 1 untainted `Standard_B2s_v2` User node (`az rest`) and waits for Cilium readiness so `aks-command` and bootstrap pods can schedule.
3. **Seed Key Vault Secrets:** Creates the target namespace, seeder & reader `ServiceAccount`s (bound to their Workload Identity UAMIs), and runs the `kv-secret-seeder` `Job` to idempotently generate any missing `<env>-*` secrets in Azure Key Vault.
4. **Install Argo CD & Bootstrap GitOps:**
   - Installs Argo CD (`bootstrap/argocd-values.yaml`) onto the `system` node pool, registers the `retail-gitops-repo` Secret, and applies `bootstrap/root-app.yaml`.
   - Waits for `external-secrets-webhook` to become `Available`, then applies both the namespaced `SecretStore` (`vault-secret-store` in `$(TARGET_NS)`) and `ClusterSecretStore` (`vault-cluster-secret-store`, referencing `$(K8S_SA_NAME_READER)` in `$(TARGET_NS)`).
5. **Delete `tmpboot` (`condition: always()`):** Removes the temporary bootstrap node pool once Karpenter and Argo CD are running.

---

## GitOps Sync Architecture

- **App-of-Apps (`bootstrap/root-app.yaml`):** Watches `argocd-apps/` recursively with automated `prune` and `selfHeal`.
- **Sync Waves:**
  - **Wave `-3`:** `cert-manager`, `gateway-api-crds`, `storage-classes` (`managed-csi-premium-retain`)
  - **Wave `-2`:** `karpenter-pools` (`AKSNodeClass` + `stateful-pool` / `stateless-pool`), `external-secrets`
  - **Wave `-1`:** `mariadb-operator-crds`
  - **Wave `0`:** `gateway` (`GatewayClass` `eg` + `Gateway` `retail-gateway` in `envoy-gateway-system`), `mariadb-operator`
  - **Wave `1`:** `retail-store-secrets` (`ApplicationSet` scanning `environments/*/config.yaml`), `certmanager-secret` (`ExternalSecret` + `ClusterIssuer` in `infrastructure/cert-manager/`)
  - **Wave `2`:** `retail-store-app` (`ApplicationSet` deploying `apps/retail-store` per environment)
- **Secrets Flow (`apps/secrets` & `infrastructure/cert-manager/`):**
  - `apps/secrets` renders `ExternalSecret` objects (`catalog-db-credentials`, `orders-db-superuser`, `orders-db-app`, `rabbitmq-custom-credentials`) from `vault-secret-store` into `{{ .Values.namespace }}`, mapping prefixed Key Vault secrets (`{{ .Values.env }}-*`) to unprefixed Kubernetes `Secret` keys.
  - `infrastructure/cert-manager/cert-secret.yaml` uses `vault-cluster-secret-store` to sync `cloudflare-api-token` into `cloudflare-api-token-secret` inside `cert-manager`.
- **Ingress & TLS (`infrastructure/gateway/gateway.yaml` + `apps/retail-store/templates/httproute.yaml`):**
  - Envoy Gateway watches `GatewayClass` `eg` and provisions an Azure `LoadBalancer` for `retail-gateway` (ports `80` and `443`).
  - `cert-manager` (`enableGatewayAPI: true`) watches `cert-manager.io/cluster-issuer: letsencrypt-prod` on `retail-gateway`, solves Cloudflare DNS-01 challenges, and writes the TLS certificate to `Secret/retail-gateway-tls` in `envoy-gateway-system`.
  - `HTTPRoute` (`ui-route`) routes `https://<env>.<domain>` to `ui:8080`.
- **Network Security (`apps/retail-store/templates/networkpolicies.yaml`):**
  - Enforces `default-deny-ingress` in `prod-retail-store` with explicit allow rules for Envoy Gateway → `ui:8080`, `ui`/`checkout` → backend services, 1-to-1 app → database/broker ports, DB/broker peer clustering, operator namespaces (`mariadb-system`, `redis-operator`, `cnpg-system`, `rabbitmq-system`), and Prometheus (`monitoring`) metrics scraping.
