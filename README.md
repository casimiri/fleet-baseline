# fleet-baseline

A cluster baseline deployed with Rancher Fleet: Kyverno, Istio, Prometheus and
Grafana, Loki, Jaeger and network policies. It is the kit for the lab
"RKE2, Rancher and Fleet GitOps cluster baseline".

## Layout

| Path | Content |
| --- | --- |
| `clusters/local/` | GitRepo and HelmOp for the Rancher (local) cluster, workspace `fleet-local` |
| `clusters/downstream/` | The same two objects for imported clusters, workspace `fleet-default` |
| `baseline/<nn>-<name>/` | One Fleet bundle per directory |

## Bundles

| Bundle | Type | Installs |
| --- | --- | --- |
| `00-namespaces` | manifests | Platform namespaces |
| `01-storage` | manifests | local-path-provisioner v0.0.38, default StorageClass |
| `02-prometheus-crds` | chart | prometheus-operator-crds 33.0.2 |
| `10-kyverno` | chart | Kyverno 1.20.0 (chart 3.10.0) |
| `11-kyverno-pss` | chart | Pod Security Standards, baseline profile, audit (kyverno-policies 3.10.0) |
| `12-kyverno-policies` | manifests | disallow-latest-tag, require-resource-requests, tenant-default-netpol |
| `20-istio-base` | chart | Istio 1.32.1 CRDs |
| `21-istio-cni` | chart | Istio CNI node agent |
| `22-istiod` | chart | Istio control plane |
| `23-istio-ingress` | chart | Ingress gateway on NodePorts 30080 and 30443 |
| `24-istio-config` | manifests | Strict mTLS, tracing |
| `30-monitoring-config` | manifests | Grafana data sources, Istio and Jaeger scrape configs |
| `40-loki` | chart | Loki 3.7.11, monolithic (chart 22.0.1) |
| `41-alloy` | chart | Alloy v1.22.0 log collector (chart 1.16.0) |
| `50-jaeger` | chart | Jaeger 2.23.0 (chart 4.21.0) |
| `60-network-policies` | manifests | Default-deny ingress and allow rules for platform namespaces |
| `90-bookinfo` | manifests | Demo tenant |

kube-prometheus-stack 96.2.1 is deployed by `clusters/*/helmop-monitoring.yaml`,
because the chart is too large for a Fleet bundle stored in etcd.

## Before you apply anything

1. Replace `CHANGE-ME` in `clusters/*/gitrepo-baseline.yaml` with your repository URL.
2. Label each cluster with its ingress domain; the bundles read it as
   `${ .ClusterLabels.domain }`:
   `kubectl label clusters.management.cattle.io <cluster> domain=<ip>.sslip.io`
3. Create the Grafana admin secret in the `monitoring` namespace of each cluster:
   `kubectl -n monitoring create secret generic grafana-admin --from-literal=admin-user=admin --from-literal=admin-password=<password>`

## Conventions

- Each bundle has a `baseline.lab/component` label; `dependsOn` selects on it.
- `00-namespaces` owns the platform namespaces; every bundle depends on it.
- Tenant namespaces opt in with labels:
  `istio-injection=enabled`, `baseline.lab/enforce=true`,
  `baseline.lab/netpol=default-deny`, `baseline.lab/tier=tenant`.

`baseline/90-bookinfo/bookinfo.yaml` is copied from the Istio 1.32.1 release and
`baseline/01-storage/local-path-storage.yaml` from local-path-provisioner v0.0.38
(both Apache License 2.0).
