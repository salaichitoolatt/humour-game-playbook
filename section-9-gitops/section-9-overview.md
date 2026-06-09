# Section 9: GitOps with ArgoCD

**Time: 2-3 weeks (13-18 hours) | The GitOps Layer**

> **PDF learners:** If your ebook PDF differs from GitHub, follow this folder and the live repos — not the PDF alone. Start with [README.md](./README.md). Manifests: [h-game-gitops](https://github.com/Osomudeya/h-game-gitops) ([SETUP.md](https://github.com/Osomudeya/h-game-gitops/blob/main/SETUP.md)). When PDF and repo disagree, **the repo wins**.

---

## Starter Repository

The GitOps manifests for this section live in a separate public repository:

**https://github.com/Osomudeya/h-game-gitops**

Clone it at the start of G1 instead of writing every YAML file by hand:

```bash
git clone https://github.com/Osomudeya/h-game-gitops.git
cd h-game-gitops
```

Fork it on GitHub if you want your own copy to push changes to. Full structure:

```
h-game-gitops/
├── README.md
├── SETUP.md
├── base/
│   ├── backend/       deployment.yaml, service.yaml, smoke-test-hook.yaml, kustomization.yaml
│   ├── frontend/      deployment.yaml, service.yaml, kustomization.yaml
│   ├── database/      statefulset.yaml, service.yaml, migration-hook.yaml, kustomization.yaml
│   └── redis/         deployment.yaml, service.yaml, kustomization.yaml
├── overlays/
│   ├── dev/           kustomization.yaml, deployment-annotations.yaml
│   ├── staging/       kustomization.yaml
│   └── production/    kustomization.yaml
└── argocd/applications/
    ├── backend-dev.yaml
    ├── backend-staging.yaml
    └── backend-production.yaml
```

Service name `backend`, secret keys `password`/`url`, database `hgame`, and smoke-test URL `http://backend:3001/health` are already correct. Path B in G1 builds the core tree first; G4 adds hooks, G5 adds annotations. The starter has everything so you can diff against it at any step.

---

## The GitOps Gap

You've spent 22 weeks building H-Game on production AWS infrastructure. You've learned Kubernetes, Terraform, EKS, security scanning, CI/CD, and observability. Your application is deployed, secure, automated, and monitored.

**But there's a critical gap.**

You're still deploying manually with `kubectl apply`. Your CI/CD pipeline builds images and pushes to ECR, but deployment is manual. You have no single source of truth for infrastructure state. You can't easily rollback. You can't track who deployed what, when.

**You've learned how to build, deploy, secure, and observe. Now it's time to automate deployment management.**

This section adds GitOps to your infrastructure. You'll implement:

- **ArgoCD installation** - GitOps controller for Kubernetes
- **Git-based deployments** - Git as single source of truth
- **Multi-environment management** - Dev, staging, production from one repo
- **Advanced patterns** - Sync waves, hooks, progressive delivery
- **CI/CD integration** - Complete automation from code to cluster

**All open-source. All integrated. All production-ready.**

---

## Prerequisites

**Before starting Section 9, ensure you have:**

### Required Skills:
- Completed Section 8 (O1-O5) - Observability & Monitoring
- Completed Section 7 (P1-P4) - CI/CD with GitHub Actions
- Completed Section 6 (D1-D5) - DevSecOps and security scanning
- Completed Section 5 (T1-T10) - Terraform & AWS infrastructure
- Completed Section 4 (K1-K9) - Kubernetes fundamentals
- AWS account with EKS cluster running
- GitHub account with repository access

### Required Tools:
- AWS CLI installed and configured
- kubectl installed and configured
- Helm installed (for ArgoCD installation)
- Git installed
- ArgoCD CLI installed (instructions in G1)

### Recommended Tools:
- IDE/Code Editor (VS Code, Cursor, or similar)
- GitOps starter repo: **https://github.com/Osomudeya/h-game-gitops** (fork to your account, or clone and push to your own repo)

**Note:** GitOps concepts are introduced in this section. Previous sections provide the foundation (K8s, AWS, CI/CD, application code).

**How this section is written:** Everything you need is in this PDF. Commands, YAML, and explanations are in G1–G5 below. The only external resource is GitHub (your repos and optionally the starter repo). There is no separate setup document to find — follow the runbook in this section.

---

## How to Run GitOps — Complete Runbook

Read this once before G1. This is the exact sequence from zero to a working GitOps deployment.

### What you already have (do not change)

- **`humour-game-playbook`** — Your application code and production `k8s/` (RDS, ElastiCache, ALB, `backend-service`). Do not modify this for Section 9. Keep it running as-is.
- **EKS cluster** — The same cluster from Sections 4–8. ArgoCD installs here in G1.
- **ECR images** — Built by Section 7 CI/CD. GitOps pulls these images into the learning deployment.
- **`h-game` namespace** — Your live production deployment. Do not deploy GitOps learning manifests here.

### What you create in Section 9

- **`h-game-gitops`** — A new GitHub repo containing Kubernetes manifests that ArgoCD watches.
- **`argocd` namespace** — Where the ArgoCD controller runs (installed in G1).
- **`h-game-dev` namespace** — Where you deploy for hands-on learning (G1–G4).
- **`h-game-staging` namespace** — Used by the staging overlay in G3.

**Critical rule:** Section 9 learning deploys to **`h-game-dev`** (and later **`h-game-staging`**). Your production app in **`h-game`** uses RDS and different manifests. Deploying GitOps manifests into `h-game` will conflict with your live deployment. The production overlay in G3 teaches the pattern — use dev/staging for hands-on work.

### How dev, staging, and production connect

This is the full picture beginners need before G3. One Git repo, one cluster, three isolated copies of the app.

```
humour-game-playbook          h-game-gitops (one Git repo)
(application code)                    │
       │                              │
       │  G5: CI builds image        │  base/  ← shared YAML (backend, frontend, DB, Redis)
       │  pushes to ECR              │    │
       └──────────────────────────────┼────┼── overlays/dev       → namespace h-game-dev
                                      │    ├── overlays/staging    → namespace h-game-staging
                                      │    └── overlays/production → namespace h-game (pattern only — do not apply during learning)
                                      │
                               ArgoCD (installed in G1)
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
            Application          Application          Application
            backend-dev          backend-staging      backend-production
            (you apply in G1)    (you apply in G3)    (create the YAML in G3 — do not apply)
                    │                 │                 │
                    ▼                 ▼                 ▼
            namespace            namespace            namespace
            h-game-dev           h-game-staging       h-game ← conflicts with your live app
            (hands-on)           (hands-on)           (read the YAML only)
```

**How to read this:**

- **`base/`** is the shared blueprint — one set of Deployments, Services, Postgres, Redis. You write it once in G1–G2.
- **`overlays/dev`** layers on top of `base/` — sets namespace to `h-game-dev`, 1 replica, `latest` image tag, debug logging. ArgoCD Application `backend-dev` watches this path. You deploy here in G1.
- **`overlays/staging`** does the same for `h-game-staging` — 2 replicas, pinned image tag `v1.2.3`, info logging. ArgoCD Application `backend-staging` watches this path. You deploy here in G3.
- **`overlays/production`** is the same pattern for `h-game` — 5 replicas, higher resources. The YAML teaches how real teams configure prod. **Do not apply `backend-production` during this course** — your live `h-game` namespace already runs the RDS-backed app from earlier sections.

**What connects what:**

- **Git → ArgoCD:** Each Application points at one overlay path in `h-game-gitops`. When you `git push`, ArgoCD syncs that overlay to the matching namespace.
- **Overlay → namespace:** The `namespace:` line in each `kustomization.yaml` decides where pods land. Dev pods never touch staging pods — same cluster, different namespaces, fully isolated.
- **CI → dev (G5):** `gitops-update.yml` updates image tags in `overlays/dev` only. Staging and production tags are updated manually when you promote (G3 Test 3) — that mirrors how real teams gate releases.

**What you actually do as a beginner:**

1. G1–G2: deploy to **dev only** (`backend-dev` Application)
2. G3: add staging overlay, apply **`backend-staging`** Application, create secrets in `h-game-staging`
3. G3: write the production overlay YAML but **do not** `kubectl apply` the production Application
4. G4: sync waves and hooks apply to whichever overlay your Application points at (dev or staging)
5. G5: CI auto-updates **dev**; promote to staging by copying the image tag in `overlays/staging/kustomization.yaml` and pushing

**Two different "production" — do not mix them up:**

- **Your real production** (Sections 4–8): `humour-game-playbook/k8s/`, RDS, ElastiCache, `backend-service`, namespace `h-game`. Untouched in Section 9.
- **GitOps production overlay** (G3): a learning exercise showing what a prod Kustomize overlay looks like. Same namespace name (`h-game`) but different manifests. Never apply both at once.

### Two paths to get the GitOps repo

**Path A — Clone starter (recommended)**

```bash
git clone https://github.com/Osomudeya/h-game-gitops.git
cd h-game-gitops
git remote set-url origin https://github.com/YOUR_USERNAME/h-game-gitops.git
```

Fork the repo on GitHub first if you want your own copy. The starter has correct service names (`backend`), secret keys (`password`, `url`), database name (`hgame`), and smoke-test hooks.

**Path B — Build manually**

Follow G1 Step 4–5 to create the directory structure and YAML from scratch.

### Pre-flight setup (both paths — do this before first deploy)

**1. Set your ECR registry** in each overlay you will use (`overlays/dev/kustomization.yaml`, etc.):

```bash
# Get your AWS account ID
aws sts get-caller-identity --query Account --output text
```

Edit the `images:` block — replace `YOUR_ECR_REGISTRY` with `YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com`:

```yaml
images:
- name: h-game-backend
  newName: 123456789012.dkr.ecr.us-east-1.amazonaws.com/h-game-backend
  newTag: latest
- name: h-game-frontend
  newName: 123456789012.dkr.ecr.us-east-1.amazonaws.com/h-game-frontend
  newTag: latest
```

**2. Set your GitHub username** in `argocd/applications/*.yaml` — replace `YOUR_USERNAME` in every `repoURL` field.

**3. Create secrets in the cluster** (never commit passwords to Git):

```bash
# Dev namespace (used in G1–G4)
kubectl create namespace h-game-dev

kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game-dev

kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game-dev
```

Repeat for `h-game-staging` when you reach G3.

**4. Verify manifests build:**

```bash
kubectl kustomize overlays/dev
```

If this prints YAML without errors, your repo is ready.

### Step-by-step: what to do in each task

**G1 — ArgoCD Installation & GitOps Basics**
Install ArgoCD, create or clone `h-game-gitops`, complete pre-flight setup, and apply your first Application. Result: backend deploys to `h-game-dev` via ArgoCD.

**G2 — Application Deployment**
Add frontend, Postgres, and Redis manifests to the GitOps repo. Your G1 Application syncs the full stack. Result: database, Redis, backend, and frontend all run in `h-game-dev`.

**G3 — Multi-Environment Strategy**
Create dev, staging, and production overlays. Result: same base manifests with different namespaces and replica counts per environment.

**G4 — Advanced Patterns**
Add sync waves and hooks. Result: Postgres and Redis deploy before backend; smoke test runs after each sync.

**G5 — CI/CD Integration**
Add `GITOPS_PAT` secret and `gitops-update.yml` to update image tags in the GitOps repo on every push. Result: push code → CI builds image → CI updates Git → ArgoCD deploys automatically.

### Day-to-day GitOps workflow (after G5)

```
1. Disable kubectl deploy steps in Section 7 deploy.yml (G5 Step 0)
2. Push code to humour-game-playbook (application repo)
3. gitops-update.yml builds Docker image → pushes to ECR
4. gitops-update.yml clones h-game-gitops → updates overlays/dev image tags → git push
5. ArgoCD detects the Git commit (within ~3 minutes, or instantly with webhook)
6. ArgoCD syncs to h-game-dev in order: Postgres/Redis (wave 0) → backend (wave 1) → frontend (wave 2)
7. PostSync hook curls http://backend:3001/health to verify deployment
8. Check status: ArgoCD UI at https://localhost:8080 or `argocd app get backend-dev`
```

**Rollback:** `git revert` the image-tag commit in `h-game-gitops` → push → ArgoCD syncs the previous version.

### How this differs from Section 7 deploy

**Section 7 (`deploy.yml`):** GitHub Actions runs `kubectl` directly. CI needs cluster access via a kubeconfig secret. The source of truth is the workflow plus whatever is currently in the cluster. Rollback means re-running the workflow or manual `kubectl`. File: `.github/workflows/deploy.yml`.

**Section 9 (`gitops-update.yml`):** ArgoCD syncs from Git — CI never touches the cluster. CI only updates the GitOps repo. Git is the source of truth. Rollback is a `git revert` in `h-game-gitops`. File: `.github/workflows/gitops-update.yml` (new — do not overwrite `deploy.yml`).

**You cannot run both at once.** Disable `deploy.yml` kubectl steps (G5 Step 0) before enabling `gitops-update.yml`.

---

## Section 9 Tasks

| Task | Focus | Time | Cost |
|------|-------|------|------|
| G1 | ArgoCD Installation & GitOps Basics | 3-4h | Free |
| G2 | Application Deployment with ArgoCD | 3-4h | Free |
| G3 | Multi-Environment Strategy | 3-4h | Free |
| G4 | Advanced Patterns (Sync Waves, Hooks) | 2-3h | Free |
| G5 | Production Workflow (CI/CD Integration) | 2-3h | Free |
| **Total** | | **13-18h** | **$0** |

---

## Cost Transparency

**Reality check before you start:**

All tools in Section 9 are open-source and free:
- ArgoCD: Free (runs in your cluster)
- Kustomize: Free (built into kubectl)
- GitHub: Free (public repos) or included in existing plan

**Storage costs:**
- Git repository: Minimal (manifests are small text files)
- ArgoCD metadata: ~100-200MB storage (included in EKS)

**Total cost: $0**

All GitOps tools run in your existing Kubernetes cluster. No additional AWS services required.

---

## The One Thing That Makes This Click

**GitOps = version control for infrastructure.** Just like developers use Git to track code changes, GitOps uses Git to track infrastructure changes. Every deployment, every config change, every rollback is a Git commit.

**Without GitOps:**
- Manual `kubectl apply` commands
- No audit trail of who deployed what
- Hard to rollback (what was the previous state?)
- Cluster drift (manual changes not in Git)
- No single source of truth

**With GitOps:**
- Git commit triggers deployment
- Full audit trail in Git history
- Easy rollback (Git revert)
- Self-healing (detects and corrects drift)
- Git is the single source of truth

---

## What You'll Build

**Week 1: Foundation (G1-G2)**
- ArgoCD installation on EKS
- GitOps repository structure
- Deploy H-Game application via ArgoCD
- Understand GitOps principles

**Week 2: Multi-Environment (G3)**
- Dev, staging, production environments
- Kustomize overlays for environment-specific configs
- Environment isolation with namespaces

**Week 3: Advanced Patterns (G4-G5)**
- Sync waves for ordered deployment
- Pre-sync and post-sync hooks
- Rollback strategies
- CI/CD + GitOps integration

**Complete GitOps Workflow:**
```
Developer → Git commit → GitHub Actions (build/test)
                              ↓
                        Update GitOps repo (image tags)
                              ↓
                        ArgoCD detects change
                              ↓
                        Deploys to Kubernetes
                              ↓
                        Prometheus monitors (Section 8)
```

---

## GitOps Philosophy

**Core Principles:**

1. **Git as Single Source of Truth**
   - All Kubernetes manifests in Git
   - All infrastructure configs in Git
   - Git history = deployment history

2. **Declarative Everything**
   - Describe desired state, not steps
   - ArgoCD applies changes automatically
   - No imperative commands (`kubectl apply`)

3. **Automated Synchronization**
   - ArgoCD continuously monitors Git
   - Detects changes automatically
   - Syncs cluster to match Git state

4. **Self-Healing Systems**
   - Detects cluster drift (manual changes)
   - Automatically corrects to match Git
   - Cluster always matches Git state

5. **Audit Trail Built-In**
   - Every deployment = Git commit
   - Who deployed what, when (Git author)
   - Easy to see what changed and why

---

## What's Different from Section 7?

**Section 7 (CI/CD):**
- Builds Docker images
- Pushes to ECR
- Runs tests and security scans
- Updates Kubernetes directly (kubectl)

**Section 9 (GitOps):**
- CI/CD builds images and updates Git
- ArgoCD monitors Git and deploys
- No kubectl from CI/CD
- Git is the deployment interface

**Key Difference:**
- Section 7: CI/CD has direct cluster access
- Section 9: CI/CD only touches Git, ArgoCD touches cluster

**Why This Matters:**
- Better security (CI/CD doesn't need cluster access)
- Better audit trail (Git history)
- Better rollback (Git revert)
- Better collaboration (Git workflows)

---

## Learning Outcomes

**By the end of Section 9, you will:**

1. **Understand GitOps principles**
   - Git as single source of truth
   - Declarative infrastructure
   - Automated synchronization
   - Self-healing systems

2. **Install and configure ArgoCD**
   - Deploy ArgoCD on EKS
   - Access ArgoCD UI and CLI
   - Configure Git repositories
   - Create ArgoCD Applications

3. **Deploy applications with ArgoCD**
   - Structure GitOps repository
   - Create Application manifests
   - Configure sync policies
   - Monitor deployment status

4. **Manage multi-environment deployments**
   - Kustomize base and overlays
   - Environment-specific configurations
   - Namespace isolation
   - Environment promotion workflows

5. **Implement advanced GitOps patterns**
   - Sync waves for ordered deployment
   - Pre-sync and post-sync hooks
   - Rollback strategies
   - Progressive delivery

6. **Integrate CI/CD with GitOps**
   - Update GitOps repo from CI/CD
   - ArgoCD auto-sync on Git changes
   - Complete automation pipeline
   - Deployment annotations

---

## Success Metrics

**You'll know Section 9 is complete when:**

- ArgoCD is installed and accessible
- H-Game application deployed via ArgoCD
- Multi-environment setup working (dev/staging/prod)
- Git commit triggers automatic deployment
- Rollback works via Git revert
- CI/CD pipeline updates GitOps repo
- Full audit trail in Git history

---

## Career Impact

**GitOps is essential for modern DevOps roles:**

**Why employers care:**
- Production-ready deployment patterns
- Security best practices (no kubectl from CI)
- Audit compliance (Git history)
- Multi-environment management
- Team collaboration (Git workflows)

**Interview talking points:**
- "I implemented GitOps with ArgoCD for multi-environment deployments"
- "I separated CI/CD from deployment (CI updates Git, ArgoCD deploys)"
- "I used Kustomize overlays for environment-specific configs"
- "I implemented sync waves and hooks for ordered deployments"
- "I integrated GitHub Actions with ArgoCD for complete automation"

**Real-world applications:**
- Any Kubernetes deployment
- Multi-environment management
- Compliance and audit requirements
- Team collaboration workflows
- Production-grade deployments

---

## Two Repos: Application vs GitOps

Section 9 uses **two repositories**. They look similar but serve different purposes.

**`humour-game-playbook` (application repo)** — The real running application. Fixed: it reflects production AWS decisions from Modules 4–8 (RDS, ElastiCache, `backend-service` NodePort, `DB_HOST` secrets). You do not restructure this repo for GitOps.

**`h-game-gitops` (GitOps repo)** — Kubernetes manifests managed by ArgoCD. You create this in Section 9, or clone the starter repo.

**`base/backend/deployment.yaml` in the GitOps repo** — The learning manifest for the exercise. The book is authoritative here: in-cluster Postgres/Redis, service name `backend`, secrets `password`/`url`.

**What this means in practice:**

- Do **not** copy `k8s/backend-deployment.yaml` from the application repo into the GitOps repo. Production uses RDS and different env vars (`DB_HOST`, not `DATABASE_URL`).
- Do **not** rename `backend-service` to `backend` in the application repo. ALB and Target Group Bindings depend on the production service name.
- The in-cluster Postgres and Redis manifests in `h-game-gitops` are **learning scaffolding**. They do not need to match the application repo.

**Starter repository:** **https://github.com/Osomudeya/h-game-gitops** — published and ready to clone. Fork it to your GitHub account, or build from scratch in G1 Path B. Setup steps (ECR registry, secrets, GitHub URLs) are in the **"How to Run GitOps — Complete Runbook"** section above.

---

## Common Questions

**Q: Do I need a separate Git repository for GitOps?**
A: Yes, create a dedicated repository for Kubernetes manifests. This keeps application code separate from deployment configs. The application repo (`humour-game-playbook`) stays as-is; Section 9 adds a new `h-game-gitops` repo.

**Q: Can I use Helm charts with ArgoCD?**
A: Yes, ArgoCD supports Helm charts, Kustomize, and raw YAML. This section focuses on Kustomize for simplicity.

**Q: What if I already have deployments running?**
A: ArgoCD can adopt existing resources. You'll move manifests to Git and create Applications pointing to them.

**Q: How does this work with Section 7 CI/CD?**
A: CI/CD builds images and updates image tags in GitOps repo. ArgoCD detects changes and deploys. CI/CD never touches Kubernetes directly.

**Q: What about secrets?**
A: Don't commit secrets to Git. Use External Secrets Operator (from Section 6) or Sealed Secrets. ArgoCD will sync secret manifests, but values come from secure sources.

**Q: Can I use this with multiple clusters?**
A: Yes, ArgoCD supports multi-cluster deployments. One ArgoCD instance can manage multiple Kubernetes clusters.

---

## Next Steps

**Ready to start? Begin with G1: ArgoCD Installation & GitOps Basics**

You'll install ArgoCD, understand GitOps principles, and create your first GitOps repository structure.

**Estimated time for Section 9: 13-18 hours over 2-3 weeks**

---

## Section 9 Summary

**What you'll build:**
- ArgoCD installation on EKS
- GitOps repository with H-Game manifests
- Multi-environment deployments (dev/staging/prod)
- Advanced patterns (sync waves, hooks, rollback)
- CI/CD + GitOps integration

**Complete workflow:**
```
Developer → Git commit → GitHub Actions (build/test)
                              ↓
                        Update GitOps repo
                              ↓
                        ArgoCD detects change
                              ↓
                        Deploy to Kubernetes
                              ↓
                        Prometheus monitors (Section 8)
```

**Cost: $0 (all open-source)**

**Production benefits:**
- Git as single source of truth
- Full audit trail (who deployed what, when)
- Easy rollback (Git revert)
- Self-healing (drift correction)
- Multi-environment management
- Secure (no kubectl access needed for CI)

**Next:** Section 9 is the final structured module. From here, extend the platform — hub-and-spoke multi-cluster, progressive delivery with Argo Rollouts, policy enforcement with OPA, or migrate your production `h-game` deployment to full GitOps when ready.

