# gitops (isisbusapps) — Context

## Purpose
GitOps repository for the ISIS Bus Applications platform at STFC Rutherford Appleton Laboratory (facilities.rl.ac.uk). It contains no application source code — only ArgoCD Application/ApplicationSet definitions and the Kubernetes manifests (Kustomize overlays + Helm charts) that ArgoCD syncs into the dev, prod, and management clusters. All dev/prod changes are made through PRs to this repo; source-repo CI updates image digests here to trigger deployments.

## Tech stack
| Layer | Technology | Evidence (file) |
|---|---|---|
| GitOps CD | ArgoCD (HA install, Applications + ApplicationSets, sync waves, notifications) | `components/infra/argocd/base/kustomization.yaml`, `argocd/dev/ua/auth-service/app.yaml` |
| Manifest composition | Kustomize (base/overlays per component) | `components/ua/auth-service/overlays/dev/kustomization.yaml` |
| Messaging topology/secrets | Helm charts (RabbitMQ broker, exchanges, queues, users) | `components/shared/message-broker/rmq-message-broker-chart/`, `components/ua/user-exchange-topology/` |
| Secrets | HashiCorp Vault via Vault Secrets Operator (`VaultStaticSecret`, `VaultAuth`, `VaultConnection`) | `components/ua/auth-service/overlays/dev/static-secret.yaml` |
| Observability | Grafana LGTM stack, Alloy (log shipping), health-check-service | `argocd/infra/shared/lgtm/app.yaml`, `components/infra/alloy-config-management-prod/` |
| Ingress/mesh | nginx Ingress + Envoy Gateway (Gateway API HTTPRoutes), cert-manager | `components/infra/gateway-api/README.md`, `components/infra/cert-manager/kustomization.yaml` |
| CI | GitHub Actions on self-hosted runners | `.github/workflows/test-kubernetes-config-validity.yaml` |
| Images | GHCR, pinned by sha256 digest | `components/ua/auth-service/overlays/dev/patch-image.yaml` |

## Repository layout
| Path | Purpose |
|---|---|
| `argocd/` | ArgoCD `Application`/`ApplicationSet` definitions, grouped by cluster environment: `dev/`, `prod/`, `infra/`, `management-dev/`, `management-prod/`, `uex/` (each with `app-of-apps/` root Application) |
| `components/` | The actual Kubernetes manifests, grouped by team: `infra/`, `ra/` (Reviews & Allocations), `rss/`, `ua/` (Users & Auth), `shared/`, `submissions/` |
| `components/*/​{service}/base/` | Shared deployment, service, HTTPRoute, kustomization |
| `components/*/​{service}/overlays/{dev,prod}/` | Env-specific config, `static-secret.yaml` (Vault), `patch-image.yaml` (image digest) |
| `components/ua/vault-operator-config/` | Per-env/per-namespace VaultConnection/VaultAuth/ServiceAccount (`dev/apps`, `dev/cron-jobs`, `dev-fallback`, `prod`, `prod-fallback`) |
| `.github/workflows/` | `create-release-pr.yaml` (opens prod release PRs) and `test-kubernetes-config-validity.yaml` (dry-run kustomize builds) |
| `.github/CODEOWNERS` | Team-based review routing (ua / ra / rss / submissions teams) |

## Architecture
- Root `Application` (app-of-apps) per environment recursively discovers all ApplicationSets under `argocd/{env}/` with `directory.recurse: true` and `automated: {}` sync (e.g. `argocd/dev/app-of-apps/app.yaml`, pointing at `github.com/isisbusapps/gitops`, `targetRevision: main`).
- ApplicationSets use a **list generator of cluster names**; non-primary clusters are toggled by commenting list elements (e.g. `dev-v3` active; `dev-proxmox`, `dev-microk8s-alternative` commented out). Apps deploy into the `apps` namespace (Vault-related config also into `cron-jobs`).
- ArgoCD projects partition teams: `u-a-project`, `r-a-project`, `r-s-s-project`, `submissions-project`, `infrastructure-project`, `argo-workflows`.
- Secrets flow: Vault (KV v2, e.g. mount `users-and-auth`) → `VaultStaticSecret` synced by Vault Secrets Operator → Kubernetes Secret → consumed via `envFrom`/`secretRef` in deployments. Each namespace needs its own `VaultConnection` + `VaultAuth` (`static-auth`), defined in `components/ua/vault-operator-config/`.
- App sync ordering via `argocd.argoproj.io/sync-wave` annotations: `-100` (Alloy on management clusters), `-10` (vault operator), `-1` (vault-operator-config, shared config), `0` (workloads), `1`+ (health-check, RabbitMQ operators/broker), `2–5` (message-broker, exchange secrets/topology/clients/publisher on uex apps).
- External dependencies: Vault, GHCR container registry, RabbitMQ (self-hosted via Helm), Envoy Gateway/nginx LBs, SMTP notifications to team mailing lists.

### Data flow for a deployment
1. A source repo (e.g. `isisbusapps/auth-service`) builds an image and pushes to GHCR.
2. **Dev:** the source repo's CI commits a digest update to `components/.../overlays/dev/patch-image.yaml` on `main` here (commit messages like `[CD] Update SafetyTest API with this commit ...`).
   **Prod:** a release branch is pushed and `create-release-pr.yaml` is invoked via `workflow_dispatch`, opening a PR titled `Release [<image> - <version>] to production`; a human reviews and merges.
3. ArgoCD (tracking `main`) syncs the changed overlay into the target cluster(s).
4. Vault Secrets Operator refreshes secrets (`refreshAfter: 30s`); deployments roll out.

## Entry points
- No application code or CLI in this repo — it is declarative config only.
- The "entry points" are the root Applications: `argocd/dev/app-of-apps/app.yaml`, `argocd/prod/app-of-apps/app.yaml`, `argocd/infra/app-of-apps/app.yaml`, `argocd/management-dev/app-of-apps/app.yaml`, `argocd/management-prod/app-of-apps/app.yaml` (each a plain `Application` with `recurse: true`).
- CI entry point: `.github/workflows/create-release-pr.yaml` (`workflow_dispatch` with inputs `branchName`, `releaseVersion`, `imageName`, `sourceRepo`, `actor`).

## Configuration
| Env var / setting | Purpose | Where read |
|---|---|---|
| `secrets.DEV_ISIS_KUBECONFIG` / `secrets.PROD_ISIS_KUBECONFIG` | Kubeconfigs for dry-run config validation | `.github/workflows/test-kubernetes-config-validity.yaml` |
| `secrets.GITHUB_TOKEN` | Auth for `gh pr create` | `.github/workflows/create-release-pr.yaml` |
| Cluster names (`dev-v3`, `dev-proxmox`, `dev-microk8s-alternative`, `prod-v5`, `prod-fallback`, `prod-proxmox`) | List-generator elements selecting destination clusters | `argocd/{env}/**/app.yaml` (ApplicationSet `generators`) |
| `vaultAuthRef: static-auth` + `mount`/`path` | Vault connection ref and KV path per secret | `components/*/overlays/*/static-secret*.yaml` |
| `syncPolicy.automated.selfHeal: true` | Auto-revert manual cluster changes | most ApplicationSets under `argocd/` |
| Notification subscriptions (`on-sync-failed`, `on-health-degraded`, `on-sync-status-unknown`) | Email team mailing lists via SMTP | ApplicationSet metadata annotations, e.g. `argocd/dev/ua/auth-service/app.yaml` |

No `.env.example` or runtime application config exists — this is manifests-only.

## Development workflow
There is nothing to install/build/run locally. Validation is done in CI (`.github/workflows/test-kubernetes-config-validity.yaml`), which runs on PRs/pushes touching `components/**`:

```
kubectl apply -k "$devOverlay" --dry-run=client
```

i.e. it loops over `components/*/*/overlays/{dev,prod}` (excluding `argocd`) and dry-run builds each overlay against the dev/prod clusters' API servers (kubeconfig from repo secrets, runner `fase-self-hosted-dind`). Locally, the equivalent dry check is `kubectl apply -k components/<team>/<service>/overlays/<env> --dry-run=client`.

## Deployment
- **Dev:** automatic — source repos update `patch-image.yaml` digests directly on `main`; ArgoCD self-heals/syncs (README).
- **Prod:** manual PR — source repo release workflow creates a branch here, then triggers `create-release-pr.yaml` (`gh pr create --base main ...`); merging triggers ArgoCD sync.
- ArgoCD itself is installed from upstream HA manifests via remote resource in `components/infra/argocd/base/kustomization.yaml` (`https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml`), patched by `argocd-cm.yaml` and `argocd-notifications-cm.yaml`.
- Management clusters (`management-dev`, `management-prod`) host ArgoCD, Vault operator, Alloy, and argocd app definitions locally (`https://kubernetes.default.svc` destinations).

## Conventions
- Kustomize base/overlays for services; Helm charts only where templating is needed (message-broker, user-exchange-*, uop-exchange-*, fap-results-letters-*, allocations-exchange-secret).
- Image pinning by digest (`ghcr.io/isisbusapps/<name>@sha256:...`) in `patch-image.yaml`; CD commits follow `[CD] Update <App> with this commit <url>`.
- Prod release branches/PRs are named per version, e.g. `release/isisbusapps/user-claims-backend-3.1.3` (seen in `git log`); PRs require a team CODEOWNERS review.
- Fallback clusters are enabled/disabled by commenting out list-generator elements.
- `goTemplate: true` with `missingkey=error` on ApplicationSets (typos in template vars fail the AppSet).
- Some filenames are inconsistent (`HTTPRoute.yaml` vs `httproute.yaml`, `static-secret.yaml` vs `static-secrets.yaml`); kustomization files reference them exactly.

## Gotchas and open questions
- README references are partially stale: `docs/uows-release-guide.md` and `components/ua/message-broker/` do not exist; message broker now lives at `components/shared/message-broker/`, and there is a whole `components/submissions/` tree the README's structure diagram omits.
- README says prod vault config is a single flat `components/ua/vault-operator-config/prod/` directory; actual files are `prod/vault.yaml` and `prod-fallback/vault.yaml` (Unverified: whether prod still deploys per-namespace).
- Prod directory contains `argocd/prod/ra/safety test-service/app.yaml` — note the space in the directory name.
- README lists dev fallback as `dev-microk8s-alternative`, but the current ApplicationSets reference `dev-proxmox` (and `dev-microk8s-alternative`) as comment-toggle options; cluster topology is in flux.
- `argocd/prod/ua/mailchimp-webhooks` vs `argocd/dev/ua/mailchimp-web-hooks` naming differs between dev and prod.
- CI validation uses self-hosted runner `fase-self-hosted-dind`; it needs cluster connectivity, so it is not runnable outside the org's infra.
- Unverified: which ArgoCD instance(s) exist and how `infra`/`uex`/`management-*` root apps are bootstrapped initially (chicken-and-egg for the app-of-apps).

## Key files to read first
| File | Why |
|---|---|
| `README.md` | Authoritative overview: app-of-apps, clusters, secrets, sync waves, deploy flows (some paths stale) |
| `argocd/dev/app-of-apps/app.yaml` | Smallest example of the root app-of-apps pattern |
| `argocd/dev/ua/auth-service/app.yaml` | Representative ApplicationSet: cluster list generator, sync wave, notifications, destination |
| `components/ua/auth-service/` (base + `overlays/dev/`) | Canonical Kustomize service layout: deployment, HTTPRoute, config, Vault secret, image patch |
| `components/ua/auth-service/overlays/dev/static-secret.yaml` | Vault → Kubernetes Secret pattern |
| `argocd/dev/ua/vault-operator-configs/app.yaml` | Matrix generator (cluster × namespace) example |
| `argocd/uex/dev/ua-apps/user-exchange-topology/app.yaml` | Helm-based component with chained valueFiles across components |
| `.github/workflows/create-release-pr.yaml` | How prod release PRs are opened by external repos |
| `.github/workflows/test-kubernetes-config-validity.yaml` | The only "test" in the repo — dry-run validation of all overlays |
| `components/infra/gateway-api/README.md` | Ingress architecture (nginx + Envoy Gateway coexistence) |