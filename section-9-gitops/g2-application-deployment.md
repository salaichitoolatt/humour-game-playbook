# G2: Application Deployment with ArgoCD

**Time:** 3-4 hours | **Cost:** Free

---

## Mission Brief

Deploy your complete H-Game application (backend, frontend, database, Redis) using ArgoCD with proper dependency management and health checks. Learn how to structure multiple ArgoCD Applications and manage application dependencies.

**Outcomes:**
- Deploy complete H-Game application via ArgoCD
- Create multiple ArgoCD Applications
- Configure health checks and sync policies
- Understand application dependencies
- Monitor deployment status in ArgoCD UI

**Prerequisites:** G1 complete, ArgoCD installed, GitOps repository created, secrets in `h-game-dev`

**Starter repo:** If you cloned **https://github.com/Osomudeya/h-game-gitops** in G1, the manifests in G2 Step 1 already exist — skip to Step 2.

**Where you are in the runbook:** G1 installed ArgoCD and deployed to `h-game-dev`. G2 adds the rest of the stack (frontend, Postgres, Redis) to the same GitOps repo. Your production app in `humour-game-playbook` is untouched.

---

## The One Thing That Makes This Click

**ArgoCD Application = blueprint for deployment.** Just like a blueprint describes how to build a house (foundation first, then walls, then roof), an ArgoCD Application describes how to deploy your app (what repo, what path, what cluster, what namespace).

**Without Applications:**
- Manual deployment of each component
- No visibility into deployment status
- Hard to track what's deployed where
- No dependency management

**With Applications:**
- Each component is an Application
- ArgoCD UI shows deployment status
- Clear visibility into what's deployed
- Dependencies managed via sync waves

**In essence: Applications are the deployment units. Everything else (sync policies, health checks, dependencies) is just configuration.**

**The Mental Model Shift:**

```
BEFORE G2: "I deploy backend, frontend, database separately"
           "I hope they start in the right order"
           "No visibility into deployment status"

AFTER G2:  "Each component is an Application"
           "Sync waves control deployment order"
           "ArgoCD UI shows real-time status"

This is the difference between "manual deployment" and "declarative deployment."
```

**Now let's see how application deployment works...**

---

## Phase 1: Understanding Applications (30 min)

### ArgoCD Application Structure

**An Application defines:**
- **Source:** Where manifests are (Git repo + path)
- **Destination:** Where to deploy (cluster + namespace)
- **Sync Policy:** How to sync (auto/manual, prune, self-heal)

**Application Example:**
```yaml
Application:
  source:       # Git repo + path
  destination:  # Cluster + namespace
  syncPolicy:   # Auto-sync, prune, self-heal
```

### Sync Policies

**Manual Sync:**
- Require manual trigger (`argocd app sync`)
- Good for production (controlled deployments)

**Why manual sync for production?**
- **Control:** Require explicit approval before deployment
- **Safety:** Prevent accidental deployments from Git commits
- **Review:** Team can review changes before applying
- **Compliance:** Some organizations require manual approval for production

**Automated Sync:**
- Auto-sync on Git change
- Good for dev/staging (fast feedback)

**Why automated sync for dev/staging?**
- **Speed:** Fast feedback loop (see changes immediately)
- **Iteration:** Developers can test changes quickly
- **Efficiency:** No manual intervention needed for non-production
- **Learning:** See GitOps in action automatically

**Prune:**
- Delete resources not in Git
- Keeps cluster clean

**Why prune?**
- **Cleanliness:** Remove resources deleted from Git
- **Consistency:** Cluster exactly matches Git (no orphaned resources)
- **Cost:** Prevents unused resources from consuming resources
- **Safety:** Can disable for production if needed (prune: false)

**Self-heal:**
- Revert manual cluster changes
- Maintains Git as source of truth

**Why self-heal?**
- **Compliance:** Ensures cluster always matches Git (no configuration drift)
- **Reliability:** Prevents manual changes from causing issues
- **Audit:** All changes must go through Git (full audit trail)
- **Team discipline:** Enforces GitOps workflow (no manual kubectl)

### Health Checks

**ArgoCD monitors:**
- Deployment: Ready replicas vs desired
- Service: Endpoints available
- Pod: Running and ready
- Custom: Health check scripts

### Design Exercise: Application Dependencies

**Scenario:** You need to deploy H-Game with proper startup order.

**Question:** What's the correct deployment order?

**Think about:**
- Database must be ready first
- Redis must be ready second
- Backend depends on DB and Redis
- Frontend depends on Backend

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**Deployment Order:**

1. **Database (PostgreSQL)** - Must be ready first
2. **Redis** - Must be ready second
3. **Backend** - Depends on DB and Redis
4. **Frontend** - Depends on Backend

**Implementation:**
- Use sync waves (G4) for ordered deployment
- Or deploy sequentially (database → redis → backend → frontend)
- Health checks ensure readiness before next component

</details>

---

## Phase 2: Implementation (2.5 hours)

### Step 1: Structure Base Manifests

**Time: 30 min**

> **No backend here — already done in G1.** `base/backend/` (deployment, service, kustomization) was created in G1 Step 5 (Path B) or came with the starter clone (Path A). G2 Step 1 adds the remaining three components: database, Redis, and frontend.

> **Namespace:** Base manifests below use `namespace: h-game` as a default. Kustomize overlays (G3) rewrite this to `h-game-dev` or `h-game-staging`. **Always deploy via `overlays/dev`** — never apply `base/` directly to your cluster. Your production deployment from earlier sections stays in `h-game` untouched.

**Create database manifests:**
```yaml
# base/database/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: h-game
  labels:
    app: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_DB
          value: hgame
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        ports:
        - containerPort: 5432
          name: postgres
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 10Gi
```

```yaml
# base/database/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: h-game
  labels:
    app: postgres
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
    name: postgres
  type: ClusterIP
```

```yaml
# base/database/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game

resources:
- statefulset.yaml
- service.yaml
```

**Create Redis manifests:**
```yaml
# base/redis/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: h-game
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7
        ports:
        - containerPort: 6379
          name: redis
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
```

```yaml
# base/redis/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: h-game
  labels:
    app: redis
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
    name: redis
  type: ClusterIP
```

```yaml
# base/redis/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game

resources:
- deployment.yaml
- service.yaml
```

**Create frontend manifests:**
```yaml
# base/frontend/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: h-game
  labels:
    app: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: YOUR_ECR_REGISTRY/h-game-frontend:latest
        ports:
        - containerPort: 80
          name: http
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 200m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

```yaml
# base/frontend/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: h-game
  labels:
    app: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
    name: http
  type: ClusterIP
```

```yaml
# base/frontend/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: h-game

resources:
- deployment.yaml
- service.yaml
```

**Commit to Git:**
```bash
cd ~/projects/h-game-gitops
git add base/
git commit -m "feat: Add database, redis, and frontend base manifests"
git push origin main
```

---

### Step 2: Deploy Full Stack via Single Application

**Time: 30 min**

G2 adds database, Redis, and frontend to `base/`. Your G1 Application already points at `overlays/dev`, which includes all `base/` components. After committing the new manifests, ArgoCD syncs the full stack to `h-game-dev` in one operation.

**Verify your Application (from G1):**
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

**Commit base manifests and sync:**
```bash
cd ~/projects/h-game-gitops
git add base/
git commit -m "feat: Add database, redis, and frontend base manifests"
git push origin main

# If not already applied from G1:
kubectl apply -f argocd/applications/backend-dev.yaml

# Trigger sync (or wait for auto-sync)
argocd app sync backend-dev
```

---

### Step 3: Monitor Deployment

**Time: 20 min**

**View all applications:**
```bash
argocd app list
```

**Expected output:**
```
NAME          HEALTH    SYNC STATUS
backend-dev   Healthy   Synced
```

**View application details:**
```bash
argocd app get backend-dev
```

**View in ArgoCD UI:**
1. Open https://localhost:8080
2. View all applications
3. Click on each application to see resource tree
4. All should show green (Healthy and Synced)

**Check pods:**
```bash
kubectl get pods -n h-game-dev
```

**Expected output:**
```
NAME                        READY   STATUS    RESTARTS   AGE
backend-7d4b8c9f5-abc12    1/1     Running   0          5m
frontend-5f8d9c4b6-jkl78    1/1     Running   0          4m
postgres-0                  1/1     Running   0          6m
redis-9c4b6def-xyz34        1/1     Running   0          5m
```

---

## Phase 3: Validation (30 min)

### Test Complete Flow

**Test 1: Update Backend Image**

```bash
# 1. Update image tag in Git (via overlay)
cd ~/projects/h-game-gitops
vim overlays/dev/kustomization.yaml
# Change newTag: latest → v1.2.3 under h-game-backend

# 2. Commit and push
git commit -am "chore: Update backend image to v1.2.3"
git push origin main

# 3. Watch ArgoCD sync
argocd app wait backend-dev

# 4. Verify deployment
kubectl get deployment backend -n h-game-dev -o jsonpath='{.spec.template.spec.containers[0].image}'
# Should show: YOUR_ECR_REGISTRY/h-game-backend:v1.2.3
```

**Test 2: Scale Frontend**

```bash
# 1. Update replicas in Git (via overlay patch)
vim overlays/dev/kustomization.yaml
# Change frontend replicas patch: 1 → 2

# 2. Commit and push
git commit -am "scale: Increase frontend replicas to 2"
git push origin main

# 3. Watch ArgoCD sync
argocd app wait backend-dev

# 4. Verify scaling
kubectl get pods -n h-game-dev -l app=frontend
# Should show 2 frontend pods
```

**Test 3: Delete Resource from Git**

```bash
# 1. Remove redis from dev overlay
vim overlays/dev/kustomization.yaml
# Remove ../../base/redis from resources list

# 2. Commit and push
git commit -am "refactor: Remove redis from dev overlay"
git push origin main

# 3. Watch ArgoCD prune (with prune: true)
argocd app wait backend-dev

# 4. Verify resource deleted
kubectl get deployment redis -n h-game-dev
# Should show: Error from server (NotFound)
```

---

## Common Errors & Fixes

**Error: Application shows "Unknown" health**
```bash
# Check application events
argocd app get backend-dev --show-events

# Common causes:
# - Image pull errors (check ECR permissions)
# - Resource limits too low
# - Health checks failing
# - Postgres secret missing in h-game-dev

# Fix: Check pod logs
kubectl logs -n h-game-dev deployment/backend
```

**Error: Application stuck in "Syncing"**
```bash
# Check sync status
argocd app get backend-dev

# Common causes:
# - Resource conflicts
# - Permissions issues
# - Health checks timing out

# Fix: Check resource status
kubectl describe deployment backend -n h-game-dev
```

**Error: Application shows "OutOfSync" but sync doesn't happen**
```bash
# Check sync policy
argocd app get backend-dev

# If automated sync is disabled, sync manually:
argocd app sync backend-dev
```

---

## Key Takeaways

- One Application (`backend-dev`) deploys the full stack via `overlays/dev`
- Health checks ensure proper startup order
- Git commits automatically deploy changes
- ArgoCD UI shows real-time deployment status
- Prune policy keeps cluster clean

---

## Bridge to G3

Single environment works. Now let's handle dev, staging, and production with different configs using Kustomize overlays...

