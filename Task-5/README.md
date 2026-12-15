# Task Session 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## GitOps Repository
- **GitOps Repo:** [webapp-gitops](https://github.com/NourHassan5678/webapp-gitops)

## What Was Done

1. **Built & Loaded `webapp-api:task5`:**
   - Built the updated FastAPI image (`webapp-api:task5`) from `webapp/` and loaded it into Minikube alongside `webapp-api:task3` and `webapp-mysql:task3`.

2. **Added Health Probes (`charts/webapp-stack/`):**
   - `webapp-api`: added `startupProbe` (`/health`), `livenessProbe` (`/health`), and `readinessProbe` (`{{ .Values.app.readinessPath }}`).
   - `mysql-write` & `mysql-read`: added `exec` `startupProbe` (`mysqladmin ping`), `livenessProbe` (`mysqladmin ping`), and `readinessProbe` (`SELECT 1`).

3. **Configured Zero-Downtime Rollouts & Graceful Shutdown:**
   - Set `RollingUpdate` strategy with `maxSurge: 1` and `maxUnavailable: 0`.
   - Added `terminationGracePeriodSeconds: 30`, a `preStop` hook (`sleep 5`), and `APP_VERSION` env var.

4. **Added PodDisruptionBudget:**
   - Created `templates/pdb.yaml` (`PodDisruptionBudget` `webapp-api` with `minAvailable: 1`).

5. **GitOps Deployment with Argo CD:**
   - Moved the chart into `webapp-gitops` with `environments/dev/values.yaml` starting on `task3` (`/health`).
   - Uninstalled the Task 3 Helm release while preserving the `webapp-stack` namespace and MySQL data on `minikube-m02`.
   - Installed Argo CD (`argo/argo-cd` v10.20.12) and applied `argocd/application.yaml` with `prune: true` and `selfHeal: true`.

6. **Verified Zero-Downtime Release, Self-Heal, Rollback & Node Drain:**
   - Updated `environments/dev/values.yaml` to `tag: task5` and `readinessPath: /ready` and pushed to Git while a `curl` loop continuously hit `/api/info` with zero failed requests.
   - Tested Argo CD self-heal by scaling `webapp-api` to 5 replicas; Argo CD immediately reverted it to 2.
   - Tested rollback with `git revert` back to `task3`, then re-released `task5`.
   - Drained `minikube-m03`; `webapp-api` pods rescheduled onto `minikube` and `minikube-m02` with zero downtime, then uncordoned `minikube-m03`.

---

## Screenshots

### 1. Argo CD UI (`Healthy` & `Synced`)
![whoami](images/1.png)

### 2. Zero-Downtime Release Loop (`task3` → `task5`)
![whoami](images/7.png)

### 3. Argo CD Self-Heal (Manual Scale to 5 → Reverted to 2/2)
![whoami](images/2.png)
![whoami](images/3.png)

### 4. Node Drain (`minikube-m03`) Without Downtime
![whoami](images/4.png)
![whoami](images/5.png)
![whoami](images/6.png)