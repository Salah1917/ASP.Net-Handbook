# 25. Kubernetes

Docker (Topic 17) packages your app into a container — great for *one* app. But production runs **dozens** of containers: the API, the database, Redis, workers, across several machines, needing restarts, scaling, networking, and health checks — by hand. **Kubernetes** (K8s) is the orchestrator that automates all of it: it runs, scales, heals, and wires your containers *at scale*, and it has become the default way serious .NET backends are deployed.

---

## Why We Need an Orchestrator

With docker-compose (Topic 17) you could run 3 services on one machine. The problems that appear at scale:

| Problem | Manual Answer | Kubernetes Answer |
|---------|---------------|-------------------|
| A container crashes | You notice, you restart | **Self-heals** — restarts it automatically |
| Traffic spikes | You start more containers | **Auto-scales** — more replicas on demand |
| Containers must find each other | You keep a list of IPs | **Service discovery** — a stable name for each app |
| New version to deploy | Stop, replace, hope | **Rolling updates** — zero-downtime releases |
| Machines fail | Panic | **Schedules** the workload onto healthy nodes |

---

## The Core Objects

Kubernetes is configured with YAML files describing *what you want*; the cluster makes it true. Four objects you'll use constantly:

### Pods — the smallest unit

A **Pod** is one or more containers that must run together on the same machine. For .NET services it's almost always *one* app container per pod.

```yaml
apiVersion: v1
kind: Pod               # "run this container"
metadata:
  name: bookstore-api
spec:
  containers:
    - name: api
      image: yourname/bookstore:latest
      ports:
        - containerPort: 8080
```

> Pods are **disposable** — they die and get replaced constantly. You never talk to a pod directly; you talk to a *Service*.

### Deployments — the desired state

A **Deployment** declares *how many* replicas of a pod should exist and how to update them. This is the object you actually use for stateless apps:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bookstore-api
spec:
  replicas: 3                      # desired state: always 3 running
  selector:
    matchLabels:
      app: bookstore-api
  template:                        # the pod template to replicate
    metadata:
      labels:
        app: bookstore-api
    spec:
      containers:
        - name: api
          image: yourname/bookstore:latest
          ports:
            - containerPort: 8080
```

The Deployment **reconciles**: if a replica dies, it starts a new one; when you change the image, it rolls out a new version `3` at a time (or however you configure it) with zero downtime.

### Services — the stable address

A **Service** gives a stable name and IP to a set of pods, load-balancing traffic across them:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bookstore-api
spec:
  selector:
    app: bookstore-api               # which pods to balance across
  ports:
    - port: 80                       # cluster-internal address
      targetPort: 8080               # the pod's port
```

Now other pods call `http://bookstore-api` — the Service resolves to any healthy replica. (Same "service name, not localhost" idea as compose in Topic 17, but automatic and load-balanced.)

### ConfigMaps & Secrets — configuration

| Object | Stores | Example |
|--------|--------|---------|
| **ConfigMap** | Non-secret config | `ConnectionStrings__Default` (non-secret parts), feature flags |
| **Secret** | Sensitive config | Passwords, API keys, JWT signing keys |

Both mount into your app as environment variables — the same `appsettings`/env-var pattern from Topic 06, now cluster-managed:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bookstore-secrets
type: Opaque
stringData:
  JwtKey: "super-secret-value"
---
# inside the Deployment:
env:
  - name: Jwt__Key
    valueFrom:
      secretKeyRef:
        name: bookstore-secrets
        key: JwtKey
```

---

## Running Your .NET App on Kubernetes

Your Topic 17 image + this YAML is all it takes. The standard workflow:

```bash
# 1. Run a local cluster (Docker Desktop has Kubernetes built in)
kubectl create deployment bookstore-api --image=yourname/bookstore:latest
kubectl expose deployment bookstore-api --type=LoadBalancer --port=80 --target-port=8080

# 2. Declarative style (the professional way — you keep these files in git)
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f secret.yaml

# 3. See what's happening
kubectl get pods                 # three replicas running?
kubectl get deployments
kubectl logs deployment/bookstore-api

# 4. Roll out an update — zero downtime
kubectl set image deployment/bookstore-api api=yourname/bookstore:v2
kubectl rollout status deployment/bookstore-api

# 5. Horizontal scaling on demand
kubectl scale deployment/bookstore-api --replicas=5
```

**The concepts your .NET app needs from it:** multi-replica deployments (your app must be stateless — sessions/storage go to Redis or the database, Topic 22); liveness/readiness probes (Kubernetes checks your health endpoint); and rolling update strategy.

---

## Kubernetes Alongside Docker

The relationship in one sentence: **Docker builds and runs containers; Kubernetes orchestrates them.** You'll use both daily, in different roles:

```
Docker                       Kubernetes
──────                       ──────────
builds images                runs images at scale
runs containers on one box   schedules them across many machines
docker-compose for dev       k8s for production
docker ps / logs             kubectl get / logs
```

And on your machine: **Docker Desktop bundles a single-node Kubernetes cluster** — you develop with Docker + compose (Topic 17) and test Kubernetes YAML against the bundled cluster before it ever hits the cloud (AKS / EKS / GKE, Topic 19).

---

## The Honest First-Impression Guide

- Kubernetes has a **steep learning curve** — the YAML, abstractions, and debugging are genuinely hard at first. That's normal; the roadmap's courses exist because of it.
- The **reward** is a boring, self-healing deployment layer — deploys that used to be risky become a `kubectl apply`.
- You rarely *administer* clusters as a junior — you **deploy to** them. Master the four objects above + `kubectl` and you're operational.
- For side projects, a single docker-compose is still correct — Kubernetes earns its complexity the moment you run several replicas or machines.

---

## Practice Checkpoint

1. **Enable Kubernetes** — turn on Kubernetes in Docker Desktop, confirm `kubectl get nodes` shows one node.
2. **First deploy** — `kubectl create deployment` with your Topic 17 image; `kubectl get pods`.
3. **Expose it** — a `LoadBalancer` Service; hit your API through it.
4. **Scale** — `kubectl scale` to 3 replicas and watch each request land on different pods (check logs).
5. **Self-heal** — `kubectl delete pod <name>` and watch the deployment replace it instantly.
6. **Rolling update** — change the image tag and watch `kubectl rollout status` — note the zero downtime.
7. **ConfigMap + Secret** — move your connection string into a ConfigMap and your JWT key into a Secret; mount both as env vars and confirm the app still works.
8. **Declarative day** — write all of the above as YAML files and `kubectl apply -f` them; you now deploy like production teams do.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Source | Notes | Cost | Link |
|--------|-------|------|------|
| Codographia | One of the excellent Arabic courses for it | Free | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) |
| Ahmed Elfakharany | Excellent Arabic course, beginner to master | Paid | [Udemy](https://www.udemy.com/course/kubernetes-from-beginner-to-master-arabic/) |
| Stephen Grider | Docker + Kubernetes combined — all the details together | Paid | [Udemy](https://www.udemy.com/course/docker-and-kubernetes-the-complete-guide) |

---

## What Comes Next

Kubernetes gives you resilient deployments — but the cloud resources under them (VMs, databases, load balancers) are still created by hand-clicking portals. **Terraform** makes infrastructure itself code: declared, versioned, and reproducible.

[→ 26. Terraform](../26-terraform.md)