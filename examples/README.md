# Runnable Examples

In this section: build a Docker image, run it with Compose, and deploy a web service and the Vote app to a disposable Kubernetes cluster. These files accompany the [field guide](../README.md).

## Docker and Compose

In this section: build a static site from the included [Dockerfile](Dockerfile), then run the same build with [Compose](compose.yaml).

Run from this directory. Both workflows use port 8080, so stop the first before starting the second.

```sh
docker build -t field-guide-web:1.0 .
docker run --rm -d --name field-guide-web -p 127.0.0.1:8080:80 field-guide-web:1.0
curl -fsS http://127.0.0.1:8080/
docker stop field-guide-web
```

```sh
docker compose config --quiet
docker compose up --build -d
curl -fsS http://127.0.0.1:8080/
docker compose down
```

## Kubernetes: Deployment and Service

In this section: deploy [two NGINX replicas](web.yaml), inspect the Service endpoints, and verify HTTP with a local port-forward.

```sh
kubectl config current-context  # Confirm this is a disposable lab cluster.
kubectl create namespace field-guide-web
kubectl -n field-guide-web apply -f web.yaml
kubectl -n field-guide-web rollout status deployment/field-guide-web --timeout=120s
kubectl -n field-guide-web get endpointslice -l kubernetes.io/service-name=field-guide-web
kubectl -n field-guide-web port-forward service/field-guide-web 8081:80
```

Run `curl -fsS http://127.0.0.1:8081/` in a second terminal. This uses the stock NGINX image, not the custom Docker image above. Port-forwarding does not test external routing or load balancing. After stopping it, run `kubectl -n field-guide-web delete -f web.yaml`.

## Kubernetes: Vote App

In this section: deploy [Vote, Redis, worker, PostgreSQL, and Result](vote-app.yaml), then check that a vote reaches the results page.

This lab uses public images from [Docker's example voting app](https://github.com/dockersamples/example-voting-app). The sample clients expect `redis` and `db` as service names and use known demo database credentials. Do not expose this application publicly. PostgreSQL runs as a StatefulSet with `emptyDir`: replacing its Pod loses the stored votes. For offline lab archives, verify the exact tags and dependency hostnames before editing the manifests.

```sh
kubectl config current-context
kubectl create namespace field-guide-vote
kubectl -n field-guide-vote apply -f vote-app.yaml
kubectl -n field-guide-vote rollout status statefulset/db --timeout=120s
kubectl -n field-guide-vote get pods,svc
```

Start one port-forward in each of two terminals:

```sh
kubectl -n field-guide-vote port-forward service/vote 8082:80
kubectl -n field-guide-vote port-forward service/result 8083:80
```

Open Result at `http://127.0.0.1:8083/`, note the totals, cast a vote at `http://127.0.0.1:8082/` in a fresh browser session, and check that the result changes. If it does not, inspect Redis and PostgreSQL readiness and run `kubectl -n field-guide-vote logs deployment/worker`.

After stopping the port-forwards, run `kubectl -n field-guide-vote delete -f vote-app.yaml` to remove this lab and its data.
