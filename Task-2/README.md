# Task 2: FastAPI + MySQL on Kubernetes with PV/PVC, ConfigMap, Secret & Ingress

## Description

This task deploys a **FastAPI guestbook** app backed by **one MySQL server** on a local multi-node minikube cluster:

- MySQL stores its data on a **2Gi `hostPath` PersistentVolume** bound to a PersistentVolumeClaim. The PV is pinned to the worker node `minikube-m02` with `nodeAffinity`.
- Application settings are in the ConfigMap `webapp-config`, and the MySQL credentials are in the Secret `mysql-secret`.
- The 2-replica `webapp-api` Deployment is exposed through an **NGINX Ingress** on path `/`.
- Final check: the MySQL Pod is deleted to verify that the submitted message survives the restart.

The `webapp/` and `mysql/` folders (source and Dockerfiles) are provided by the instructor and were built **without changes**.

## Architecture

```
Browser -> Ingress Controller -> Ingress webapp-ingress -> Service webapp-api (80 -> 8000) -> 2 app Pods
                                                                                                |
                                                          Service mysql (3306) <----------------+
                                                                |
                                                          MySQL Pod -> PVC mysql-pvc -> PV mysql-pv (hostPath /data/webapp-mysql on minikube-m02)
```

All objects are in the namespace `webapp-stack`, except the PV (cluster-scoped).

## Environment

- Windows, Git Bash
- minikube with the Docker driver, **3 nodes** (`minikube`, `minikube-m02`, `minikube-m03`), Kubernetes v1.37.0
- Ingress controller: minikube `ingress` addon (NGINX)

## Files

| File | Content |
|------|---------|
| `webapp/` | Provided FastAPI app + `Dockerfile` (image `webapp-api:task2`) |
| `mysql/` | Provided MySQL 8.4 `Dockerfile`, config, schema and init script (image `webapp-mysql:task2`) |
| `01-namespace.yaml` | Namespace `webapp-stack` |
| `02-secret.yaml` | Secret `mysql-secret` (`root-password`, `app-user`, `app-password`) |
| `03-configmap.yaml` | ConfigMap `webapp-config` (`APP_TITLE`, `APP_ENV`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`) |
| `04-storage.yaml` | PV `mysql-pv` (2Gi, `hostPath`, `nodeAffinity` to `minikube-m02`) and PVC `mysql-pvc` |
| `05-mysql.yaml` | Deployment `mysql` (1 replica, `Recreate`) and Service `mysql` |
| `06-webapp.yaml` | Deployment `webapp-api` (2 replicas) and Service `webapp-api` |
| `07-ingress.yaml` | Ingress `webapp-ingress` (class `nginx`, path `/`) |

## Steps

### 1. Start the cluster

```bash
minikube start --driver=docker --nodes 3
kubectl get nodes
```

![Nodes](screenshots/01-nodes.png)

### 2. Build the images and load them into minikube

```bash
docker build -t webapp-api:task2 ./webapp
docker build -t webapp-mysql:task2 ./mysql
minikube image load webapp-api:task2
minikube image load webapp-mysql:task2
minikube image ls | grep webapp
```

![Images loaded in minikube](screenshots/02-images-loaded.png)

**Windows note:** the MySQL init script must not be executable, so that the MySQL entrypoint sources it instead of running it. `chmod -x` has no effect on Windows, so the permission was removed with one extra layer on top of the built image. The provided Dockerfile and files were not modified:

```bash
docker tag webapp-mysql:task2 webapp-mysql:raw
printf 'FROM webapp-mysql:raw\nRUN chmod -x /docker-entrypoint-initdb.d/01-setup.sh\n' | docker build -t webapp-mysql:task2 -
minikube image rm docker.io/library/webapp-mysql:task2
minikube image load webapp-mysql:task2
```

### 3. Namespace, Secret and ConfigMap

```bash
kubectl apply -f 01-namespace.yaml
kubectl apply -f 02-secret.yaml -f 03-configmap.yaml
```

![Secret and ConfigMap](screenshots/03-secret-configmap.png)

The Secret has 3 keys and the ConfigMap has 5 keys.

### 4. PV and PVC

```bash
kubectl apply -f 04-storage.yaml
kubectl get pv mysql-pv
kubectl get pvc mysql-pvc -n webapp-stack
```

![PV and PVC bound](screenshots/04-pv-pvc-bound.png)

`mysql-pv` is `Bound` to `webapp-stack/mysql-pvc` (2Gi, `RWO`, reclaim policy `Retain`, storage class `manual`).

### 5. MySQL Deployment and Service

```bash
kubectl apply -f 05-mysql.yaml
kubectl logs deploy/mysql -n webapp-stack
```

![MySQL logs](screenshots/06-mysql-logs.png)

The MySQL server is ready for connections on port 3306.

### 6. App Deployment and Service

```bash
kubectl apply -f 06-webapp.yaml
kubectl get deploy -n webapp-stack
kubectl get pods -n webapp-stack -o wide
```

![Deployments and Pods](screenshots/05-deployments-pods.png)

`mysql` is `1/1` and `webapp-api` is `2/2`. The MySQL Pod runs on `minikube-m02`, the node the PV is pinned to. The two app Pods run on `minikube-m02` and `minikube-m03`.

Environment seen by the app container:

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- env | grep -E "APP_|MYSQL_"
```

![App environment](screenshots/07-app-env.png)

`MYSQL_PORT=3306` comes from the ConfigMap. Kubernetes also injects Service variables such as `MYSQL_PORT_3306_TCP=tcp://...`, but the ConfigMap value is what the app reads for `MYSQL_PORT`. The password shown is the lab value given in the task.

### 7. Ingress controller and Ingress

```bash
minikube addons enable ingress
kubectl apply -f 07-ingress.yaml
kubectl get ingress webapp-ingress -n webapp-stack
kubectl get pods -n ingress-nginx
```

![Ingress](screenshots/09-ingress.png)

The Ingress has class `nginx` and an address assigned. The controller Pod is `Running`, and the two `admission` Pods are `Completed` (one-time setup jobs).

### 8. Access through the Ingress

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

The port-forward runs in a second terminal and targets the Ingress controller, so all requests below go through the Ingress.

`/api/info`:

```bash
curl http://localhost:8080/api/info
```

![/api/info through the Ingress](screenshots/10-api-info.png)

The response shows `version: task2`, the title from the ConfigMap, `environment: dev`, `db_host: mysql` and the MySQL Pod name.

`/api/messages`:

```bash
curl http://localhost:8080/api/messages
```

![/api/messages through the Ingress](screenshots/11-api-messages.png)

The two default messages created by the MySQL init script are returned. They are also visible directly in the database:

```bash
kubectl exec -n webapp-stack deploy/mysql -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT * FROM webapp.messages"'
```

![Default data in MySQL](screenshots/08-default-data.png)

## Data persistence after a Pod restart

### Before: write a message

```bash
curl -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{"author":"nour","content":"persistence test"}'
curl http://localhost:8080/api/messages
kubectl get pods -n webapp-stack -l app=mysql
```

![Message written, before the restart](screenshots/12-post-message-before.png)

The message gets `id: 3` and is written to the MySQL Pod `mysql-6775b66bf6-bz9rr`.

![Browser before the restart](screenshots/13-browser-before.png)

### Delete the MySQL Pod

```bash
kubectl delete pod -n webapp-stack -l app=mysql
kubectl get pods -n webapp-stack -l app=mysql -w
```

![MySQL Pod deleted and recreated](screenshots/14-delete-mysql-pod.png)

The Deployment creates a new Pod (`mysql-6775b66bf6-vlf8t`), which becomes `1/1 Running` about 20 seconds later.

### After: the data is still there

```bash
kubectl get pods -n webapp-stack -l app=mysql
curl http://localhost:8080/api/messages
```

![API after the restart](screenshots/15-after-restart-api.png)

The `served_by` field now shows the new Pod `mysql-6775b66bf6-vlf8t`, and the message `persistence test` (id 3) is still returned together with the two default messages.

![Browser after the restart](screenshots/16-browser-after.png)

The page shows the new MySQL server name and the message `nour: persistence test`. This works because MySQL stores its data in `/var/lib/mysql`, which is mounted from `mysql-pvc` and backed by the `hostPath` volume on `minikube-m02`, not from the container's own filesystem. The PV's `nodeAffinity` keeps MySQL Pods on that node.

The app Pod name differs between the two browser screenshots (`webapp-api-5f69dc9776-9cmtx` before, `webapp-api-5f69dc9776-x8bbs` after), which shows the Service load-balancing between the 2 app replicas.

![Sql-node-after](screenshots/17-mysql-node-after.png)
## Verification summary

| # | Check | Result |
|---|-------|--------|
| 1 | Images loaded | `webapp-api:task2` and `webapp-mysql:task2` listed |
| 2 | Secret and ConfigMap | DATA `3` and `5` |
| 3 | PV and PVC bound | `Bound`, `2Gi` |
| 4 | Deployments ready | `mysql 1/1`, `webapp-api 2/2` |
| 5 | MySQL on the PV node | `1/1 Running` on `minikube-m02` |
| 6 | App environment | `APP_TITLE`, `APP_ENV`, `MYSQL_HOST=mysql`, `MYSQL_PORT=3306`, `MYSQL_USER`, `MYSQL_PASSWORD` present |
| 7 | Default data | 2 default messages in `webapp.messages` |
| 8 | Ingress | class `nginx`, address assigned |
| 9 | `/api/info` | `task2`, title from ConfigMap, `dev`, `db_host: mysql` |
| 10 | Write a message | `{"id":3,"written_to":"mysql-6775b66bf6-bz9rr"}` |
| 11 | Read messages | new message + 2 default messages |
| 12 | Data survives a restart | new MySQL Pod `mysql-6775b66bf6-vlf8t` still returns message id 3 |
