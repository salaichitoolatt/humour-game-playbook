# G3: Multi-Environment Strategy

**Time:** 3-4 hours | **Cost:** Free

---

## Mission Brief

Implement multi-environment deployments (dev/staging/production) with environment-specific configurations using Kustomize overlays. Learn how to manage different configurations for each environment while sharing base manifests.

**Outcomes:**
- Create Kustomize base and overlays
- Deploy to dev, staging, and production environments
- Configure environment-specific settings (replicas, resources, image tags)
- Understand namespace isolation
- Manage environment promotion workflows

**Prerequisites:** G2 complete, all H-Game applications deployed

**Starter repo:** Overlays for dev, staging, and production are pre-built at **https://github.com/Osomudeya/h-game-gitops** — compare your work against `overlays/` there if you hit errors.

**Read first:** Section 9 Overview — **"How dev, staging, and production connect"**. That section explains the one-repo, three-overlay, three-namespace model before you write any YAML here.

---

## G3 Beginner Checklist

Complete these five steps in order. Check each off before moving on.

**Step 1 — Confirm dev is already running (from G1–G2)**

```bash
argocd app get backend-dev
kubectl get pods -n h-game-dev
```

You should see `backend-dev` Healthy/Synced and pods for backend, frontend, postgres, and redis in `h-game-dev`. If not, finish G2 before continuing.

**Step 2 — Create or verify the three overlays**

You need `overlays/dev`, `overlays/staging`, and `overlays/production` in `h-game-gitops`. Each overlay:

- Points at the same `base/` resources (backend, frontend, database, redis)
- Sets a different `namespace:` (`h-game-dev`, `h-game-staging`, `h-game`)
- Patches replicas, logging, and image tags for that environment

If you cloned **https://github.com/Osomudeya/h-game-gitops**, these folders already exist — open them and read what each patch does before editing.

**Step 3 — Create secrets in staging**

Dev secrets were created in G1. Staging needs its own copy in a separate namespace:

```bash
kubectl create namespace h-game-staging

kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game-staging

kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game-staging
```

**Step 4 — Apply dev and staging Applications only**

```bash
kubectl apply -f argocd/applications/backend-dev.yaml
kubectl apply -f argocd/applications/backend-staging.yaml
```

Do **not** apply `backend-production.yaml`. It targets namespace `h-game`, which already holds your live RDS deployment from earlier sections.

Verify both environments:

```bash
kubectl get pods -n h-game-dev       # 1 backend replica
kubectl get pods -n h-game-staging   # 2 backend replicas
argocd app list                      # backend-dev and backend-staging both Healthy
```

**Step 5 — Promote an image from dev to staging (when ready)**

After G5, CI updates `overlays/dev` automatically. To move a tested build to staging:

1. Get the image tag running in dev: `kubectl get deployment backend -n h-game-dev -o jsonpath='{.spec.template.spec.containers[0].image}'`
2. Set the same tag in `overlays/staging/kustomization.yaml` under `images:` → `newTag`
3. `git commit`, `git push` — ArgoCD syncs staging within ~3 minutes
4. Confirm: `argocd app wait backend-staging`

The production overlay YAML in `overlays/production` teaches the prod pattern. Update it the same way only after you have migrated off the manual deployment — not during this course.

---

## The One Thing That Makes This Click

**Kustomize overlays = environment layers on base.** Just like you wear different jackets (layer) over the same shirt (base) for different weather, you apply different configs (overlays) over base manifests for different environments.

**Without Overlays:**
- Duplicate manifests for each environment
- Hard to maintain (change in 3 places)
- Easy to make mistakes
- No clear separation

**With Overlays:**
- Base manifests shared across environments
- Overlays customize for each environment
- Change base once, affects all environments
- Clear separation of concerns

**Why not duplicate manifests?**
- **Maintenance nightmare:** Change in 3 places (dev, staging, prod)
- **Error-prone:** Easy to forget updating one environment
- **Inconsistency:** Environments drift apart over time
- **Time-consuming:** Every change requires 3 edits

**Why base + overlays?**
- **DRY principle:** Define once in base, customize in overlays
- **Consistency:** All environments share same base configuration
- **Maintainability:** Change base once, all environments benefit
- **Clarity:** Immediately see what's shared vs environment-specific

**Why Kustomize (not Helm)?**
- **Simplicity:** Built into kubectl (no extra tool)
- **Native:** Works with raw YAML (no templating language)
- **Flexibility:** Can patch any Kubernetes resource
- **Learning curve:** Easier for beginners than Helm templates

**Why namespace isolation?**
- **Resource quotas:** Different limits per environment
- **RBAC:** Different permissions per environment
- **Network policies:** Isolate environments from each other
- **Cost tracking:** Separate billing per environment

**In essence: Overlays let you customize environments without duplicating code. Everything else (patches, images, namespace) is just configuration.**

**The Mental Model Shift:**

```
BEFORE G3: "I copy manifests for dev, staging, prod"
           "I change replicas in 3 places"
           "Easy to forget to update one"

AFTER G3:  "Base manifests shared, overlays customize"
           "Change base once, affects all"
           "Clear environment separation"

This is the difference between "duplicated configs" and "layered configs."
```

**Now let's see how multi-environment works...**

---

## Phase 1: Understanding Multi-Environment (30 min)

### Environment Differences

**Common differences between environments:**

| Config | Dev | Staging | Production |
|--------|-----|---------|------------|
| Replicas | 1 | 2 | 5 |
| Resources | Low | Medium | High |
| Image | latest | specific-tag | specific-tag |
| Logs | debug | info | warn |
| Database | dev-db | staging-db | prod-db |

### What is Kustomize?

**Kustomize is a Kubernetes configuration management tool that:**
- **Patches YAML:** Modifies existing Kubernetes manifests without templating
- **Composes resources:** Combines multiple manifests into one
- **Manages variants:** Creates environment-specific configs from base
- **Built into kubectl:** No separate installation needed (`kubectl kustomize`)

**How Kustomize Works:**

**1. Base manifests (shared configuration):**
```yaml
# base/backend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3  # Default: 3 replicas
  template:
    spec:
      containers:
      - name: backend
        image: backend:latest
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
```

**2. Kustomization file (references base):**
```yaml
# base/backend/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- deployment.yaml  # Include deployment.yaml
- service.yaml     # Include service.yaml
```

**3. Overlay (environment-specific changes):**
```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game  # Set namespace for all resources

resources:
- ../../base/backend  # Reference base backend

patches:
- target:
    kind: Deployment
    name: backend
  patch: |-
    - op: replace
      path: /spec/replicas
      value: 5  # Change from 3 to 5

images:
- name: h-game-backend
  newTag: v1.2.3  # Change image tag from latest to v1.2.3
```

**4. Kustomize processing:**
```bash
# Kustomize reads:
# 1. Base deployment.yaml (3 replicas, latest tag)
# 2. Overlay kustomization.yaml (patches + images)
# 3. Applies patches:
#    - Replicas: 3 → 5
#    - Image: backend:latest → backend:v1.2.3
#    - Namespace: (none) → h-game
# 4. Outputs final YAML
```

**5. Result (what gets deployed):**
```yaml
# Final output after Kustomize processing
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: h-game  # Added by overlay
spec:
  replicas: 5  # Changed from 3 to 5
  template:
    spec:
      containers:
      - name: backend
        image: backend:v1.2.3  # Changed from latest
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
```

**Key Kustomize Concepts:**

**Resources:**
- Lists YAML files or directories to include
- Can reference base directories
- Processes in order

**Patches:**
- JSON Patch operations (add, replace, remove)
- Target specific resources by kind and name
- Modify any field in the resource

**Images:**
- Change image tags without editing YAML
- Matches by image name (not full path)
- Useful for environment-specific versions

**Namespace:**
- Sets namespace for all resources
- Overrides namespace in base manifests
- Environment-specific isolation

**Why Kustomize Overlays Work:**

**Base (shared):**
```
base/backend/
├── deployment.yaml    # replicas: 3 (default)
└── kustomization.yaml
```

**Overlay (environment-specific):**
```
overlays/production/
└── kustomization.yaml # Patch: replicas: 5
```

**Result:**
- Base: 3 replicas (shared across all environments)
- Production overlay: 5 replicas (production-specific)
- Dev overlay: 1 replica (dev-specific)
- Staging overlay: 2 replicas (staging-specific)

**All environments share the same base, but each overlay customizes it.**

### Design Exercise: Environment Strategy

**Scenario:** You need to configure H-Game for dev, staging, and production.

**Question:** What should differ between environments?

**Think about:**
- Replica counts
- Resource limits
- Image tags (latest vs pinned)
- Config values (DB URLs, API keys)
- Namespaces

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**Environment Differences:**

**Dev:**
- Replicas: 1 (fast iteration)
- Resources: Low (cost savings)
- Image: latest (latest code)
- Logs: debug (verbose)
- Namespace: h-game-dev

**Staging:**
- Replicas: 2 (test load)
- Resources: Medium (realistic)
- Image: specific-tag (test specific version)
- Logs: info (normal)
- Namespace: h-game-staging

**Production:**
- Replicas: 5 (high availability)
- Resources: High (performance)
- Image: specific-tag (stable version)
- Logs: warn (errors only)
- Namespace: h-game

</details>

---

## Phase 2: Implementation (2.5 hours)

### Step 1: Create Dev Overlay

**Time: 30 min**

```yaml
# overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# Set namespace for all resources in this overlay
namespace: h-game-dev

# Reference base manifests (shared across environments)
resources:
- ../../base/backend      # Backend deployment + service
- ../../base/frontend     # Frontend deployment + service
- ../../base/database     # Database StatefulSet + service
- ../../base/redis        # Redis deployment + service

# Apply patches to customize for dev environment
patches:
# Patch 1: Backend deployment customization
- target:
    kind: Deployment      # Target Deployment resources
    name: backend         # Specifically the "backend" deployment
  patch: |-
    # Replace replicas: 3 → 1 (dev needs fewer replicas)
    - op: replace
      path: /spec/replicas
      value: 1
    
    # Add LOG_LEVEL environment variable for debug logging
    - op: add
      path: /spec/template/spec/containers/0/env/-
      value:
        name: LOG_LEVEL
        value: debug
    
    # Reduce CPU request (dev doesn't need high resources)
    - op: replace
      path: /spec/template/spec/containers/0/resources/requests/cpu
      value: 100m
    
    # Reduce memory request (dev doesn't need high resources)
    - op: replace
      path: /spec/template/spec/containers/0/resources/requests/memory
      value: 128Mi

# Patch 2: Frontend deployment customization
- target:
    kind: Deployment
    name: frontend
  patch: |-
    # Replace replicas: 3 → 1 (dev needs fewer replicas)
    - op: replace
      path: /spec/replicas
      value: 1

# Override image tags (dev uses latest for fast iteration)
images:
- name: h-game-backend
  newName: YOUR_ECR_REGISTRY/h-game-backend
  newTag: latest
- name: h-game-frontend
  newName: YOUR_ECR_REGISTRY/h-game-frontend
  newTag: latest
```

**Create dev namespace:**
```bash
kubectl create namespace h-game-dev
```

---

### Step 2: Create Staging Overlay

**Time: 30 min**

```yaml
# overlays/staging/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# Staging namespace (separate from dev and prod)
namespace: h-game-staging

# Same base resources as dev
resources:
- ../../base/backend
- ../../base/frontend
- ../../base/database
- ../../base/redis

# Staging-specific patches
patches:
- target:
    kind: Deployment
    name: backend
  patch: |-
    # Staging: 2 replicas (more than dev, less than prod)
    - op: replace
      path: /spec/replicas
      value: 2
    
    # Info-level logging (less verbose than dev debug)
    - op: add
      path: /spec/template/spec/containers/0/env/-
      value:
        name: LOG_LEVEL
        value: info

- target:
    kind: Deployment
    name: frontend
  patch: |-
    # Frontend: 2 replicas
    - op: replace
      path: /spec/replicas
      value: 2

# Staging uses specific version tags (not latest)
images:
- name: h-game-backend
  newName: YOUR_ECR_REGISTRY/h-game-backend
  newTag: v1.2.3
- name: h-game-frontend
  newName: YOUR_ECR_REGISTRY/h-game-frontend
  newTag: v1.2.3
```

**Create staging namespace:**
```bash
kubectl create namespace h-game-staging
```

---

### Step 3: Create Production Overlay

**Time: 30 min**

> **Do not apply this overlay to your live cluster yet.** The production overlay uses namespace `h-game` — the same namespace as your RDS-backed deployment from Sections 4–8. Applying it will conflict with `backend-service`, your ALB, and production secrets. Create this overlay to learn the pattern; use **dev** and **staging** for hands-on deploys. Migrating real production to GitOps is a separate exercise after the course.

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# Production uses default namespace (h-game)
namespace: h-game

# Same base resources (DRY principle)
resources:
- ../../base/backend
- ../../base/frontend
- ../../base/database
- ../../base/redis

# Production-specific patches (high availability, performance)
patches:
- target:
    kind: Deployment
    name: backend
  patch: |-
    # Production: 5 replicas for high availability
    - op: replace
      path: /spec/replicas
      value: 5
    
    # Warn-level logging (only errors, less verbose)
    - op: add
      path: /spec/template/spec/containers/0/env/-
      value:
        name: LOG_LEVEL
        value: warn
    
    # Higher CPU request (production needs more resources)
    - op: replace
      path: /spec/template/spec/containers/0/resources/requests/cpu
      value: 500m
    
    # Higher memory request
    - op: replace
      path: /spec/template/spec/containers/0/resources/requests/memory
      value: 512Mi
    
    # CPU limit (prevents resource exhaustion)
    - op: replace
      path: /spec/template/spec/containers/0/resources/limits/cpu
      value: 1000m
    
    # Memory limit (prevents OOM kills)
    - op: replace
      path: /spec/template/spec/containers/0/resources/limits/memory
      value: 1Gi

- target:
    kind: Deployment
    name: frontend
  patch: |-
    # Frontend: 5 replicas for high availability
    - op: replace
      path: /spec/replicas
      value: 5

# Production uses pinned versions (never latest)
images:
- name: h-game-backend
  newName: YOUR_ECR_REGISTRY/h-game-backend
  newTag: v1.2.3
- name: h-game-frontend
  newName: YOUR_ECR_REGISTRY/h-game-frontend
  newTag: v1.2.3
```

---

### Step 4: Create Environment Applications

**Time: 30 min**

**Dev application:**
```yaml
# argocd/applications/backend-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend-dev          # Application name (shows in ArgoCD UI)
  namespace: argocd         # ArgoCD manages Applications in argocd namespace
spec:
  project: default          # ArgoCD project (default allows all resources)
  
  # Source: Where to get manifests from
  source:
    repoURL: https://github.com/YOUR_USERNAME/h-game-gitops.git  # GitOps repo
    targetRevision: main    # Git branch to monitor
    path: overlays/dev       # Path to dev overlay (Kustomize will process this)
  
  # Destination: Where to deploy
  destination:
    server: https://kubernetes.default.svc  # Current cluster
    namespace: h-game-dev   # Deploy to dev namespace
  
  # Sync policy: How ArgoCD should sync
  syncPolicy:
    automated:              # Enable automatic sync
      prune: true           # Delete resources removed from Git
      selfHeal: true       # Revert manual cluster changes
    syncOptions:
    - CreateNamespace=true # Auto-create namespace if it doesn't exist
```

**Staging application:**
```yaml
# argocd/applications/backend-staging.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/h-game-gitops.git
    targetRevision: main
    path: overlays/staging  # Points to staging overlay
  destination:
    server: https://kubernetes.default.svc
    namespace: h-game-staging  # Deploy to staging namespace
  syncPolicy:
    automated:
      prune: true           # Auto-delete removed resources
      selfHeal: true       # Auto-correct manual changes
    syncOptions:
    - CreateNamespace=true # Auto-create namespace if missing
```

**Production application:**
```yaml
# argocd/applications/backend-production.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/h-game-gitops.git
    targetRevision: main
    path: overlays/production  # Points to production overlay
  destination:
    server: https://kubernetes.default.svc
    namespace: h-game  # Production uses default namespace
  syncPolicy:
    automated:
      prune: false   # Don't auto-delete (safety for production)
      selfHeal: true # Still auto-correct drift (maintain Git as source of truth)
    syncOptions:
    - CreateNamespace=true
```

**Commit and apply:**
```bash
cd ~/projects/h-game-gitops
git add overlays/ argocd/applications/
git commit -m "feat: Add dev/staging/production overlays"
git push origin main

# Apply dev + staging only (learning)
kubectl apply -f argocd/applications/backend-dev.yaml      # already applied in G1 — safe to re-apply
kubectl apply -f argocd/applications/backend-staging.yaml

# Do NOT apply backend-production.yaml during this course
# It targets namespace h-game and conflicts with your live RDS deployment
```

Before applying staging, create secrets in `h-game-staging` (same commands as G1 Step 4b, with `--namespace=h-game-staging`).

---

### Step 5: Verify Environments

**Time: 20 min**

**Check dev (1 replica):**
```bash
kubectl get pods -n h-game-dev
# Should show 1 backend pod
```

**Check staging (2 replicas):**
```bash
kubectl get pods -n h-game-staging
# Should show 2 backend pods
```

**Check production overlay builds (do not deploy):**
```bash
# Verify the YAML renders — do not apply the Application
kubectl kustomize overlays/production | grep replicas
# Should show replicas: 5 for backend
```

**View in ArgoCD UI:**
1. Open https://localhost:8080
2. You should see `backend-dev` and `backend-staging` — both Healthy and Synced
3. `backend-production` Application YAML exists in Git but is not applied during learning

---

## Phase 3: Validation (30 min)

### Test Environment Isolation

**Test 1: Update Dev Only**

```bash
# 1. Update dev overlay
cd ~/projects/h-game-gitops
vim overlays/dev/kustomization.yaml
# Change backend replicas: 1 → 3

# 2. Commit and push
git commit -am "scale: Dev to 3 replicas"
git push origin main

# 3. Verify only dev changes
kubectl get pods -n h-game-dev     # 3 pods
kubectl get pods -n h-game-staging # Still 2 pods
kubectl get pods -n h-game         # Production overlay only — do not apply during learning
```

**Test 2: Update Base (Affects All)**

```bash
# 1. Update base deployment
vim base/backend/deployment.yaml
# Add label: version: v2.0

# 2. Commit and push
git commit -am "feat: Add version label"
git push origin main

# 3. Verify all environments updated
kubectl get deployment backend -n h-game-dev -o yaml | grep version
kubectl get deployment backend -n h-game-staging -o yaml | grep version
kubectl get deployment backend -n h-game -o yaml | grep version
# All should show version: v2.0
```

**Test 3: Environment Promotion (dev → staging)**

Promotion means copying a tested image tag from dev to staging — not deploying to your live `h-game` production.

```bash
# 1. Confirm dev is running the image you want to promote
kubectl get deployment backend -n h-game-dev -o jsonpath='{.spec.template.spec.containers[0].image}'
# Example output: 123456789012.dkr.ecr.us-east-1.amazonaws.com/h-game-backend:abc123def

# 2. Copy that tag to the staging overlay
vim overlays/staging/kustomization.yaml
# Under images:, set newTag to the same SHA you tested in dev (e.g. abc123def)

# 3. Commit and push
git commit -am "promote: Move tested image from dev to staging"
git push origin main

# 4. ArgoCD syncs staging automatically
argocd app wait backend-staging
kubectl get deployment backend -n h-game-staging -o jsonpath='{.spec.template.spec.containers[0].image}'
# Should now match the dev image tag

# 5. Production promotion (real world, not this course)
# After staging passes QA, update overlays/production/kustomization.yaml the same way
# Only do this when you have migrated off the manual RDS deployment in h-game
```

---

## Common Errors & Fixes

**Error: Overlay doesn't apply patches**
```bash
# Check kustomization.yaml syntax
kubectl kustomize overlays/dev

# Common issues:
# - Wrong target kind/name
# - Incorrect patch path
# - Missing resources in kustomization.yaml

# Fix: Validate with kustomize build
kubectl kustomize overlays/dev > /tmp/output.yaml
# Check if patches are applied
```

**Error: Namespace mismatch**
```bash
# Check namespace in overlay
cat overlays/dev/kustomization.yaml | grep namespace

# Common issue: Namespace in overlay doesn't match Application destination

# Fix: Ensure namespace matches Application destination
```

**Error: Image not found**
```bash
# Check image tag in overlay
cat overlays/production/kustomization.yaml | grep newTag

# Common issue: Image tag doesn't exist in ECR

# Fix: Use valid image tag or latest
```

---

## Key Takeaways

- Base manifests shared across environments
- Overlays add environment-specific changes
- Each environment is isolated (separate namespaces)
- Production has stricter sync policies
- Changes to base affect all environments

---

## Bridge to G4

Multi-environment works. Now let's add advanced patterns like sync waves and deployment hooks for ordered deployments...

