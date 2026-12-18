# Network and Shared-Volume Labs

In this section: run Vote on two Compose networks, exchange files between two Kubernetes containers, and read the evidence when a registry, CNI, or storage step fails. The files are original lab reconstructions informed by the course notes and selected screen demonstrations, not exact copies of the trainer's environment.

## Separate the Vote networks

In this section: use user-defined bridge networks to keep unrelated components off the same network while preserving the worker's two dependencies.

The [Compose override](vote-networks.yaml) layers onto the [five-service Vote stack](vote-compose.yaml):

| Network | Members | Purpose |
| --- | --- | --- |
| `ballot` | Vote, Redis, worker | Accept and dequeue ballots |
| `results` | worker, PostgreSQL, Result | Write votes and display results |

The worker is the only service on both networks. The Vote and Result frontends remain bound to loopback; Redis and PostgreSQL publish no host ports. This is network membership, not complete application authorization or a production security boundary.

From this directory, in an isolated Docker lab:

```sh
docker compose -f vote-compose.yaml -f vote-networks.yaml config --quiet
docker compose -f vote-compose.yaml -f vote-networks.yaml up -d
docker compose -f vote-compose.yaml -f vote-networks.yaml ps
docker network inspect field-guide-vote_ballot field-guide-vote_results \
  --format '{{.Name}}: {{range .Containers}}{{.Name}} {{end}}'
```

Look for three members on each network and only the worker in both lists. Then follow the [vote-to-database verification](vote-class-lab.md) rather than assuming that a working frontend proves the whole pipeline. If a service cannot resolve its dependency, check membership and spellings before adding host ports. These bridge networks suit a single Docker host. Host networking shares the host's network namespace; neither `macvlan` nor `ipvlan` is necessary for this setup.

Clean up with `docker compose -f vote-compose.yaml -f vote-networks.yaml down`. This retains the database volume; a volume removal would destroy its lab data.

## Share a volume inside one Pod

In this section: write a status file from BusyBox, serve it from NGINX, and tell shared ephemeral storage apart from durable storage.

The [Pod manifest](shared-emptydir-pod.yaml) mounts one Kubernetes `emptyDir` at two paths. The writer replaces the status file atomically within the volume; NGINX sees that same file via a read-only mount. No database or external storage provisioner is required. The readiness check watches the actual file path, not just the listening socket.

Use a new namespace in a disposable cluster:

```sh
kubectl config current-context
kubectl create namespace field-guide-storage
kubectl -n field-guide-storage apply -f shared-emptydir-pod.yaml
kubectl -n field-guide-storage wait --for=condition=Ready pod/field-guide-shared-volume --timeout=120s
kubectl -n field-guide-storage exec field-guide-shared-volume -c writer -- cat /shared/status.txt
kubectl -n field-guide-storage port-forward pod/field-guide-shared-volume 8084:80
```

From another terminal, run `curl -fsS http://127.0.0.1:8084/status.txt` twice, at least three seconds apart. You should see a changing UTC timestamp. This shows sharing between containers in one Pod, not cross-node connectivity or durability. `emptyDir` survives a container restart inside the same Pod, but its contents are deleted with that Pod. After stopping the port-forward, remove the lab Pod with `kubectl -n field-guide-storage delete -f shared-emptydir-pod.yaml`.

For durable storage instead, use the [Vote PVC exercise](vote-class-lab.md) and its [claim manifest](vote-pvc.yaml). A bound claim proves allocation. A Ready Pod still needs an application read/write check; verifying persistence requires replacing the Pod and reading the same known data from the reused claim.

## Diagnose the first broken layer

In this section: use registry errors, cluster events, and Pod state to choose the next check.

| Evidence | What it establishes | Next check |
| --- | --- | --- |
| A registry request returns HTTP 403 while images are being pulled | The registry or an intermediary responded; it does not establish a CNI or kernel failure | Verify the exact registry and image name, registry permission, and approved proxy/mirror policy. Use only a permitted registry or previously verified archives. |
| The CNI install fails to fetch a chart | The install could not retrieve its source | Check repository access and the chart version separately from the Pods in the cluster. |
| CoreDNS is Pending after bootstrap | The cluster has not scheduled or started the workload normally | Inspect `kubectl -n kube-system get pods -o wide` and Pod events; verify CNI, taints, and worker readiness rather than reinstalling blindly. |
| Image import succeeded but a workload cannot start | Some images reached one runtime store | Compare the exact reference, tag, node, the containerd `k8s.io` namespace, and the declared pull policy. |
| A PVC is Bound but the Pod has FailedMount | Claim binding succeeded; the node could not mount it | Check Pod events, the scheduled node's filesystem client and network path to storage, and the export's permissions. Do not equate Bound with durable data. |

References: [Docker bridge networks](https://docs.docker.com/engine/network/drivers/bridge/), [Kubernetes `emptyDir`](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), and [persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
