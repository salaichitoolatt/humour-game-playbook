# G1: ArgoCD Installation & GitOps Basics

**Time:** 3-4 hours | **Cost:** Free

---

## Mission Brief

Install ArgoCD on your EKS cluster and understand GitOps principles. Learn why Git becomes the single source of truth for all deployments, replacing manual `kubectl apply` commands with automated Git-based deployments.

**Outcomes:**
- Understand GitOps principles and benefits
- Install ArgoCD on EKS cluster
- Access ArgoCD UI and CLI
- Create GitOps repository structure
- Deploy first application via ArgoCD
- Understand sync policies and drift detection

**Prerequisites:** Section 8 (O1-O5) complete, EKS cluster running, H-Game deployed, GitHub account

**Starter repo:** **https://github.com/Osomudeya/h-game-gitops** — clone this in Step 4 Path A, or build the same structure manually in Path B.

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

**In essence: Git becomes your deployment interface. Everything else (ArgoCD, Applications, sync policies) is just details.**

**The Mental Model Shift:**

```
BEFORE G1: "I deploy with kubectl apply"
           "I hope I remember what I changed"
           "Rollback? What was the previous state?"

AFTER G1:  "I deploy with git commit"
           "Git history shows every change"
           "Rollback? Just git revert"

This is the difference between "manual deployment" and "declarative deployment."
```

**Now let's see how GitOps works...**

---

## Phase 1: Understanding GitOps (45 min)

### What is GitOps?

**GitOps is an operational framework where:**
1. **Git as source of truth:** All configs in Git
2. **Declarative:** Describe desired state, not steps
3. **Automated:** Changes applied automatically
4. **Observable:** Git history = audit trail

**Traditional CD vs GitOps:**

**Traditional CD (Section 7):**
```
Developer → Push code → CI builds → CI deploys to K8s
```
- CI has kubectl access
- No single source of truth
- Hard to audit who deployed what

**GitOps (Section 9):**
```
Developer → Push code → CI builds → CI updates Git manifests
                                           ↓
ArgoCD monitors Git → Detects change → Deploys to K8s
```
- CI never touches K8s
- Git = source of truth
- Full audit trail in Git history

### Why ArgoCD?

**ArgoCD is the industry standard for GitOps:**

**Why pull-based model?**
- **Security:** ArgoCD pulls from Git (no push access needed to cluster)
- **Control:** Cluster controls what it pulls (not external system pushing)
- **Reliability:** Works even if CI/CD is down (ArgoCD keeps monitoring Git)
- **Compliance:** Easier to audit (cluster-initiated actions)

**Why UI?**
- **Visibility:** See all applications and their status at a glance
- **Debugging:** Visual resource tree shows what's deployed
- **Onboarding:** New team members can understand deployments without CLI
- **Monitoring:** Real-time sync status and health checks

**Why automatic drift detection?**
- **Self-healing:** Corrects manual changes automatically
- **Compliance:** Ensures cluster always matches Git (no configuration drift)
- **Reliability:** Prevents "works on my machine" issues (Git is source of truth)

**Why multi-cluster support?**
- **Scalability:** Manage dev, staging, prod clusters from one ArgoCD
- **Consistency:** Same Git repo deploys to all clusters
- **Efficiency:** One tool for all environments

**Why RBAC integration?**
- **Security:** Control who can deploy what
- **Team isolation:** Different teams manage different applications
- **Audit:** Track who made what changes

**Why free and open-source?**
- **Cost:** No licensing fees (important for learning and startups)
- **Transparency:** Can inspect and modify code
- **Community:** Large ecosystem and support

**Key Concepts:**

- **Application:** ArgoCD resource representing deployed app
- **Repository:** Git repo containing manifests
- **Sync:** Process of applying Git state to cluster
- **Drift:** When cluster state differs from Git
- **Self-healing:** Automatic correction of drift

### Design Exercise 1: GitOps Repository Structure

**Scenario:** You need to organize H-Game manifests for GitOps.

**Question:** How should you structure your GitOps repository?

**Think about:**
- Base manifests (shared across environments)
- Environment-specific configs (dev/staging/prod)
- ArgoCD Application definitions
- Secrets management

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**Recommended GitOps Repository Structure:**

Matches the published starter: **https://github.com/Osomudeya/h-game-gitops**

```
h-game-gitops/
├── README.md
├── SETUP.md
├── base/                         # Shared manifests (G1–G2)
│   ├── backend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── smoke-test-hook.yaml  # G4 PostSync hook
│   │   └── kustomization.yaml
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   ├── database/
│   │   ├── statefulset.yaml
│   │   ├── service.yaml
│   │   ├── migration-hook.yaml   # G4 PreSync hook
│   │   └── kustomization.yaml
│   └── redis/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── kustomization.yaml
├── overlays/                     # Environment-specific (G3)
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── deployment-annotations.yaml  # G5 optional
│   ├── staging/
│   │   └── kustomization.yaml
│   └── production/
│       └── kustomization.yaml
└── argocd/                       # ArgoCD Applications (G1, G3)
    └── applications/
        ├── backend-dev.yaml
        ├── backend-staging.yaml
        └── backend-production.yaml
```

If you build manually (Path B), create the core files in G1–G2 first. Add `smoke-test-hook.yaml` and `migration-hook.yaml` in G4, and `deployment-annotations.yaml` in G5. The starter repo includes all of these upfront so you can diff against a working baseline.

**Why this structure:**

**Why base/ directory?**
- **DRY principle:** Don't repeat yourself - shared configs in one place
- **Maintainability:** Change base once, affects all environments
- **Consistency:** Ensures all environments use same base configuration
- **Simplicity:** Clear what's shared vs what's environment-specific

**Why overlays/ directory?**
- **Environment isolation:** Each environment has its own config
- **Flexibility:** Easy to customize per environment (replicas, resources, image tags)
- **Safety:** Can't accidentally change production when editing dev
- **Clarity:** Immediately see what differs between environments

**Why argocd/ directory?**
- **Separation:** ArgoCD configs separate from application configs
- **Organization:** Easy to find all Application definitions
- **Versioning:** Can version ArgoCD configs independently
- **Best practice:** Industry-standard GitOps repository structure

</details>

---

### Design Exercise 2: What Goes in Git?

**Scenario:** You're setting up GitOps for H-Game.

**Question:** What should be committed to Git?

**Think about:**
- Kubernetes manifests? (YES/NO)
- Helm charts? (YES/NO)
- Secrets? (YES/NO)
- Generated files? (YES/NO)
- Infrastructure code? (YES/NO)

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**What Goes in Git:**

- **Kubernetes manifests:** YES (Deployments, Services, ConfigMaps)
- **Helm charts:** YES (if using Helm)
- **Kustomize configs:** YES (base and overlays)
- **ArgoCD Applications:** YES (Application definitions)
- **Secrets:** NO (use External Secrets Operator or Sealed Secrets)
- **Generated files:** NO (build artifacts, compiled code)
- **Infrastructure code:** Separate repo (Terraform in different repo)

**Security Note:**
Never commit secrets to Git. Use External Secrets Operator (from Section 6) to sync secrets from AWS Secrets Manager.

</details>

---

### Design Checkpoint

**Before moving on, make sure you can answer these in plain English:**

| Question | Your Answer Should Be Like... |
|----------|------------------------------|
| What is GitOps? | "GitOps uses Git as the single source of truth for infrastructure. ArgoCD monitors Git and deploys changes automatically." |
| Why use ArgoCD? | "ArgoCD provides a UI, automatic drift detection, and self-healing capabilities for GitOps deployments." |
| What is drift? | "Drift is when the cluster state differs from Git. ArgoCD detects and corrects drift automatically." |
| What is an Application? | "An Application is an ArgoCD resource that defines what to deploy (repo, path, cluster, namespace)." |

**If you can explain these concepts, you're ready for implementation.**

---

## Phase 2: Implementation (2.5 hours)

### Step 1: Install ArgoCD

**Time: 15 min**

**Create namespace:**
```bash
kubectl create namespace argocd
```

**Install ArgoCD:**

> Copy as two lines — if your PDF wraps the URL onto a separate line, `kubectl apply -f` alone will fail.

```bash
ARGOCD_URL="https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml"
kubectl apply -n argocd -f $ARGOCD_URL
```

**Expected output:**
```
namespace/argocd created
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io created
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io created
...
deployment.apps/argocd-server created
deployment.apps/argocd-repo-server created
deployment.apps/argocd-application-controller created
```

**Wait for pods to be ready:**
```bash
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s
```

**Verify installation:**
```bash
kubectl get pods -n argocd
```

**Expected output:**
```
NAME                                                READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          2m
argocd-applicationset-controller-7d8b9c4b6-abc12   1/1     Running   0          2m
argocd-dex-server-5f8d9c4b6-def34                   1/1     Running   0          2m
argocd-notifications-controller-9c4b6def-ghi56     1/1     Running   0          2m
argocd-redis-7d4b8c9f5-jkl78                         1/1     Running   0          2m
argocd-repo-server-5f8d9c4b6-mno90                  1/1     Running   0          2m
argocd-server-7d4b8c9f5-pqr12                       1/1     Running   0          2m
```

**All pods should be Running. Wait 2-3 minutes if some are still starting.**

---

### Step 2: Access ArgoCD UI

**Time: 10 min**

**Port-forward ArgoCD server:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Get initial admin password:**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
```

**Expected output:**
```
a1b2c3d4e5f6g7h8i9j0  # Your password (will be different)
```

**Access ArgoCD UI:**
- Open browser: `https://localhost:8080`
- Accept self-signed certificate warning
- Username: `admin`
- Password: (from above command)

**Expected result:**
- ArgoCD dashboard loads
- Empty application list (no applications yet)
- Settings menu accessible

**Change password (recommended):**
1. Click user icon (top right) → Account Settings
2. Click "Update Password"
3. Set new password
4. Save

---

### Step 3: Install ArgoCD CLI

**Time: 10 min**

**Mac:**
```bash
brew install argocd
```

**Linux:**
```bash
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/
```

**Windows:**
```bash
choco install argocd-cli
```

**Or download from:**
https://github.com/argoproj/argo-cd/releases/latest

**Verify installation:**
```bash
argocd version --client
```

**Expected output:**
```
argocd: v2.10.0+abc123
BuildDate: 2024-01-15T10:00:00Z
GitCommit: abc123def456
```

**Login via CLI:**
```bash
argocd login localhost:8080 --username admin --password <your-password> --insecure
```

**Expected output:**
```
'admin' logged in successfully
Context 'localhost:8080' updated
```

---

### Step 4: Create GitOps Repository

**Time: 20 min**

Everything you need is in this PDF. Pick one path:

**Path A — Clone starter (recommended)**

Published at **https://github.com/Osomudeya/h-game-gitops**

```bash
cd ~/projects
git clone https://github.com/Osomudeya/h-game-gitops.git
cd h-game-gitops
```

Fork the repo on GitHub (click **Fork** on the repo page) if you want to push your own changes. Then point the remote at your fork:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/h-game-gitops.git
```

If you fork, also replace `Osomudeya` with `YOUR_USERNAME` in `argocd/applications/*.yaml`.

Skip to **Step 4b** below. The starter already includes frontend, database, and Redis — you can skip G2 Step 1 (manifest creation) and go straight to verifying the sync.

**Path B — Build from scratch**

**Create new GitHub repository:**
1. Go to GitHub → New repository
2. Repository name: `h-game-gitops`
3. Description: `GitOps repository for H-Game application`
4. Public or Private: Your choice (public recommended for learning)
5. Initialize: Check "Add a README"
6. Click "Create repository"

**Clone locally:**
```bash
cd ~/projects
git clone https://github.com/YOUR_USERNAME/h-game-gitops.git
cd h-game-gitops
```

**Create directory structure:**
```bash
mkdir -p base/backend base/frontend base/database base/redis
mkdir -p overlays/dev overlays/staging overlays/production
mkdir -p argocd/applications
```

**Create README:**
```bash
cat > README.md << 'EOF'
# H-Game GitOps Repository

This repository contains Kubernetes manifests for H-Game application managed by ArgoCD.

## Structure

- `base/` - Base manifests shared across environments
- `overlays/` - Environment-specific configurations
- `argocd/` - ArgoCD Application definitions

## Environments

- `dev` - Development environment
- `staging` - Staging environment
- `production` - Production environment

## Usage

ArgoCD monitors this repository and automatically syncs changes to Kubernetes clusters.
EOF
```

**Initial commit:**
```bash
git add .
git commit -m "feat: Initialize GitOps repository structure"
git push origin main
```

---

### Step 4b: Configure GitOps Repo (both paths)

**Time: 15 min**

Complete this before your first ArgoCD sync. Full context is in Section 9 Overview — **"How to Run GitOps — Complete Runbook"**.

**1. Replace ECR registry** — in `overlays/dev/kustomization.yaml` (Path A) or in the deployment YAML below (Path B), set your registry:

```bash
aws sts get-caller-identity --query Account --output text
# Use: ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

**2. Replace GitHub username** — in `argocd/applications/*.yaml`, change `YOUR_USERNAME` to your GitHub username.

**3. Create secrets** — GitOps uses in-cluster Postgres/Redis, not your production RDS:

```bash
kubectl create namespace h-game-dev

kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game-dev

kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game-dev
```

**4. Verify (Path A only):**

```bash
kubectl kustomize overlays/dev
```

---

### Step 5: Move Manifests to Git (Path B only)

**Time: 30 min**

**Skip this step if you used Path A (starter clone).**

**Important — two-repo model:** The GitOps repo (`h-game-gitops`) is separate from the application repo (`humour-game-playbook`). Do **not** copy manifests from `humour-game-playbook/k8s/` — production uses RDS, ElastiCache, `backend-service` (NodePort), and `DB_HOST` env vars. The GitOps learning manifests below use in-cluster Postgres/Redis, service name `backend` (ClusterIP), and `DATABASE_URL`/`REDIS_URL`.

**Important — namespace:** Use `h-game-dev`, not `h-game`. Your production deployment from earlier sections already runs in `h-game`. Section 9 learning deploys to a separate namespace to avoid conflicts.

**Create backend deployment:**
```yaml
# base/backend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: h-game-dev
  labels:
    app: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: YOUR_ECR_REGISTRY/h-game-backend:latest
        ports:
        - containerPort: 3001
          name: http
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 10
          periodSeconds: 5
```

**Create backend service:**
```yaml
# base/backend/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: h-game-dev
  labels:
    app: backend
spec:
  selector:
    app: backend
  ports:
  - port: 3001
    targetPort: 3001
    name: http
  type: ClusterIP
```

**Create Kustomization:**
```yaml
# base/backend/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game-dev

resources:
- deployment.yaml
- service.yaml
```

**Commit to Git:**
```bash
git add base/
git commit -m "feat: Add backend base manifests"
git push origin main
```

---

### Step 6: Create ArgoCD Application

**Time: 20 min**

**Replace `YOUR_USERNAME` with your GitHub username in the manifest below.**

**Path A (starter clone)** — deploys the full dev overlay (backend, frontend, Postgres, Redis):

```yaml
# argocd/applications/backend-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/h-game-gitops.git
    targetRevision: main
    path: overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: h-game-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

**Path B (built from scratch)** — backend only until G2 adds the rest:

```yaml
# argocd/applications/backend-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/h-game-gitops.git
    targetRevision: main
    path: base/backend
  destination:
    server: https://kubernetes.default.svc
    namespace: h-game-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

**Apply application:**
```bash
kubectl apply -f argocd/applications/backend-dev.yaml
```

**Expected output:**
```
application.argoproj.io/backend-dev created
```

**Verify in ArgoCD UI:**
1. Refresh ArgoCD UI (https://localhost:8080)
2. Application should appear in list
3. Status: "Syncing" → "Healthy" and "Synced"

**Or verify via CLI:**
```bash
argocd app get backend-dev
```

**Expected output:**
```
Name:               backend-dev
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          h-game-dev
Repo:               https://github.com/YOUR_USERNAME/h-game-gitops.git
Target:             main
Path:               overlays/dev   # or base/backend for Path B
Sync Policy:        Automated (Prune: true, SelfHeal: true)
Sync Status:        Synced to main (abc123)
Health Status:      Healthy
```

---

### Step 7: Verify Deployment

**Time: 15 min**

**Check pods:**
```bash
kubectl get pods -n h-game-dev -l app=backend
```

**Expected output:**
```
NAME                      READY   STATUS    RESTARTS   AGE
backend-7d4b8c9f5-abc12   1/1     Running   0          2m
```

**Check service:**
```bash
kubectl get svc -n h-game-dev backend
```

**Expected output:**
```
NAME      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
backend   ClusterIP   10.100.50.123  <none>        3001/TCP   5m
```

**View application in ArgoCD UI:**
1. Click on `backend-dev` application
2. View resource tree
3. See Deployment, Service, Pods
4. All should show green (Healthy)

---

## Phase 3: Validation (30 min)

### Test GitOps Flow

**Test 1: Git Change Triggers Deployment**

```bash
# 1. Edit deployment in Git
cd ~/projects/h-game-gitops
vim base/backend/deployment.yaml
# Change replicas: 1 → 2 (in overlays/dev/kustomization.yaml patches, or deployment.yaml for Path B)

# 2. Commit and push
git add .
git commit -m "scale: Increase backend replicas to 2"
git push origin main

# 3. Watch ArgoCD sync (automatic, within 3 minutes)
# In ArgoCD UI, application should show "OutOfSync" → "Syncing" → "Synced"

# Or via CLI:
argocd app wait backend-dev

# 4. Verify in cluster
kubectl get pods -n h-game-dev -l app=backend
# Should show 2 backend pods
```

**Expected result:**
- ArgoCD detects Git change within 3 minutes
- Application syncs automatically
- Cluster has 2 backend pods

---

### Test 2: Drift Detection and Self-Healing

```bash
# 1. Manually change cluster (create drift)
kubectl scale deployment backend --replicas=3 -n h-game-dev

# 2. Watch ArgoCD detect drift (within 3 minutes)
argocd app get backend-dev
# Should show "OutOfSync" status

# 3. Wait for self-healing (automatic with selfHeal: true)
argocd app wait backend-dev

# 4. Verify self-healing
kubectl get pods -n h-game-dev -l app=backend
# Should be back to 2 replicas (Git state)
```

**Expected result:**
- ArgoCD detects drift (cluster has 3, Git says 2)
- ArgoCD corrects drift automatically
- Cluster matches Git state (2 replicas)

---

### Test 3: Rollback via Git

```bash
# 1. View Git history
cd ~/projects/h-game-gitops
git log --oneline

# 2. Rollback to previous commit
git revert HEAD
git push origin main

# 3. Watch ArgoCD sync
argocd app wait backend-dev

# 4. Verify rollback
kubectl get pods -n h-game-dev -l app=backend
# Should be back to 1 replica (previous state)
```

**Expected result:**
- Git revert creates new commit
- ArgoCD syncs to previous state
- Cluster matches previous Git state

---

## Common Errors & Fixes

**Error: ArgoCD pods not starting**
```bash
# Check pod status
kubectl get pods -n argocd

# Check logs
kubectl logs -n argocd deployment/argocd-server

# Common fix: Wait longer (ArgoCD takes 2-3 minutes to start)
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=600s
```

**Error: Application shows "Unknown" or "Degraded"**
```bash
# Check application events
argocd app get backend-dev --show-events

# Common causes:
# - Image pull errors (check ECR permissions)
# - Resource limits too low
# - Health checks failing

# Fix: Check pod logs
kubectl logs -n h-game-dev deployment/backend
```

**Error: ArgoCD can't access Git repository**
```bash
# For public repos: No authentication needed
# For private repos: Add repository credentials in ArgoCD UI

# Steps:
# 1. ArgoCD UI → Settings → Repositories
# 2. Click "Connect Repo"
# 3. Enter repository URL
# 4. Add credentials (username/password or SSH key)
```

**Error: Sync fails with "permission denied"**
```bash
# Check RBAC permissions
kubectl auth can-i create deployments --namespace=h-game

# Fix: Ensure ArgoCD has proper RBAC
# ArgoCD install includes necessary RBAC by default
```

---

## Key Takeaways

- ArgoCD continuously monitors Git for changes
- Cluster state automatically syncs to Git state
- Drift is detected and corrected (self-healing)
- Full audit trail in Git history
- Rollback is simple (Git revert)

---

## Bridge to G2

ArgoCD is installed and basic sync works. Now let's deploy your complete H-Game application (backend, frontend, database, Redis) with proper dependency management and health checks...

