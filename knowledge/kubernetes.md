# Kubernetes & Deployment — deep reference

Read only when the task touches Kubernetes, pod/ingress configuration, or
deployment strategy on a cluster. Do not read for ordinary app code.

## 0. Mental model
- Everything is **declarative + reconciled**: you declare desired state; the
  controller keeps converging actual → desired. Debug = compare the two.
- The Pod is the smallest schedulable unit — ephemeral, replaceable, owned by
  a controller. Never treat a pod as a pet.

## 1. Core objects — what owns what
| Object | Use it for | Gotchas |
|---|---|---|
| Pod | sidecar/debug one-offs | controllers own pods in practice |
| Deployment | stateless replicas + rolling update | needs `replicas ≥ 2` for zero-downtime |
| StatefulSet | stable identity + per-pod PVC (DB, MQ) | headless Service required; ordered scaling |
| DaemonSet | one pod per node (log/metric agents) | conflicts with node taints |
| Job / CronJob | run-to-completion / schedule | set `backoffLimit`, `activeDeadlineSeconds` |
| Service | stable virtual IP + DNS name | ClusterIP (internal) / NodePort / LoadBalancer |
| Ingress | L7 HTTP routing + TLS termination | needs an ingress controller installed; path conflicts bite |
| Gateway API | modern Ingress successor | prefer for new clusters (role-split, portable) |
| ConfigMap / Secret | config injection | secret = base64, NOT encryption |
| PVC / PV | storage claims | RWO vs RWX decides multi-replica feasibility |

## 2. Probes — the three are different
- **Liveness**: app is dead → restart it. Must be cheap and dependency-free
  (checking the DB here = cascade restarts when the DB blips).
- **Readiness**: app can serve traffic now → gate it in/out of Service
  endpoints. Expensive checks allowed here.
- **Startup**: grace period for slow boot (migrations, JIT warmup) — protects
  liveness from killing slow starters.
- Rule: missing readiness = requests hit a pod that isn't ready; missing
  liveness = dead pods serve traffic forever.

## 3. Resources & scheduling
- `requests` = scheduling guarantee; `limits` = ceiling. No requests →
  BestEffort → first evicted under node pressure.
- CPU limit + bursty app = throttling at p99 — for latency-sensitive CPU
  services consider requests-only (no CPU limit) with memory limits always set.
- Pin placement with nodeSelector / affinity; isolate noisy neighbors with
  taints + tolerations; spread replicas with topologySpreadConstraints.

## 4. Traffic & load balancing
- ClusterIP → kube-proxy (iptables/IPVS) L4 round-robin between ready pods.
- Ingress/Gateway = L7: host/path routing, TLS, rewrites, rate limits at the
  edge (nginx/traefik/envoy controller).
- Session affinity (sticky) is a workaround for stateful in-process sessions —
  prefer externalizing session state, then keep load balancing clean.
- LoadBalancer Service → cloud LB per service = cost; consolidate via one
  Ingress/Gateway instead.

## 5. Deploy strategies on K8s
- **Rolling update** (default): tune `maxSurge` / `maxUnavailable`; needs
  readiness probes to actually work.
- **Canary**: split traffic by percentage — Ingress annotations, Gateway
  weight, or service mesh; watch error rate + latency before ramping.
- **Blue-green**: two Deployments + one switch — fast rollback, double cost.
- Rollback = `kubectl rollout undo`; keep `revisionHistoryLimit` sane.
- **PodDisruptionBudget**: without one, node drains/voluntary disruptions can
  take down every replica at once.
- DB migrations: backward-compatible steps only (add → backfill → switch →
  drop); never destructive changes inside the app deploy.

## 6. Scaling
- **HPA** on CPU/memory first; custom metrics (queue depth, RPS) via
  prometheus-adapter for real signal. Min/max bounds always set.
- Cluster Autoscaler adds nodes for pending pods — make requests realistic or
  scaling lies.
- Scale-down churn: set stabilization windows; pair with PDB.

## 7. Config, secrets, RBAC
- Env vars for simple flags; mounted files for structured config + hot-reload
  expectations (ConfigMap changes do NOT restart pods — redeploy or use a reloader).
- Secrets: external-secrets-operator / vault injection; never commit raw
  secret manifests.
- RBAC: least privilege per ServiceAccount — no `cluster-admin` on app pods.
- Pod security: runAsNonRoot, readOnlyRootFilesystem, drop capabilities, no
  privileged.

## 8. Debug playbook — in this order
1. `kubectl get pods` → status tells the first clue (Pending / CrashLoopBackOff / ImagePullBackOff / OOMKilled).
2. `kubectl describe pod` → events (scheduling failures, probe failures).
3. `kubectl logs --previous` → the crash cause.
4. `kubectl get events` sorted by time → cluster-side story.
- CrashLoopBackOff usually = app error (read logs), bad config, or failing
  liveness probe — in that order.
- OOMKilled = raise memory limit or fix the leak — restarts hide it.

## 9. Pitfall checklist (review every manifest against this)
- [ ] Image pinned by digest/version, never `:latest`
- [ ] requests/limits set; memory limit always present
- [ ] liveness + readiness (+ startup when slow) defined and cheap/correct
- [ ] replicas ≥ 2 + PodDisruptionBudget for anything user-facing
- [ ] probes not chained to cross-service dependencies (DB readiness in pod probes)
- [ ] secrets not in plain YAML/git; RBAC least-privilege
- [ ] non-root container, read-only root fs where possible
- [ ] stateful data via StatefulSet + PVC, not bare Deployment + RWO volume
- [ ] Ingress host/path conflicts checked; TLS termination intentional
- [ ] HPA bounds set; migration steps backward-compatible
