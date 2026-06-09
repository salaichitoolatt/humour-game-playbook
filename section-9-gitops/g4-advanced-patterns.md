# G4: Advanced GitOps Patterns

**Time:** 2-3 hours | **Cost:** Free

---

## Mission Brief

Implement advanced ArgoCD patterns: sync waves for ordered deployment, pre-sync hooks for migrations, rollback strategies, and progressive delivery. Learn how to orchestrate complex deployments with dependencies and hooks.

**Outcomes:**
- Configure sync waves for ordered deployment
- Create pre-sync and post-sync hooks
- Implement rollback strategies
- Understand progressive delivery patterns
- Manage deployment dependencies

**Prerequisites:** G3 complete, multi-environment setup working

**Starter repo:** Sync waves, migration hook, and smoke-test hook are in **https://github.com/Osomudeya/h-game-gitops** under `base/` — use as reference if hooks fail.

---

## The One Thing That Makes This Click

**Sync waves = orchestrated deployment.** Just like an orchestra plays instruments in order (drums first, then bass, then melody), sync waves deploy resources in order (database first, then backend, then frontend).

**Without Sync Waves:**
- Resources deploy in random order
- Backend might start before database
- Race conditions and failures
- No control over deployment order

**With Sync Waves:**
- Resources deploy in specified order
- Database starts before backend
- Frontend starts after backend
- Predictable, reliable deployments

**Why not deploy everything at once?**
- **Dependencies:** Backend needs database to be ready first
- **Race conditions:** Backend might try to connect before database is up
- **Failures:** Random order causes intermittent failures
- **Unpredictability:** Can't guarantee startup sequence

**Why ordered deployment?**
- **Reliability:** Database always starts before backend
- **Predictability:** Same order every time (no surprises)
- **Debugging:** Easier to troubleshoot (know what starts when)
- **Production-ready:** Matches real-world deployment needs

**Why use annotations (not separate Applications)?**
- **Simplicity:** One Application, controlled order
- **Atomicity:** All resources in one sync operation
- **Visibility:** See entire deployment in one view
- **Flexibility:** Easy to adjust order (just change annotation)

**Why negative waves for secrets?**
- **Security:** Secrets must exist before anything uses them
- **Dependencies:** All resources depend on secrets
- **Best practice:** Industry-standard pattern (secrets first)

**In essence: Sync waves control when resources deploy. Everything else (hooks, rollback, progressive delivery) builds on this foundation.**

**The Mental Model Shift:**

```
BEFORE G4: "Resources deploy randomly"
           "Hope database starts first"
           "Race conditions cause failures"

AFTER G4:  "Sync waves control order"
           "Database always starts first"
           "Predictable deployments"

This is the difference between "hoping it works" and "ensuring it works."
```

**Now let's see how advanced patterns work...**

---

## Phase 1: Understanding Advanced Patterns (30 min)

### Sync Waves

**Sync waves control deployment order:**
```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"  # Deploy in wave 1
```

**Lower numbers deploy first:**
- Wave -1: Secrets (before everything)
- Wave 0: Database, Redis (stateful)
- Wave 1: Backend (depends on DB)
- Wave 2: Frontend (depends on backend)

### Sync Hooks

**Hooks run at specific times:**
- **PreSync:** Run before sync (migrations, backups)
- **Sync:** Normal resources (deployments, services)
- **PostSync:** Run after sync (tests, notifications)
- **SyncFail:** Run on failure (rollback, alerts)

**Why PreSync hooks?**
- **Database migrations:** Must run before new code deploys
- **Backups:** Create backup before risky changes
- **Validation:** Verify prerequisites before deployment
- **Safety:** Prevent deployment if hook fails (fail fast)

**Why PostSync hooks?**
- **Smoke tests:** Verify deployment actually works
- **Health checks:** Ensure application is responding
- **Notifications:** Alert team on deployment success
- **Integration tests:** Run tests against deployed application

**Why not just wait for Deployment to be ready?**
- **Deployment ready ≠ Application ready:** Pod running doesn't mean app working
- **Database migrations:** Need to run before app can work
- **External dependencies:** May need to verify external services
- **Custom validation:** Business logic checks beyond Kubernetes health checks

**Why delete hooks after completion?**
- **Cleanliness:** Don't clutter cluster with completed jobs
- **Resource usage:** Old jobs consume resources unnecessarily
- **Visibility:** Only see active/recent hooks
- **Best practice:** HookSucceeded policy keeps cluster clean

### Design Exercise: Deployment Order

**Scenario:** You need to deploy H-Game with proper startup order.

**Question:** What's the correct sync wave order?

**Think about:**
- Secrets must be first
- Database must be before backend
- Redis must be before backend
- Backend must be before frontend

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**Sync Wave Order:**

1. **Wave -1:** Secrets (postgres-secret, redis-secret)
2. **Wave 0:** Database, Redis (stateful services)
3. **Wave 1:** Backend (depends on DB and Redis)
4. **Wave 2:** Frontend (depends on Backend)

**Implementation:**
- Add sync-wave annotations to resources
- Lower numbers deploy first
- ArgoCD respects wave order

</details>

---

## Phase 2: Implementation (2 hours)

> **Namespace:** Sync waves and hooks are added to `base/` manifests. Your `overlays/dev` Application deploys them to `h-game-dev`. The `namespace: h-game` in base YAML is rewritten by the overlay.

### Step 1: Add Sync Waves

**Time: 30 min**

**Database (wave 0):**
```yaml
# base/database/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: h-game
  annotations:
    argocd.argoproj.io/sync-wave: "0"  # Deploy first
  labels:
    app: postgres
spec:
  # ... rest of statefulset
```

**Redis (wave 0):**
```yaml
# base/redis/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: h-game
  annotations:
    argocd.argoproj.io/sync-wave: "0"  # Deploy first
  labels:
    app: redis
spec:
  # ... rest of deployment
```

**Backend (wave 1):**
```yaml
# base/backend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: h-game
  annotations:
    # Wave 1: Deploy after database (wave 0)
    # Backend depends on database, so it must wait
    argocd.argoproj.io/sync-wave: "1"
  labels:
    app: backend
spec:
  # ... rest of deployment (replicas, containers, etc.)
```

**Frontend (wave 2):**
```yaml
# base/frontend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: h-game
  annotations:
    # Wave 2: Deploy last (after database and backend)
    # Frontend depends on backend API, so it must wait
    argocd.argoproj.io/sync-wave: "2"
  labels:
    app: frontend
spec:
  # ... rest of deployment (replicas, containers, etc.)
```

**Commit to Git:**
```bash
cd ~/projects/h-game-gitops
git add base/
git commit -m "feat: Add sync waves for ordered deployment"
git push origin main
```

---

### Step 2: Add PreSync Hook (Database Migration)

**Time: 30 min**

```yaml
# base/database/migration-hook.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  namespace: h-game
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: migrate
        image: postgres:15-alpine
        command:
        - sh
        - -c
        - |
          echo "Running database connectivity check..."
          psql "$DATABASE_URL" -c "SELECT 1"
          echo "Migration hook complete"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: url
      restartPolicy: Never
  backoffLimit: 3
```

**Update database kustomization:**
```yaml
# base/database/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game

resources:
- statefulset.yaml
- service.yaml
- migration-hook.yaml
```

**Commit to Git:**
```bash
git add base/database/
git commit -m "feat: Add database migration PreSync hook"
git push origin main
```

---

### Step 3: Add PostSync Hook (Smoke Test)

**Time: 30 min**

```yaml
# base/backend/smoke-test-hook.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: backend-smoke-test
  namespace: h-game
  annotations:
    # PostSync hook: Runs AFTER ArgoCD syncs resources
    # Verifies deployment actually works (not just pods running)
    argocd.argoproj.io/hook: PostSync
    
    # Delete hook job after successful completion
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  template:
    spec:
      containers:
      - name: test
        image: curlimages/curl:latest  # Lightweight curl image
        command:
        - sh
        - -c
        - |
          # Retry loop: Try health check up to 10 times
          for i in {1..10}; do
            # Check if backend health endpoint responds
            if curl -f http://backend:3001/health; then
              echo "Health check passed"
              exit 0  # Success: exit with code 0
            fi
            echo "Attempt $i failed, retrying..."
            sleep 5  # Wait 5 seconds before retry
          done
          exit 1  # Failure: all attempts failed
      restartPolicy: Never
  backoffLimit: 1  # Don't retry job (only retry curl inside container)
```

**Update backend kustomization:**
```yaml
# base/backend/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game

resources:
- deployment.yaml
- service.yaml
- smoke-test-hook.yaml
```

**Commit to Git:**
```bash
git add base/backend/
git commit -m "feat: Add backend smoke test PostSync hook"
git push origin main
```

---

### Step 4: Add Rollback Strategy

**Time: 20 min**

**Configure application for easy rollback:**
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
    path: overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: h-game
  syncPolicy:
    automated:
      prune: false  # Don't auto-delete for safety
      selfHeal: false  # Allow manual intervention
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

**Commit to Git:**
```bash
git add argocd/applications/
git commit -m "feat: Add rollback strategy to production app"
git push origin main
```

---

### Step 5: Progressive Delivery (Canary)

**Time: 10 min**

**Create canary deployment:**
```yaml
# overlays/production/canary-backend.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-canary
  namespace: h-game
  annotations:
    argocd.argoproj.io/sync-wave: "1"
  labels:
    app: backend
    version: canary
spec:
  replicas: 1  # Only 1 pod for canary
  selector:
    matchLabels:
      app: backend
      version: canary
  template:
    metadata:
      labels:
        app: backend
        version: canary
    spec:
      containers:
      - name: backend
        image: YOUR_ECR_REGISTRY/h-game-backend:canary
        ports:
        - containerPort: 3001
          name: http
```

**Service with canary routing:**
```yaml
# overlays/production/service-canary.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-canary
  namespace: h-game
spec:
  selector:
    app: backend
    version: canary
  ports:
  - port: 3001
    targetPort: 3001
    name: http
```

**Note:** Full canary implementation requires service mesh (Istio/Linkerd) or ingress controller with traffic splitting. This is a simplified example.

---

## Phase 3: Validation (30 min)

### Test Sync Wave Order

**Test 1: Verify Deployment Order**

```bash
# 1. Delete all apps
kubectl delete application -n argocd --all

# 2. Recreate
kubectl apply -f argocd/applications/

# 3. Watch sync order (should be DB → Backend → Frontend)
argocd app list --watch
```

**Expected result:**
- Database syncs first (wave 0)
- Backend syncs second (wave 1)
- Frontend syncs last (wave 2)

---

### Test 2: Migration Hook

```bash
# 1. Trigger sync
argocd app sync backend-dev

# 2. Check hook execution
kubectl get jobs -n h-game-dev
# Should show db-migration job

# 3. Check hook completed
kubectl get job db-migration -n h-game-dev
# Should show: COMPLETIONS: 1/1

# 4. Verify hook deleted (with HookSucceeded policy)
kubectl get job db-migration -n h-game-dev
# Should show: Error from server (NotFound)
```

---

### Test 3: Rollback

```bash
# 1. View history
argocd app history backend-production

# 2. Rollback to previous version
argocd app rollback backend-production <revision-number>

# 3. Or manual Git rollback
cd ~/projects/h-game-gitops
git revert HEAD
git push origin main
# ArgoCD auto-syncs to previous state
```

---

## Common Errors & Fixes

**Error: Sync waves not working**
```bash
# Check annotations
kubectl get deployment backend -n h-game-dev -o yaml | grep sync-wave

# Common issues:
# - Annotation not applied
# - Wrong annotation name
# - Annotation in wrong place

# Fix: Ensure annotation is in metadata.annotations
```

**Error: Hook not running**
```bash
# Check hook annotations
kubectl get job db-migration -n h-game-dev -o yaml | grep hook

# Common issues:
# - Wrong hook type
# - Hook not in kustomization.yaml
# - Hook in wrong namespace

# Fix: Ensure hook is in resources list
```

**Error: Rollback fails**
```bash
# Check application history
argocd app history backend-production

# Common issues:
# - No history available
# - Revision not found
# - Sync policy prevents rollback

# Fix: Use Git revert for manual rollback
```

---

## Key Takeaways

- Sync waves control deployment order
- Hooks run migrations before deployment
- Rollback is simple (Git revert or ArgoCD CLI)
- Progressive delivery reduces risk
- Hooks are deleted after completion (with HookSucceeded policy)

---

## Bridge to G5

Advanced patterns work. Now let's integrate ArgoCD with your CI/CD pipeline from Section 7 for complete automation...

