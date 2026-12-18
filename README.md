# Docker & Kubernetes Field Guide

**Hands-on labs:** [Dockerfile, Compose, and Kubernetes manifests](examples/README.md), with commands to run and verify each example.

A practical, topic-based study guide for moving from a single container to a small Kubernetes application. It distills Docker and Kubernetes class notes into original explanations and lab examples. Use a disposable lab or an explicitly approved test environment for the commands below.

## Contents

1. [Docker fundamentals](#1-docker-fundamentals)
2. [Building and moving images](#2-building-and-moving-images)
3. [Networks, storage, and Compose](#3-networks-storage-and-compose)
4. [Kubernetes architecture and cluster setup](#4-kubernetes-architecture-and-cluster-setup)
5. [Workloads, health, and scheduling](#5-workloads-health-and-scheduling)
6. [Service discovery and rollouts](#6-service-discovery-and-rollouts)
7. [Vote app lab and troubleshooting](#7-vote-app-lab-and-troubleshooting)

## 1. Docker fundamentals

**In this section:** Images and containers, Linux isolation, and the commands you use to inspect and operate an application.

**Example files:** [Sample web page](examples/index.html) and its [Dockerfile](examples/Dockerfile).

An **image** is a packaged filesystem and startup configuration. A **container** is an instance of that image with its own process environment and writable layer. Containers share the host kernel; they are not lightweight virtual machines with their own kernel. Linux namespaces isolate views of resources such as processes, mounts, and networks. Cgroups account for and constrain resource use. A layered filesystem lets an image reuse read-only layers while a container writes its own changes on top.

~~~bash
docker run -d --name field-web -p 127.0.0.1:8080:80 nginx:alpine
docker ps -a
docker logs --tail 30 field-web
docker inspect field-web
docker exec -it field-web sh
# Exit the container shell, then test from the Docker host:
curl -fsS http://127.0.0.1:8080/
# Clean up just this example:
docker stop field-web && docker rm field-web
~~~

Use logs for application output, inspect for runtime configuration, and exec for a targeted diagnostic. Restarting starts the same container again; replacing it from an image starts with a new writable layer. A restart policy such as **unless-stopped** helps recover a container but does not fix a broken application or verify readiness.

## 2. Building and moving images

**In this section:** Dockerfile instructions, build caching, multi-stage builds, registries, and offline image archives.

**Example files:** [Dockerfile](examples/Dockerfile), [build context exclusions](examples/.dockerignore), and [sample HTML](examples/index.html).

A Dockerfile describes how to build an image. **RUN** executes at build time; **CMD** supplies the default command at runtime. Prefer **WORKDIR** to repeated directory changes and **COPY** for ordinary local files. Use exec-form startup (a JSON array) when a shell is not needed; it avoids an extra shell in the process chain. Copy dependency manifests before application code when that lets builds reuse dependency layers. Keep credentials and unrelated files out of the build context with a carefully maintained **.dockerignore**.

**Example:** Save this as **Dockerfile** next to a simple **index.html**.

~~~dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
~~~

~~~bash
docker build -t field-web:1.0 .
docker image save -o field-web.tar field-web:1.0
docker image load -i field-web.tar
~~~

A **multi-stage build** uses one stage to compile or package the app and copies only the runtime artifacts into the final image. That keeps compilers and build dependencies out of the deployed image. For reproducible deployments, pin an appropriate image version or digest rather than relying on a moving tag.

Use a registry such as Harbor when multiple hosts need a common source. Tag an image with its registry and project before pushing. Use **save/load** when transferring images as archives: unlike a container filesystem export, an image archive preserves image metadata and tags. Archive transfer is useful for a lab, but a registry is easier to manage when more nodes need the same image.

## 3. Networks, storage, and Compose

**In this section:** Container-to-container connections, published ports, persistent data, and what Compose adds.

**Example files:** [Compose configuration](examples/compose.yaml) and [run commands](examples/README.md#docker-and-compose). For a real multi-service example, see [Vote app Compose](examples/vote-compose.yaml) and its [walkthrough](examples/vote-class-lab.md). To separate the two data paths, apply the [two-network override](examples/vote-networks.yaml) and verify membership in the [network lab](examples/network-and-pod-labs.md#separate-the-vote-networks).

Containers on the same user-defined network can reach each other by service name. Inside a container, **localhost** points to that container, not the database next door. Published ports are for traffic entering from the host or outside; internal dependencies usually do not need host ports. Compose gives a related set of containers one configuration and a shared default network.

A **named volume** is managed by Docker and can outlive a container. A **bind mount** exposes a path from the host, which is useful in development but couples the container to that host layout. The container's writable layer is not the place for data that must survive replacement. Block storage provides raw blocks, file storage provides a shared filesystem, and object storage exposes objects through an API; those interfaces are not interchangeable.

~~~yaml
# compose.yaml
services:
  web:
    image: nginx:alpine
    ports:
      - '127.0.0.1:8080:80'
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
~~~

~~~bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs web
curl -fsS http://127.0.0.1:8080/
docker compose down
~~~

Startup order is not readiness: when an app depends on a database, use an appropriate health check and make the app retry connections. Avoid deleting volumes during routine cleanup unless you intend to discard their data.

## 4. Kubernetes architecture and cluster setup

**In this section:** The control plane, worker nodes, containerd, kubeadm, and what Cilium adds to the cluster.

**Example files:** [Web manifest](examples/web.yaml) for a first deployment after the cluster is ready, plus [registry and cluster troubleshooting](examples/network-and-pod-labs.md#diagnose-the-first-broken-layer).

Kubernetes reconciles the desired state you submit with observed cluster state. The API server is the entry point; etcd stores cluster state; the scheduler assigns Pods to nodes; controllers reconcile resources; the kubelet runs assigned workloads through a runtime such as containerd. A network plugin provides Pod connectivity. The control plane and cluster networking are separate layers: the API can answer before Pod networking is ready.

**Lab setup order:**

1. Give nodes unique names, reliable name resolution, and time synchronization. Check runtime, firewall, swap, and kernel requirements against your selected versions; do not copy broad firewall or security-policy changes from a disposable lab.
2. Install a supported containerd runtime and compatible Kubernetes packages. Verify the runtime's CRI integration and use compatible cgroup-driver settings for the runtime and kubelet.
3. Plan non-overlapping node, Pod, and Service networks. Bootstrap the control plane with kubeadm and keep its administrative kubeconfig private.
4. Install a compatible Cilium release using its documentation. For kube-proxy replacement, follow the dedicated setup flow and specify a reachable API endpoint where required. Do not copy addresses or enrollment credentials between clusters.
5. Join workers with a fresh, private join command. Check node readiness, system Pods, and an actual Pod-to-Service request. If Hubble is enabled, use it to inspect flows, not as the only connectivity test.

~~~bash
kubectl config current-context
kubectl get nodes -o wide
kubectl -n kube-system get pods -o wide
kubectl api-resources
kubectl explain deployment.spec.strategy
~~~

Workload cleanup and node removal are different operations. Before draining a node, consider capacity, local data, and disruption constraints; do not reset a worker as a first troubleshooting step.

## 5. Workloads, health, and scheduling

**In this section:** Pods and controllers, shared Pod volumes, probe behavior, CPU and memory sizing, and how placement rules work.

**Example files:** [Web Deployment and readiness probe](examples/web.yaml), [PostgreSQL StatefulSet](examples/vote-app.yaml), and a [two-container Pod with `emptyDir`](examples/shared-emptydir-pod.yaml) with [run and verification steps](examples/network-and-pod-labs.md#share-a-volume-inside-one-pod).

| Resource | Choose it when |
| --- | --- |
| Pod | Processes need the same network identity or tightly coupled lifecycle. Containers in a Pod share the network namespace. An init container can complete setup before the app starts. |
| Deployment | A stateless service needs replicas and controlled replacement. A Deployment manages ReplicaSets, which maintain the desired replica count. |
| StatefulSet | Replicas need stable identities or per-replica storage. It does not persist data by itself; configure persistent volumes where needed. |
| DaemonSet | A node-level agent should run on each eligible node. |

**Readiness** controls whether a container should receive normal Service traffic. **Liveness** can restart a nonresponsive container. **Startup** gives slow applications time to initialize before liveness and readiness begin. Probes can use HTTP, TCP, exec, or gRPC where supported. Avoid making a liveness probe fail just because a remote dependency is temporarily unavailable; that can turn an upstream incident into a restart loop.

Requests reserve scheduling capacity; limits constrain runtime use. CPU uses cores or millicores (250m is a quarter core); memory can use units such as Mi or Gi. CPU limits can cause throttling; memory limit breaches can cause OOM kills. Use labels for selection and grouping, and annotations for metadata that should not drive selection. **nodeSelector** matches node labels; **node affinity** can express richer or preferred rules; **pod anti-affinity** can spread related replicas. Hard rules can leave Pods Pending if no node qualifies.

## 6. Service discovery and rollouts

**In this section:** Stable service addresses, ClusterIP vs NodePort vs LoadBalancer, MetalLB on bare metal, and controlled application updates.

**Example files:** [Deployment and ClusterIP Service](examples/web.yaml) and [EndpointSlice and port-forward checks](examples/README.md#kubernetes-deployment-and-service). The [class lab walkthrough](examples/vote-class-lab.md) also demonstrates how to verify a Vote rollout.

A Service selects Pods by label and provides a stable endpoint even when replicas change. **ClusterIP** stays inside the cluster. **NodePort** exposes a node port. **LoadBalancer** asks an implementation to provision ingress; for a bare-metal lab, MetalLB can allocate and announce an IP from a configured pool. Its Layer 2 mode needs both an address pool and an L2 advertisement. Keep the range reserved and avoid DHCP overlap. An allocated IP does not prove that the IP is announced correctly or that the backend responds.

~~~bash
kubectl create deployment field-web --image=nginx:alpine
kubectl expose deployment field-web --port=80 --target-port=80
kubectl rollout status deployment/field-web
kubectl get svc field-web
kubectl get endpointslice -l kubernetes.io/service-name=field-web
kubectl port-forward service/field-web 8081:80
# From another terminal: curl -fsS http://127.0.0.1:8081/
~~~

Deployments normally use **RollingUpdate**; readiness and surge/unavailable settings affect whether traffic keeps flowing. **Recreate** stops old replicas before creating replacements, so plan for downtime. **Blue/green** and **canary** are release patterns that usually need separate workloads and traffic controls, not additional Deployment strategy names. After an image or configuration change, verify with **kubectl rollout status** and an actual request. Use **kubectl rollout history** to inspect revisions; undo only after checking whether old code remains compatible with the current data and configuration.

## 7. Vote app lab and troubleshooting

**In this section:** Component responsibilities, importing local images, validating the data path, and diagnosing a pending external IP.

**Example files:** [Complete Vote app manifests](examples/vote-app.yaml) and [end-to-end verification steps](examples/README.md#kubernetes-vote-app). See the [expanded Vote lab](examples/vote-class-lab.md), [Compose stack](examples/vote-compose.yaml), and [persistent-volume claim](examples/vote-pvc.yaml).

**Data flow:** Vote UI → Redis queue → worker → PostgreSQL → Result UI. In a simple Compose setup, services discover each other on the project network. In Kubernetes, give Redis and PostgreSQL stable Service names; expose only the Vote and Result frontends where intended. Stateless frontends and workers can use Deployments. PostgreSQL can use a StatefulSet with a suitable volume if votes need to survive Pod replacement. An exercise that omits persistent storage is useful for wiring, not a durability test.

If a lab provides image archives, import the relevant images on each eligible worker that needs them, using the same image references in the manifests. For a containerd-backed Kubernetes cluster, the usual containerd namespace is **k8s.io**. Verify the runtime can see the exact tag and that the pull policy suits how those images are delivered.

~~~bash
sudo ctr -n k8s.io images import vote.tar
sudo ctr -n k8s.io images list
kubectl get pods,svc -o wide
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

| Symptom | First check |
| --- | --- |
| Pod Pending | Describe the Pod; check requests, node labels, taints, and any volume binding events. |
| ImagePullBackOff | Check the registry, image reference and tag, node image availability, authentication, and pull policy. |
| CrashLoopBackOff or OOMKilled | Inspect previous container logs and termination state; distinguish startup failure from memory or probe problems. |
| Service has no ready endpoints | Compare selectors with Pod labels and inspect readiness and EndpointSlices. |
| LoadBalancer IP pending | Check Service events and MetalLB's pool and eligible allocations before debugging external routing. |
| External IP assigned but unreachable | Check announcement, routing, firewall rules, endpoints, and the actual application port. |

**Lab case:** A second frontend could not get an external IP because the lab pool was full. After identifying and removing an obsolete Service, both frontends received an IP. That verifies address allocation only. For an end-to-end check, record the initial result, cast one vote, confirm the updated result, and inspect worker logs if it does not change. Persistence and cross-node traffic need their own tests.

## References

**In this section:** Upstream documentation for version-specific setup, examples, and deeper reading.

- [Docker Engine](https://docs.docker.com/engine/) · [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) · [Docker Compose](https://docs.docker.com/compose/)
- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) · [Kubernetes workloads](https://kubernetes.io/docs/concepts/workloads/) · [Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/) · [Cilium kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/) · [MetalLB configuration](https://metallb.io/configuration/)
