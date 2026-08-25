<p align="center">
  <img src="./docs/banner.svg" alt="KubeDoom on Kubernetes" width="100%">
</p>

# KubeDoom on Kubernetes

[![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white)](https://helm.sh/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.23%2B-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A production-ready Helm chart for deploying [**KubeDoom**](https://github.com/storax/kubedoom)
onto any Kubernetes cluster — turn your running pods into Doom monsters and
frag them to delete the pod behind them.

<p align="center">
  <em>Every pod in scope becomes a monster. Kill the monster, delete the pod.</em>
</p>

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Security model](#security-model)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Connecting and playing](#connecting-and-playing)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Credits](#credits)
- [License](#license)

---

## Overview

KubeDoom renders every Kubernetes pod (in a namespace, or the whole cluster)
as a monster inside a classic Doom engine. Killing a monster in-game deletes
the corresponding pod. It's widely used for:

- **Chaos engineering demos** — visually show that a well-designed
  Deployment/StatefulSet self-heals when pods die unexpectedly.
- **Meetups, conferences, and onboarding** — a fun, memorable way to explain
  self-healing and pod lifecycle.
- **Stress relief** — sometimes you just want to shoot a pod.

This repository packages it as a proper Helm chart rather than the raw
`kubectl apply` manifests upstream ships, with sane, security-conscious
defaults (see [Security model](#security-model)).

## Architecture

```
                     ┌─────────────────────────────┐
                     │   kubedoom Deployment (1/1)  │
                     │  ghcr.io/storax/kubedoom     │
                     │                              │
   VNC client  ─────▶│   psdoom  ──▶  kubectl  ─────┼───▶  Kubernetes API
 (TigerVNC etc.)      │   (port 5900)                │      (list/delete pods)
                     └─────────────────────────────┘
                                 ▲
                                 │ ServiceAccount + Role/ClusterRole
                                 │ (scoped to "pods": get/list/watch/delete)
                                 │
                     ┌─────────────────────────────┐
                     │  Service (NodePort/ClusterIP)│
                     └─────────────────────────────┘
```

## Security model

Running KubeDoom means granting *something* permission to delete pods. This
chart is deliberately more conservative than upstream:

| | Upstream example manifest | This chart |
|---|---|---|
| RBAC | `ClusterRoleBinding` → built-in **`cluster-admin`** (full cluster access) | Custom `Role`/`ClusterRole` limited to `get`/`list`/`watch`/`delete` on **`pods`** only |
| Scope | Cluster-wide by default | Configurable: `namespace` (default) or `cluster` via `rbac.scope` |
| Image | Docker Hub reference (stale) | `ghcr.io/storax/kubedoom`, the actual current upstream registry |

> [!WARNING]
> Even with the minimal role, any identity that can `delete` pods can disrupt
> workloads. Only deploy this into a dev/sandbox cluster or namespace you
> control. Never point `rbac.scope=cluster` at a production cluster.

## Prerequisites

- A Kubernetes cluster and `kubectl` context pointed at it (`kubectl cluster-info`).
- [Helm 3](https://helm.sh/docs/intro/install/) (`helm version`).
- A VNC client to view the Doom session:
  - **Linux:** `sudo apt install tigervnc-viewer` (provides `vncviewer`)
  - **macOS:** built-in Screen Sharing (`open vnc://<host>:<port>`), or [TigerVNC](https://tigervnc.org/)
  - **Windows:** [TigerVNC Viewer](https://tigervnc.org/) or RealVNC Viewer

## Quick start

```bash
git clone https://github.com/rameshwar-dudhe/kubedoom-k8s.git
cd kubedoom-k8s

# Optional but recommended: give it something to kill
kubectl create namespace kubedoom
kubectl create deployment nginx-fodder --image=nginx --replicas=6 -n kubedoom

# Install (defaults: rbac.scope=namespace, service.type=NodePort)
helm install kubedoom ./kubedoom --namespace kubedoom --create-namespace

# Grab the NodePort and a node IP
kubectl get svc -n kubedoom kubedoom-kubedoom
kubectl get nodes -o wide

# Connect
vncviewer <node-ip>:<nodePort>   # password: idbehold
```

## Configuration

All values live in [`kubedoom/values.yaml`](kubedoom/values.yaml):

| Key | Default | Description |
|---|---|---|
| `image.repository` | `ghcr.io/storax/kubedoom` | Upstream image (GHCR, not Docker Hub) |
| `image.tag` | `latest` | Image tag |
| `rbac.create` | `true` | Whether to create the ServiceAccount/Role/Binding |
| `rbac.scope` | `namespace` | `namespace` = pods in the release namespace only; `cluster` = pods everywhere |
| `serviceAccount.create` | `true` | Create a dedicated ServiceAccount |
| `service.type` | `NodePort` | `NodePort`, `ClusterIP`, or `LoadBalancer` |
| `service.vncPort` | `5900` | VNC port on the Service |
| `service.nodePort` | `""` | Pin a specific NodePort (30000-32767); random if empty |
| `resources` | `{}` | Standard Kubernetes resource requests/limits |
| `nodeSelector` / `tolerations` / `affinity` | `{}` / `[]` / `{}` | Standard pod scheduling controls |

> **VNC password:** baked into the upstream image at build time
> (`ARG VNCPASSWORD`, default `idbehold`) — it is **not** runtime-configurable
> via an environment variable. To use a different password, build a custom
> image from the [upstream Dockerfile](https://github.com/storax/kubedoom)
> with `--build-arg=VNCPASSWORD=yourpassword` and point `image.repository`/
> `image.tag` at it.

Override any value with `--set` or `-f my-values.yaml`, e.g. cluster-wide mode:

```bash
helm install kubedoom ./kubedoom -n kubedoom --create-namespace --set rbac.scope=cluster
```

## Connecting and playing

**NodePort (default):**

```bash
kubectl get svc -n kubedoom kubedoom-kubedoom   # note the nodePort
kubectl get nodes -o wide                        # pick any node's IP
vncviewer <node-ip>:<nodePort>
```

**Port-forward (if `service.type=ClusterIP`):**

```bash
kubectl port-forward -n kubedoom svc/kubedoom-kubedoom 5900:5900
vncviewer localhost:5900
```

Password either way: `idbehold`.

**How to play:** every pod in scope appears as a monster. Kill it (standard
Doom controls — arrows/WASD to move, Ctrl to shoot) and the pod is deleted.
Pods backed by a Deployment/ReplicaSet/StatefulSet respawn automatically —
watch it happen live with `kubectl get pods -n kubedoom -w`.

## Upgrading

```bash
helm upgrade kubedoom ./kubedoom -n kubedoom --set <key>=<value>
```

## Uninstalling

```bash
helm uninstall kubedoom -n kubedoom
kubectl delete namespace kubedoom   # optional, also removes any sandbox pods
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `helm install` fails with an RBAC/forbidden error | Your kubeconfig identity needs permission to create Roles/RoleBindings (or ClusterRoles in `cluster` scope). Ask a cluster admin, or stick to `rbac.scope=namespace`. |
| VNC client can't connect | Confirm the pod is `Running` (`kubectl get pods -n kubedoom`) and the Service/NodePort or port-forward is actually up. |
| No monsters appear in-game | Check `rbac.scope` — in `namespace` mode only pods in the release namespace are visible. Confirm pods actually exist there. |
| Black screen over VNC | Give the pod a few seconds to finish starting Doom; check `kubectl logs -n kubedoom deploy/kubedoom-kubedoom`. |

## Repository layout

```
kubedoom-k8s/
├── README.md
└── kubedoom/                  # Helm chart
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── serviceaccount.yaml
        ├── rbac.yaml           # Role/RoleBinding or ClusterRole/ClusterRoleBinding
        ├── deployment.yaml
        ├── service.yaml
        └── NOTES.txt
```

## Credits

- [KubeDoom](https://github.com/storax/kubedoom) by [@storax](https://github.com/storax) — the tool this chart deploys.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
This repository packages and configures the third-party KubeDoom project; see
the [upstream repository](https://github.com/storax/kubedoom) for its own license terms.
