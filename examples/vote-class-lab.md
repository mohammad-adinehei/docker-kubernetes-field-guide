# Vote App: From Source to a Verified Deployment

**In this section:** distinguish a source tar from an image tar, run all five components with Compose, deploy them on Kubernetes with imported images, validate a rolling update, and opt into PostgreSQL persistence.

This is a reconstruction of the lab using [Docker's upstream voting app](https://github.com/dockersamples/example-voting-app), not a copy of the classroom files. Use disposable environments. The demo clients expect service names `redis` and `db` and known sample DB credentials. Keep those services private and do not expose the demo to the internet.

| Component | Role | Connection |
| --- | --- | --- |
| Vote | Receives a ballot and queues it | HTTP on 80; writes the `votes` queue on Redis |
| Redis | Buffers votes | Private Service on 6379 |
| Worker | Consumes the queue and inserts or updates votes by voter ID | Talks to Redis and PostgreSQL; no HTTP port needed |
| PostgreSQL (`db`) | Stores votes | Private Service on 5432 |
| Result | Queries PostgreSQL and pushes results to the browser | HTTP on 80 in the built image |

## 1. Identify the archive before importing

**In this section:** recognize what you have and choose the matching build or import workflow.

```sh
tar -tf vote.tar | sed -n '1,30p'
```

- A source archive with entries such as `voting-app/vote/Dockerfile`, `voting-app/result/Dockerfile` and `voting-app/worker/Dockerfile` must be built. It contains no runnable image tag. Treat it as untrusted until reviewed; stage trusted source in a fresh directory as a regular user. Do not publish the archive or its Git history.
- An image archive has image metadata, such as a top-level `manifest.json` or an OCI layout with `oci-layout` and `index.json`. The instructor also produced a different `vote.tar` using `docker image save` (~00:50). Its name is not evidence that any other `vote.tar` has the same contents.
- A same-named source copy inspected for this guide contained Python/Gunicorn Vote, Node Result and a multi-stage .NET worker. This describes that inspected copy; compare your own archive before using these instructions. Its runtime versions are historical, not production recommendations.

## 2. Run the stack with Docker Compose

**In this section:** use public sample images, verify the vote path, and optionally substitute locally built images.

From this directory, run the [complete Compose stack](vote-compose.yaml):

```sh
docker compose -f vote-compose.yaml config --quiet
docker compose -f vote-compose.yaml up -d
docker compose -f vote-compose.yaml ps
docker compose -f vote-compose.yaml logs --tail=50 worker
```

Open Result at `http://127.0.0.1:8083/` and note the total. Open Vote at `http://127.0.0.1:8082/` in a fresh browser session, cast one vote and verify the result changes. A repeat vote with the same voter cookie can replace an existing choice without increasing the total. Use a separate browser profile for another voter. A reachable UI alone does not confirm the pipeline works. If no vote arrives, correlate the vote request, worker logs and database state:

```sh
docker compose -f vote-compose.yaml exec -T db psql -U postgres -d postgres \
  -c 'SELECT vote, count(*) FROM votes GROUP BY vote ORDER BY vote;'
```

The `votes` table is created by the worker. If it is absent, confirm that the worker connected to PostgreSQL before blaming the Result UI.

Optional custom build, from the extracted and reviewed `voting-app` source directory. Use the same architecture as the lab nodes (add `--platform linux/amd64` only if appropriate):

```sh
docker build -t vote:v1.0.0 ./vote
docker build -t result:v1.0.0 ./result
docker build -t worker:v1.0.0 ./worker
```

From this guide's examples directory, override the public images with those local tags:

```sh
VOTE_IMAGE=vote:v1.0.0 RESULT_IMAGE=result:v1.0.0 WORKER_IMAGE=worker:v1.0.0 \
  docker compose -f vote-compose.yaml up -d --pull never vote result worker
```

Pull the Redis and PostgreSQL dependency images beforehand if they are not already present. The stack publishes only the two frontends on loopback. `docker compose -f vote-compose.yaml down` stops it but retains the named database volume. Add `--volumes` only if you intend to delete that lab data. Stop Compose before using Kubernetes port-forwards on the same local ports.

## 3. Deploy with containerd image archives

**In this section:** save locally built images, import them on each eligible node and match the workload's image references.

From the Docker build host, create clearly named image archives:

```sh
docker image save -o vote-image.tar vote:v1.0.0
docker image save -o result-image.tar result:v1.0.0
docker image save -o worker-image.tar worker:v1.0.0
```

Transfer your image tars to **every eligible Kubernetes worker**, verifying the destination and file checksums. On each containerd worker (use the actual path to `ctr` if it is not on PATH):

```sh
for component in vote result worker; do
  sudo ctr -n k8s.io images import "${component}-image.tar"
done
sudo ctr -n k8s.io images ls
sudo crictl images
```

The classroom imports showed `docker.io/library/vote:v1.0.0`, `docker.io/library/result:v1.0.0` and `docker.io/library/worker:v1.0.0` (~01:22). Use the names and tags that actually appear, with `imagePullPolicy: IfNotPresent` for preloaded, non-`latest` tags. With this policy a missing local image can still trigger a registry pull; `Never` fails if the image is not preloaded. Air-gapped clusters also need Redis and PostgreSQL images, not just the custom images.

The base [Kubernetes manifest](vote-app.yaml) uses public images so registry-connected labs can start without the above import. For the offline app images, make a local copy of the manifest and change the three matching container image references and pull policies before applying; do not rely on mutating a published `latest` tag. Leave the Service names as shown. Either way, use a fresh namespace:

```sh
kubectl config current-context  # Verify a disposable cluster first.
kubectl create namespace field-guide-vote
kubectl -n field-guide-vote apply -f vote-app.yaml
kubectl -n field-guide-vote rollout status statefulset/db --timeout=120s
kubectl -n field-guide-vote get pods,svc -o wide
kubectl -n field-guide-vote get endpointslices
kubectl -n field-guide-vote logs deploy/worker --tail=50
```

If you made an offline copy, apply that file instead. Run `kubectl -n field-guide-vote port-forward svc/vote 8082:80` and `kubectl -n field-guide-vote port-forward svc/result 8083:80` in separate terminals. Repeat the browser test from the Compose exercise. For direct DB evidence:

```sh
kubectl -n field-guide-vote exec db-0 -- psql -U postgres -d postgres \
  -c 'SELECT vote, count(*) FROM votes GROUP BY vote ORDER BY vote;'
```

For a MetalLB-equipped lab, switch only Vote and Result to `LoadBalancer` if intended. Verify allocation, endpoints, and real HTTP traffic independently. If an external IP stays pending, inspect `kubectl describe service`, pool eligibility and existing allocations; do not delete live Services to free an IP. The classroom worker logged DB/Redis connection and vote processing (~01:35) and the Result page was shown (~01:39).

## 4. Roll out a second app image

**In this section:** practice a controlled update using two distinct tags rather than reusing a tag.

Build a reviewed change as `vote:v2.0.0` and preload it on each eligible worker as above, or push it to an approved registry. For the preloaded path the recording used five replicas, `maxSurge: 1` and `maxUnavailable: 1` (~02:10). First have the local v1 manifest running. Then make a declarative copy with that strategy and v2 image, or use these scoped changes:

```sh
kubectl -n field-guide-vote patch deployment vote --type=merge -p \
  '{"spec":{"replicas":5,"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":1,"maxUnavailable":1}}}}'
kubectl -n field-guide-vote rollout status deployment/vote --timeout=120s
kubectl -n field-guide-vote set image deployment/vote vote=docker.io/library/vote:v2.0.0
kubectl -n field-guide-vote rollout status deployment/vote --timeout=120s
kubectl -n field-guide-vote rollout history deployment/vote
kubectl -n field-guide-vote get pods -l app=vote -o wide
```

During the rollout, check the endpoint and a real vote. With five desired replicas the settings permit one extra and one unavailable during the update. The original Vote has a readiness probe; do not assume there is zero downtime just because the rollout succeeds. If the update fails, inspect events and node image references before rolling back; `kubectl rollout undo deployment/vote` changes the workload revision, not the database.

## 5. Optional: Persist PostgreSQL with a PVC

**In this section:** attach the optional claim to the StatefulSet in a fresh namespace and separately verify binding, mounting, and data surviving Pod replacement.

The base manifest starts with `emptyDir` for the first exercise. The classroom initially used a StatefulSet and later demonstrated a PVC with a single-replica Deployment. This variant keeps the StatefulSet so the guide has one consistent DB identity and storage path. It does not migrate any prior votes.

The [optional claim](vote-pvc.yaml) requests 2 GiB and requires a suitable default StorageClass unless you explicitly prepare a static PV. Reserve a fresh namespace named `field-guide-vote-pvc`. For the default StorageClass path:

```sh
kubectl config current-context
kubectl get storageclass
kubectl create namespace field-guide-vote-pvc
kubectl -n field-guide-vote-pvc apply -f vote-pvc.yaml
```

A claim can remain Pending until its first consumer is scheduled when the class uses delayed binding. To wire the claim, render a Kustomize copy locally and apply only that copy in this namespace (never reapply the plain base there; it would restore `emptyDir`):

```sh
lab=$(mktemp -d)
cp vote-app.yaml "$lab/"
cat > "$lab/kustomization.yaml" <<'YAML'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - vote-app.yaml
patches:
  - target:
      kind: StatefulSet
      name: db
    patch: |-
      - op: replace
        path: /spec/template/spec/volumes/0
        value:
          name: db-data
          persistentVolumeClaim:
            claimName: db-data
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value:
          name: PGDATA
          value: /var/lib/postgresql/data/pgdata
YAML
kubectl kustomize "$lab"
kubectl -n field-guide-vote-pvc apply -k "$lab"
kubectl -n field-guide-vote-pvc rollout status statefulset/db --timeout=120s
```

### Static NFS alternative

**In this section:** substitute a pre-created NFS export for dynamic provisioning if the lab has no suitable default class.

In the same fresh namespace, **instead of applying the default claim above**, provision a lab-only NFS export reachable by all eligible workers. Install the node-side NFS client tools (for example `nfs-utils` on a RHEL-family distribution or `nfs-common` on Debian-family distributions), and verify the export grants the required access for the DB container. Use the intended NFS server and exported path, never a copied classroom IP. Prepare a dedicated PV as shown below. This is a template; substitute both quoted placeholders before applying.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: field-guide-vote-nfs
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs
  claimRef:
    namespace: field-guide-vote-pvc
    name: db-data
  mountOptions:
    - hard
    - nfsvers=4.1
  nfs:
    server: "REPLACE_WITH_LAB_NFS_SERVER"
    path: "REPLACE_WITH_LAB_EXPORT_PATH"
```

After applying the reviewed static PV, create its matching claim before applying the Kustomize copy:

```sh
kubectl patch --local -f vote-pvc.yaml --type=merge \
  -p '{"spec":{"storageClassName":"nfs","volumeName":"field-guide-vote-nfs","accessModes":["ReadWriteMany"]}}' \
  -o yaml | kubectl -n field-guide-vote-pvc apply -f -
```

Here `nfs` is the matching class string on the static PV and PVC, not a dynamic provisioner setup. `ReadWriteMany` is a filesystem access mode, not permission to run multiple PostgreSQL instances against the same data directory. Keep one database replica. `Retain` does not replace backup or automatic cleanup.

### Verify at three levels

**In this section:** tell a bound claim from a mounted filesystem and verify a row survives replacement.

1. **Binding:** `kubectl -n field-guide-vote-pvc get pvc db-data` and `kubectl get pv`. Confirm the claim is `Bound` to the intended volume.
2. **Mount and readiness:** `kubectl -n field-guide-vote-pvc describe pod db-0` and `kubectl -n field-guide-vote-pvc logs db-0`. Verify the container started and PostgreSQL is accepting connections. At ~03:30 the class example showed `FailedMount` and a missing NFS mount helper message even though the claim bound. Check the scheduled worker's client utilities, export permissions and reachability before changing app code.
3. **Durability:** In this isolated lab only, cast one vote through the new namespace's Vote Service and record the DB query result. Delete the **DB Pod only** with `kubectl -n field-guide-vote-pvc delete pod db-0`. Wait for its replacement to become Ready and re-run the query in the new Pod; verify the same row remains. Do not delete the PVC or PV during that test. If testing only `emptyDir`, expect data loss after Pod replacement.

Stop port-forwards when done. Clean up the disposable workloads, and separately decide whether to retain or delete the claim and storage. For an NFS PV with `Retain`, inspect and clean the dedicated export manually only if its data is no longer needed.

## Quick diagnosis

**In this section:** identify the component that actually failed rather than restarting the whole stack.

| Symptom | First check |
| --- | --- |
| ImagePullBackOff | Compare rendered image name/tag, pull policy and node-local containerd image list. |
| Vote is reachable, no result change | Check voter cookie, worker logs, DB query and Redis/DB Service endpoints. |
| Worker loops on DB connection | Check DB readiness, the `db` Service endpoints and matching demo credentials. |
| LoadBalancer IP pending | Check allocation events and pool eligibility before testing HTTP. |
| PVC Pending | Check StorageClass, compatible size/access modes and delayed binding events. |
| PVC Bound, DB Pod still ContainerCreating | Describe the scheduled Pod; check NFS helper, export access and mount events. |
