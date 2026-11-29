# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy & Helm

Task Session 3 & 4 of the Kubernetes course (MLOps MENA community).

In this task the Task 2 stack (FastAPI guestbook + MySQL) was grown into a replicated setup and packaged as **one Helm chart**:

- MySQL is split into **`mysql-write`** (1 replica, takes the writes) and **`mysql-read`** (2 replicas, take the reads). The read servers copy every change from the write server (replication).
- New images tagged **`task3`** (`webapp-api:task3`, `webapp-mysql:task3`). The app sends writes and reads to different Services, so it uses a new ConfigMap.
- The whole stack is deployed by a new cluster user, **`dev-user`**, who has rights only in the `webapp-stack` namespace (plus PVs).
- A **NetworkPolicy** opens MySQL port 3306 only to the app and to the MySQL Pods themselves.
- Everything is installed with `helm install` as release **`webapp`**.

```mermaid
flowchart LR
    U[dev-user] -- helm install --> K[("Cluster")]
    I[Ingress webapp-ingress] --> A[webapp-api x2]
    A -- writes --> W[mysql-write x1]
    A -- reads --> R[mysql-read x2]
    W -- replication --> R
    W --- V[("mysql-pvc, folder write")]
    R --- V2[("mysql-pvc, folder read/POD_NAME")]
```

---

## Environment

| Item | Value |
|------|-------|
| Cluster | local **minikube**, 3 nodes (`minikube`, `minikube-m02`, `minikube-m03`), Calico, ingress-nginx |
| Helm | v4.3.2 (the task requires v3+) |
| Shell | Git Bash on Windows (see [Troubleshooting](#troubleshooting)) |
| Images | `webapp-api:task3`, `webapp-mysql:task3`, built from this folder and loaded with `minikube image load`  |

## Repository layout

```
Task-3/
├── README.md
├── screenshots/            evidence for the verification checks
├── mysql/                  (image webapp-mysql:task3)
├── webapp/                 (image webapp-api:task3)
├── rbac/
│   ├── csr.yaml.template   CertificateSigningRequest for dev-user
│   └── rbac.yaml           Role, RoleBinding, ClusterRole, ClusterRoleBinding
└── webapp-stack/           the Helm chart
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── secret.yaml            mysql-secret
        ├── configmap.yaml         webapp-config
        ├── pv.yaml / pvc.yaml     mysql-pv / mysql-pvc
        ├── mysql-write.yaml       Deployment + Service
        ├── mysql-read.yaml        Deployment + Service
        ├── webapp-api.yaml        Deployment + Service
        ├── networkpolicy.yaml     mysql-allow-app
        ├── ingress.yaml           webapp-ingress
        └── NOTES.txt
```

`dev-user.key`, `dev-user.crt` and `dev-user.csr` are **not** committed (they are in `.gitignore`).

---

## What was done

### 1. Prepare the cluster (admin)

Started the cluster, checked Calico, and removed the Task 2 objects and the old MySQL data (Helm can't take over objects it didn't create, and the write server must start empty). The namespace and the Task 2 YAML files were kept.

```bash
minikube start
kubectl get pods -n kube-system -l k8s-app=calico-node
kubectl config use-context minikube
kubectl delete -n webapp-stack ingress/webapp-ingress deploy/webapp-api deploy/mysql \
  svc/webapp-api svc/mysql configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
MSYS_NO_PATHCONV=1 minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
```

### 2. Build and load the `task3` images

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls
```

One change was needed in `mysql/Dockerfile` when building on Windows: the init script `01-setup.sh` had to be made non-executable inside the image (`RUN chmod a-x /docker-entrypoint-initdb.d/*.sh`). See [Troubleshooting](#troubleshooting).

### 3. Create the user `dev-user`

A private key and a signing request with `CN=dev-user` (user) and `O=webapp-devs` (group), a `CertificateSigningRequest` signed by the cluster CA, approved by the admin:

```bash
openssl genrsa -out dev-user.key 2048
MSYS_NO_PATHCONV=1 openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=webapp-devs"
sed "s|__BASE64_CSR__|$(base64 < dev-user.csr | tr -d '\n')|" rbac/csr.yaml.template > rbac/csr.yaml
kubectl apply -f rbac/csr.yaml
kubectl certificate approve dev-user
kubectl get csr
kubectl get csr dev-user -o jsonpath='{.status.certificate}' | base64 -d > dev-user.crt
```

```
NAME       AGE   SIGNERNAME                            REQUESTOR       REQUESTEDDURATION   CONDITION
dev-user   12s   kubernetes.io/kube-apiserver-client   minikube-user   <none>              Approved,Issued
```

### 4. Give the user rights (admin)

`rbac/rbac.yaml` creates:

| Object | Name | What it gives |
|--------|------|---------------|
| Role | `webapp-developer` (in `webapp-stack`) | all verbs on pods, services, configmaps, secrets, PVCs; deployments and replicasets; networkpolicies and ingresses. `get` on `pods/log`; `get`, `create` on `pods/exec`, `pods/attach`, `pods/portforward`; `get`, `list`, `watch` on events and endpoints |
| RoleBinding | `webapp-developer-binding` | binds the Role to `User dev-user` |
| ClusterRole | `pv-manager` | all verbs on `persistentvolumes` (PVs have no namespace) |
| ClusterRoleBinding | `pv-manager-binding` | binds the ClusterRole to `User dev-user` |

Helm saves each release as a Secret, which is why `dev-user` needs rights on Secrets.

```bash
kubectl apply -f rbac/rbac.yaml
kubectl auth can-i create deployments -n webapp-stack --as dev-user   # yes
kubectl auth can-i create persistentvolumes --as dev-user              # yes
kubectl auth can-i get nodes --as dev-user                             # no
```

### 5. Add the user to the kubeconfig

```bash
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl config set-cluster k8s-lab --server=$SERVER --certificate-authority=$HOME/.minikube/ca.crt --embed-certs=true
kubectl config set-credentials dev-user --client-certificate=dev-user.crt --client-key=dev-user.key --embed-certs=true
kubectl config set-context dev-user@k8s-lab --cluster=k8s-lab --user=dev-user --namespace=webapp-stack
kubectl config use-context dev-user@k8s-lab
kubectl auth whoami
```

From here on all commands run as `dev-user`; the `minikube` context is used only for admin steps.

### 6-11. The manifests (as chart templates)

The manifests were written from the Task 2 files and live directly in `webapp-stack/templates/`. They were never applied by hand; Helm creates them in step 13.

| Resource | Details |
|----------|---------|
| **Secret** `mysql-secret` | keys `root-password`, `app-user`, `app-password` (from Task 2) and the new `replication-password` |
| **ConfigMap** `webapp-config` | `MYSQL_HOST` removed; `MYSQL_WRITE_HOST: mysql-write` and `MYSQL_READ_HOST: mysql-read` added; `APP_TITLE`, `APP_ENV`, `MYSQL_PORT`, `MYSQL_DATABASE` kept |
| **PV / PVC** | `mysql-pv` (2Gi, `hostPath` `/data/webapp-mysql`, `nodeAffinity` to `minikube-m02`) and `mysql-pvc`. All three MySQL Pods share this folder, so `nodeAffinity` puts them on `minikube-m02` |
| **`mysql-write`** | 1 replica, `strategy: Recreate`, labels `app: mysql, role: write`, `MYSQL_ROLE=source`; mounts the PVC with `subPath: write`. The Service selects `role: write` too |
| **`mysql-read`** | 2 replicas, labels `app: mysql, role: read`, `MYSQL_ROLE=replica`, `MYSQL_SOURCE_HOST=mysql-write`; `POD_NAME` and `POD_IP` come from the Pod (Downward API); mounts the PVC with `subPathExpr: read/$(POD_NAME)`, so every Pod gets its own folder |
| **`webapp-api`** | image `webapp-api:task3`, 2 replicas, `envFrom` the ConfigMap, DB user and password from the Secret; Service and Ingress `webapp-ingress` as in Task 2 |
| **NetworkPolicy** `mysql-allow-app` | selects `app: mysql`, `policyTypes: [Ingress]`; allows TCP 3306 from Pods with `app: webapp-api` **or** `app: mysql` (the second one is needed for replication) |

### 12. The Helm chart

```bash
helm create webapp-stack      # sample templates deleted, own files added
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack
```

Main values in `values.yaml`:

| Value | Default |
|-------|---------|
| `app.replicaCount` / `mysql.write.replicaCount` / `mysql.read.replicaCount` | `2` / `1` / `2` |
| `app.image`, `mysql.write.image`, `mysql.read.image` | `webapp-api:task3`, `webapp-mysql:task3`, `webapp-mysql:task3` |
| `storage.pv.size` / `storage.pvc.size` | `2Gi` / `2Gi` |
| `mysql.auth.*` | database, user and passwords (same as in Task 2) |

The namespace is not part of the chart: templates use `{{ .Release.Namespace }}`.

### 13. Install as `dev-user`

```bash
kubectl config current-context        # dev-user@k8s-lab
helm install webapp ./webapp-stack -n webapp-stack
kubectl get pods -n webapp-stack -w
```

```
NAME                          READY   STATUS    RESTARTS   AGE
mysql-read-548f884748-tdcf9   0/1     Running   0          8s
mysql-read-548f884748-ztqx2   0/1     Running   0          8s
mysql-write-c55767cdb-7g8lx   0/1     Running   0          8s
webapp-api-7f8d8cc645-7wxfl   1/1     Running   0          8s
webapp-api-7f8d8cc645-hqzs6   1/1     Running   0          8s
mysql-read-548f884748-tdcf9   1/1     Running   0          21s
mysql-write-c55767cdb-7g8lx   1/1     Running   0          21s
mysql-read-548f884748-ztqx2   1/1     Running   0          21s
```

The app is opened through the Ingress. `dev-user` can't port-forward in `ingress-nginx`, so this one command uses the admin context:

```bash
kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

![App page](screenshots/00-app-page.png)

The page shows the app Pod, the image version `task3`, the environment from the ConfigMap, and which server handled the write and the read.

---

## Verification

Run as `dev-user` unless the row says **admin**.

### 1. Identity

```bash
kubectl auth whoami
```

![whoami](screenshots/01-whoami.png)

The user is `dev-user` in the group `webapp-devs`.

### 2. Rights inside the namespace

```bash
kubectl auth can-i create ingresses -n webapp-stack
kubectl auth can-i create persistentvolumes
```

![can-i ingresses](screenshots/02a-can-i-ingress.png)
![can-i persistentvolumes](screenshots/02b-can-i-pv.png)

Both answers are `yes`.

### 3. No rights outside

```bash
kubectl get nodes
```

![nodes forbidden](screenshots/03-nodes-forbidden.png)

`Forbidden`: `dev-user` can't list nodes.

### 4. Helm release

```bash
helm list -n webapp-stack
```

![helm list](screenshots/04-helm-list.png)

Release `webapp`, chart `webapp-stack-0.1.0`, app version `task3`, status `deployed`.

### 5. Objects

```bash
kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack
```

![objects](screenshots/05-objects.png)

3 Deployments (`mysql-read`, `mysql-write`, `webapp-api`) and 3 Services (`mysql-read`, `mysql-write`, `webapp-api`).

### 6. Replicas and images

```bash
kubectl get deploy -n webapp-stack -o wide
```

![deployments](screenshots/06-deployments-wide.png)

`mysql-read` 2/2, `mysql-write` 1/1, `webapp-api` 2/2, all with the `task3` images and the selectors `role=read` / `role=write`.

### 7. Data folders (admin)

```bash
MSYS_NO_PATHCONV=1 minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read
```

![data folders](screenshots/07-data-folders.png)

The volume holds `read` and `write`; `read/` has one folder per read Pod.

### 8. Replication

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'
```

![replica status](screenshots/08-replica-status.png)

The read server follows `mysql-write` as user `repl`: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`.

### 9. The replica is read-only

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE test"'
```

![super-read-only](screenshots/09-read-only.png)

`ERROR 1290 ... --super-read-only`.

### 10. App configuration

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- env
```

![app env](screenshots/10-app-env.png)

The app has `MYSQL_WRITE_HOST=mysql-write` and `MYSQL_READ_HOST=mysql-read`, and no `MYSQL_HOST`.

### 11. App info

```bash
curl http://localhost:8080/api/info
```

![api info](screenshots/11-api-info.png)

`"version": "task3"`, `write_db` with `read_only: 0` (`mysql-write-...`) and `read_db` with `read_only: 1` (`mysql-read-...`).

### 12. Write and read

```bash
curl -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{"author":"student","content":"hello"}'
curl http://localhost:8080/api/messages
```

![POST message](screenshots/12a-post-message.png)
![GET messages](screenshots/12b-get-messages.png)

The write went to `mysql-write-c55767cdb-7g8lx`; the read was served by `mysql-read-548f884748-tdcf9` and returns the new message, so replication works end to end.

### 13. The app reaches MySQL

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"
```

![app to mysql](screenshots/13-app-reaches-mysql.png)

### 14. Other Pods are blocked

```bash
kubectl run nettest -n webapp-stack --rm -it --restart=Never --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306
```

![blocked](screenshots/14-networkpolicy-blocked.png)

`Connection timed out`: a Pod without the label `app: webapp-api` or `app: mysql` can't reach MySQL. Check 13 shows the app Pod can.

### 15. Helm values

```bash
helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3
kubectl get deploy webapp-api -n webapp-stack
```

![3 replicas](screenshots/15-helm-upgrade-3of3.png)

`webapp-api` goes to `3/3`. The value name in this chart is `app.replicaCount`. The change is undone with `helm rollback webapp 1 -n webapp-stack`.

---

## Troubleshooting

**1. `Access denied for user 'webapp'` and "Database not ready yet"**

After the first install, the app page showed error 1045 for both the write and the read server. The previous logs of `mysql-write` showed:

```
01-setup.sh: line 12: mysql_note: command not found
01-setup.sh: line 13: docker_process_sql: command not found
```

and `SELECT user,host FROM mysql.user` listed no `webapp` and no `repl` user. The init script `01-setup.sh` uses helper functions that exist only when the MySQL entrypoint *sources* the script, and it does that only for files that are **not executable**. Files built on Windows are marked executable, so the script ran as a separate process and failed.

Fix: `RUN chmod a-x /docker-entrypoint-initdb.d/*.sh` in `mysql/Dockerfile`, rebuild and reload the image, wipe `/data/webapp-mysql` and reinstall. Afterwards the log shows `sourcing /docker-entrypoint-initdb.d/01-setup.sh`, the users `webapp` and `repl` and the database `webapp` exist, and replication runs.

**2. Git Bash rewrites paths that start with `/`**

`kubectl exec ... -- ls /docker-entrypoint-initdb.d/` failed with `C:/Program Files/Git/docker-entrypoint-initdb.d/: No such file or directory`. Put `MSYS_NO_PATHCONV=1` in front of every command that passes a `/path` (for example `minikube ssh ... rm -rf /data/webapp-mysql` and check 7).

**3. A read replica may restart once**

A replica that starts before `mysql-write` is ready retries by itself, as the task says. When the final install was watched, all Pods showed `RESTARTS 0`.

---
