# G5: Production GitOps Workflow (CI/CD Integration)

**Time:** 2-3 hours | **Cost:** Free

---

## Mission Brief

Integrate GitHub Actions (Section 7) with ArgoCD to create a complete CI/CD + GitOps workflow. CI builds and tests, ArgoCD deploys. Learn how to update GitOps repository from CI/CD pipeline and trigger automatic deployments.

**Outcomes:**
- Update GitOps repo from GitHub Actions
- Configure ArgoCD for automatic sync
- Add deployment annotations
- Understand CI/CD + GitOps separation
- Create complete automation pipeline

**Prerequisites:** G4 complete, Section 7 (P1-P4) complete, GitHub Actions workflow exists

**Where you are in the runbook:** This is the final step. After G5, pushing code to `humour-game-playbook` builds an image, updates `h-game-gitops`, and ArgoCD deploys automatically. See Section 9 Overview — **"Day-to-day GitOps workflow"**.

**Starter repo:** Your `h-game-gitops` repo (forked from **https://github.com/Osomudeya/h-game-gitops**) is what `gitops-update.yml` pushes image tags to. Set `YOUR_USERNAME` in the workflow to your GitHub username.

---

## The One Thing That Makes This Click

**CI/CD + GitOps = complete automation.** Just like a factory has both assembly line (CI/CD builds) and quality control (ArgoCD deploys), your workflow has both build automation and deployment automation working together.

**Without Integration:**
- CI builds images
- Manual deployment step
- No connection between build and deploy
- Hard to track what's deployed

**With Integration:**
- CI builds images and updates Git
- ArgoCD detects change and deploys
- Complete automation from code to cluster
- Full traceability (Git commit → deployment)

**In essence: CI/CD handles building, GitOps handles deploying. Together they create complete automation. Everything else (annotations, webhooks, notifications) is just polish.**

**The Mental Model Shift:**

```
BEFORE G5: "CI builds, I deploy manually"
           "No connection between build and deploy"
           "Hard to track what's running"

AFTER G5:  "CI builds and updates Git"
           "ArgoCD deploys automatically"
           "Complete automation pipeline"

This is the difference between "semi-automated" and "fully automated."
```

**Now let's see how CI/CD + GitOps integration works...**

---

## Phase 1: Understanding CI/CD + GitOps (30 min)

### CI/CD vs GitOps Separation

**CI/CD (GitHub Actions) does:**
- Build code
- Run tests
- Build Docker images
- Push images to ECR
- Update image tags in Git

**GitOps (ArgoCD) does:**
- Monitor Git for manifest changes
- Deploy to Kubernetes
- Health checks
- Rollback on failure

**Key Principle:** CI never touches Kubernetes. Only Git.

**Why this separation?**

**Security benefits:**
- **Least privilege:** CI/CD doesn't need cluster access (reduces attack surface)
- **Audit trail:** All deployments go through Git (full history)
- **Access control:** Only ArgoCD needs cluster access (single point of control)
- **Compliance:** Easier to meet security requirements (no CI credentials in cluster)

**Operational benefits:**
- **Separation of concerns:** CI builds, GitOps deploys (clear responsibilities)
- **Rollback:** Git revert is easier than CI/CD rollback
- **Visibility:** Git history shows all deployments (who, when, what)
- **Team workflow:** Developers use familiar Git workflows

**Reliability benefits:**
- **Resilience:** CI/CD can fail without affecting deployments (ArgoCD keeps monitoring)
- **Consistency:** All deployments go through same process (Git → ArgoCD)
- **Traceability:** Every deployment linked to Git commit (full audit trail)
- **Self-healing:** ArgoCD corrects drift even if CI/CD is down

### Design Exercise: Image Tag Strategy

**Scenario:** You need to tag images for GitOps deployment.

**Question:** What tagging strategy should you use?

**Think about:**
- Git SHA: `h-game-backend:a1b2c3d` (immutable)
- Semantic version: `h-game-backend:v1.2.3` (clean)
- Branch name: `h-game-backend:main-a1b2c3d` (both)

**Your answer:** _______________

<details>
<summary>Solution & Analysis</summary>

**Answer:**

**Recommended: Git SHA**

**Why Git SHA over semantic versioning?**
- **Immutability:** Each commit = unique tag (can't overwrite)
- **Traceability:** Tag directly links to Git commit (know exactly what code)
- **Simplicity:** No version management needed (Git handles it)
- **GitOps alignment:** Commit SHA in Git matches image tag (perfect sync)

**Why Git SHA over latest?**
- **Reproducibility:** Can always rebuild exact same image
- **Debugging:** Know exactly which code is running
- **Rollback:** Easy to rollback to specific commit
- **Safety:** Prevents accidental deployment of wrong code

**Why Git SHA over branch name?**
- **Uniqueness:** Branch names can change, SHAs are permanent
- **Accuracy:** SHA is exact commit, branch might have new commits
- **Production-ready:** Industry standard for production deployments
- **Audit:** Every deployment tied to specific commit (compliance)

**Alternative: Semantic Version**
- Cleaner tags (v1.2.3)
- Requires version management
- Good for releases

**Implementation:**
- CI builds: `h-game-backend:${{ github.sha }}`
- CI updates GitOps: `image: h-game-backend:${{ github.sha }}`
- ArgoCD deploys: Uses image from Git

</details>

---

## Phase 2: Implementation (2 hours)

### Step 0: Disable Direct kubectl Deploy (required)

**Time: 10 min**

Section 7's `.github/workflows/deploy.yml` runs `kubectl apply` directly to the cluster. If you add GitOps while that workflow still deploys, **two systems fight each other** — CI pushes changes, ArgoCD detects drift and reverts them.

**Choose one:**

- **Option A — GitOps only (recommended for Section 9):** Disable `deploy.yml`: GitHub → Actions → Deploy → ⋮ → Disable workflow. Or remove all `kubectl apply` / `kubectl set image` steps from the deploy jobs.
- **Option B — Keep both temporarily:** Change `deploy.yml` `on.push.branches` to exclude `main`, or add `paths-ignore` so it only runs on `k8s/**` changes. Let `gitops-update.yml` handle app deploys.

ArgoCD must be the **only** thing writing manifests to the cluster for GitOps to work.

---

### Step 1: Add GitOps CI/CD Workflow

**Time: 40 min**

**Before this step:** Create a GitHub Personal Access Token with `repo` scope and add it as a secret named `GITOPS_PAT` in the `humour-game-playbook` repo.

1. GitHub → Settings → Developer settings → Personal access tokens → Generate new token (classic)
2. Select the `repo` scope → Generate token → copy the token
3. Go to `humour-game-playbook` → Settings → Secrets and variables → Actions → New repository secret
4. Name: `GITOPS_PAT` → paste the token → Add secret

`GITHUB_TOKEN` will **not** work here — it is scoped to `humour-game-playbook` only and cannot push to `h-game-gitops`.

Create a **new** workflow file. Do **not** overwrite Section 7's `deploy.yml`.

```yaml
# .github/workflows/gitops-update.yml
name: Build and Update GitOps

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
      - 'frontend/**'

env:
  ECR_REGISTRY: ${{ secrets.ECR_REGISTRY }}
  AWS_REGION: us-east-1

jobs:
  build-and-update-gitops:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ env.AWS_REGION }}

    - name: Login to ECR
      uses: aws-actions/amazon-ecr-login@v2

    - name: Install kustomize
      uses: imranismail/setup-kustomize@v2

    - name: Build and push backend
      run: |
        docker build -t ${{ env.ECR_REGISTRY }}/h-game-backend:${{ github.sha }} ./backend
        docker push ${{ env.ECR_REGISTRY }}/h-game-backend:${{ github.sha }}

    - name: Build and push frontend
      run: |
        docker build -t ${{ env.ECR_REGISTRY }}/h-game-frontend:${{ github.sha }} ./frontend
        docker push ${{ env.ECR_REGISTRY }}/h-game-frontend:${{ github.sha }}

    - name: Update image tags in GitOps repo
      run: |
        git clone https://x-access-token:${{ secrets.GITOPS_PAT }}@github.com/YOUR_USERNAME/h-game-gitops.git
        cd h-game-gitops/overlays/dev

        # Image names must match kustomization.yaml: h-game-backend, h-game-frontend
        kustomize edit set image h-game-backend=${{ env.ECR_REGISTRY }}/h-game-backend:${{ github.sha }}
        kustomize edit set image h-game-frontend=${{ env.ECR_REGISTRY }}/h-game-frontend:${{ github.sha }}

        git config user.name "GitHub Actions"
        git config user.email "actions@github.com"
        git add .
        git commit -m "chore: Update images to ${{ github.sha }} [skip ci]"
        git push origin main
```

**Add to `humour-game-playbook` repo:**
1. Create the `GITOPS_PAT` secret (steps above)
2. Create `.github/workflows/gitops-update.yml` with the content above
3. Replace `YOUR_USERNAME` with your GitHub username

> **Learning vs production:** This workflow updates `overlays/dev` (deploys to `h-game-dev`). Do not point CI at `overlays/production` until you have migrated your live `h-game` namespace off manual deploys.

---

### Step 2: Configure ArgoCD for Webhooks (Optional)

**Time: 20 min**

**Enable GitHub webhook in ArgoCD:**
```bash
# Get ArgoCD webhook URL
argocd app get backend-dev --output json | jq .status.sync.webhookURL
```

**Add webhook in GitHub:**
1. Go to h-game-gitops repo → Settings → Webhooks
2. Add webhook:
   - URL: `https://argocd.your-domain.com/api/webhook` (or use port-forward)
   - Content type: `application/json`
   - Events: Push events
3. Save

**Note:** Webhooks require ArgoCD to be accessible from internet. For learning, auto-sync (every 3 minutes) is sufficient.

---

### Step 3: Add Deployment Annotations (optional)

**Time: 30 min**

Track which Git commit triggered each deployment. Add this step to `gitops-update.yml` **after** the `kustomize edit set image` commands:

```yaml
    - name: Add deployment annotations
      run: |
        cd h-game-gitops/overlays/dev
        # Match field names, not placeholder values — works on every CI run
        sed -i "s|gitCommit:.*|gitCommit: ${{ github.sha }}|g" deployment-annotations.yaml
        sed -i "s|deployedAt:.*|deployedAt: $(date -u +"%Y-%m-%dT%H:%M:%SZ")|g" deployment-annotations.yaml
        sed -i "s|deployedBy:.*|deployedBy: ${{ github.actor }}|g" deployment-annotations.yaml
        git add deployment-annotations.yaml
```

Create the annotation patch file in your GitOps repo:

```yaml
# overlays/dev/deployment-annotations.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  template:
    metadata:
      annotations:
        gitCommit: PLACEHOLDER
        deployedAt: PLACEHOLDER
        deployedBy: PLACEHOLDER
```

Reference it from `overlays/dev/kustomization.yaml`:

```yaml
patches:
- path: deployment-annotations.yaml
```

> **Note:** `sed -i` on Ubuntu (GitHub Actions) works as shown. On macOS locally, use `sed -i '' "s|..."`. The `sed` patterns match field names (`gitCommit:`), so they update correctly on every run — not just the first.

---

### Step 4: Add Sync Status Notifications (Optional)

**Time: 20 min**

**Configure ArgoCD notifications:**
```yaml
# argocd/notifications/config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  # Slack service configuration
  service.slack: |
    token: $slack-token  # Slack bot token (from Slack app settings)
  
  # Template for sync success notification
  template.app-sync-succeeded: |
    message: |
      Application {{.app.metadata.name}} sync succeeded.
      Revision: {{.app.status.sync.revision}}  # Git commit SHA
      Author: {{(call .repo.GetCommitMetadata .app.status.sync.revision).Author}}  # Git commit author
  
  # Trigger: Send notification when sync succeeds
  trigger.on-sync-succeeded: |
    - when: app.status.operationState.phase in ['Succeeded']  # Only on success
      send: [app-sync-succeeded]  # Use the template defined above
```

**Apply config:**
```bash
kubectl apply -f argocd/notifications/config.yaml
```

**Note:** Notifications require Slack webhook or other notification service. Optional for learning.

---

### Step 5: Verify Complete Workflow

**Time: 10 min**

**Test complete workflow:**
```bash
# 1. Make code change
cd ~/projects/H-Game
vim backend/src/server.js
# Add console.log("Deployed via GitOps!")

# 2. Commit and push
git commit -am "feat: Add GitOps deployment log"
git push origin main

# 3. Watch CI/CD build (GitHub Actions)
# - Builds image
# - Pushes to ECR
# - Updates GitOps repo

# 4. Watch ArgoCD sync
argocd app wait backend-dev --health --timeout 300

# 5. Verify deployment
kubectl logs -n h-game-dev deployment/backend | grep "GitOps"
# Should see: "Deployed via GitOps!"
```

---

## Phase 3: Validation (30 min)

### Test Complete Workflow

**Test 1: Code Change Triggers Deployment**

```bash
# 1. Make code change
cd ~/projects/H-Game
echo "console.log('GitOps deployment');" >> backend/src/server.js

# 2. Commit and push
git commit -am "test: Add GitOps log"
git push origin main

# 3. Watch GitHub Actions
# - Build job runs
# - Images pushed to ECR
# - GitOps repo updated

# 4. Watch ArgoCD
argocd app wait backend-dev

# 5. Verify deployment
kubectl get pods -n h-game-dev -l app=backend
# Should show new pods with updated image

# 6. Check deployment annotations (if Step 3 enabled)
kubectl get deployment backend -n h-game-dev -o yaml | grep -E "gitCommit|deployedAt|deployedBy"
# Should show gitCommit, deployedAt, deployedBy
```

**Expected result:**
- GitHub Actions builds and pushes images
- GitOps repo updated with new image tags
- ArgoCD detects change and syncs
- New deployment with annotations visible

---

### Test 2: Verify Metrics Integration

```bash
# 1. Check Prometheus (Section 8) sees new deployment
# Port-forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090

# 2. Query for backend pods
curl "http://localhost:9090/api/v1/query?query=up{job=\"h-game-backend\"}"

# 3. Check Grafana shows annotation
# Open Grafana → Annotations
# Deployment annotation should appear at time of sync
```

**Expected result:**
- Prometheus scrapes new backend pods
- Grafana shows deployment annotation
- Metrics reflect new deployment

---

### Test 3: Check Full Audit Trail

```bash
# 1. Git history shows all deployments
cd ~/projects/h-game-gitops
git log --oneline

# 2. Each commit is a deployment
# Format: "chore: Update images to <sha>"

# 3. View specific deployment
git show <commit-sha>
# Shows image tag changes

# 4. Check ArgoCD history
argocd app history backend-production
# Shows sync history with Git commits
```

**Expected result:**
- Git history shows every deployment
- Each commit links to code change
- ArgoCD history shows sync events
- Full traceability from code to cluster

---

## Common Errors & Fixes

**Error: GitOps repo update fails (403 on git push)**
```bash
# GITHUB_TOKEN cannot push to a different repo — use GITOPS_PAT instead

# Common issues:
# - GITOPS_PAT secret missing or expired
# - Token missing repo scope
# - YOUR_USERNAME not replaced in clone URL
# - Branch protection rules on h-game-gitops

# Fix: Create a new PAT with repo scope, update GITOPS_PAT secret
# GitHub → Settings → Developer settings → Personal access tokens
```

**Error: kustomize: command not found**
```bash
# kustomize is not pre-installed on GitHub Actions runners
# kubectl kustomize renders output but does not support "edit"

# Fix: Add the Install kustomize step (imranismail/setup-kustomize@v2) before image updates
```

**Error: Kustomize edit fails**
```bash
# Check kustomize is installed
which kustomize

# Install if missing:
# Mac: brew install kustomize
# Linux: curl -s https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh | bash

# Or use kubectl kustomize:
kubectl kustomize overlays/production
```

**Error: ArgoCD doesn't sync after Git update**
```bash
# Check auto-sync is enabled
argocd app get backend-production | grep "Sync Policy"

# Common issues:
# - Auto-sync disabled
# - Sync policy set to manual
# - Application not watching correct branch

# Fix: Enable auto-sync
argocd app set backend-production --sync-policy automated
```

**Error: Image pull fails after GitOps update**
```bash
# Check image exists in ECR
aws ecr describe-images --repository-name h-game-backend --image-ids imageTag=$GIT_SHA

# Common issues:
# - Image not pushed to ECR
# - Wrong image tag
# - ECR permissions

# Fix: Verify image in ECR and check IAM permissions
```

---

## Key Takeaways

- CI/CD builds images and updates Git
- ArgoCD monitors Git and deploys to cluster
- Clear separation of concerns (CI builds, GitOps deploys)
- Full audit trail in Git history
- Deployment annotations link code to cluster

---

## Section 9 Complete

**What You Built:**
- ArgoCD installation and GitOps fundamentals (G1)
- Complete application deployment (G2)
- Multi-environment strategy (G3)
- Advanced patterns (sync waves, hooks, rollback) (G4)
- CI/CD + GitOps integration (G5)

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

**Production Benefits:**
- Git as single source of truth
- Full audit trail (who deployed what, when)
- Easy rollback (Git revert)
- Self-healing (drift correction)
- Multi-environment management
- Secure (no kubectl access needed for CI)

**Next:** Extend the platform — hub-and-spoke multi-cluster, Argo Rollouts, OPA policy, or migrate production to full GitOps.
