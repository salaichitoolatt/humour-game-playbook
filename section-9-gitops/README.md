# Section 9: GitOps with ArgoCD

**Authoritative guide for this section** — maintained in sync with the live repos.

## PDF export may be stale

If you are reading Section 9 from a PDF, some commands or expected outputs may not match the current code. When in doubt:

1. **Follow this folder** (`section-9-gitops/` in [humour-game-playbook](https://github.com/Osomudeya/humour-game-playbook)) — not an old PDF copy
2. **Follow the starter repo** — [h-game-gitops](https://github.com/Osomudeya/h-game-gitops) and its [SETUP.md](https://github.com/Osomudeya/h-game-gitops/blob/main/SETUP.md)
3. **When PDF and repo disagree, the repo wins**

## Read order

| File | Content |
|------|---------|
| [section-9-overview.md](./section-9-overview.md) | Runbook, two-repo model, pre-flight — **read first** |
| [g1-argocd-installation-basics.md](./g1-argocd-installation-basics.md) | Install ArgoCD, first Application |
| [g2-application-deployment.md](./g2-application-deployment.md) | Full stack deployment |
| [g3-multi-environment-strategy.md](./g3-multi-environment-strategy.md) | Dev / staging / production overlays |
| [g4-advanced-patterns.md](./g4-advanced-patterns.md) | Sync waves, hooks, rollback |
| [g5-cicd-integration.md](./g5-cicd-integration.md) | `gitops-update.yml`, complete automation |

## Two repos

| Repo | Role |
|------|------|
| [humour-game-playbook](https://github.com/Osomudeya/humour-game-playbook) | Application code, production `k8s/`, CI workflows |
| [h-game-gitops](https://github.com/Osomudeya/h-game-gitops) | GitOps manifests ArgoCD watches — **clone this in G1** |

**Critical:** Section 9 learning deploys to `h-game-dev` (and `h-game-staging` in G3). Do not apply GitOps manifests to `h-game` — that namespace is your live RDS-backed production app.
