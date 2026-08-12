# homelab

A self-hosted home server built from a repurposed laptop, running Kubernetes (k3s) to serve personal cloud storage and network-wide ad blocking.

## Overview

This repository documents the design and configuration of a home server built on top of an old laptop that would otherwise have been e-waste. The machine runs Ubuntu Server 26.04 LTS in headless mode — no monitor, no keyboard, lid closed — and is managed entirely over SSH from other devices on the network.

On top of the OS, the server runs [k3s](https://k3s.io/), a lightweight Kubernetes distribution, to orchestrate two self-hosted applications: **Nextcloud** (a personal, self-hosted alternative to Google Drive) and **Pi-hole** (a network-wide DNS sinkhole that blocks ads and trackers for every device on the home network). Both applications are deployed with hand-written Kubernetes manifests rather than Helm charts, as part of a deliberate effort to build hands-on Kubernetes experience ahead of the CKA (Certified Kubernetes Administrator) exam.

Beyond the applications themselves, this repo is meant to capture the *engineering process* behind the homelab: the hardware decisions, the reasoning behind each piece of the stack, and a detailed writeup of a real networking issue that came up during deployment (see [Interesting Problem Solved](#interesting-problem-solved) below).

## Architecture

```
                         Home Network (WiFi)
                                 │
                                 │ static IP via Netplan
                                 │
                    ┌────────────────────────┐
                    │   Repurposed Laptop     │
                    │   Ubuntu Server 26.04   │
                    │   (headless, lid closed)│
                    │                         │
                    │  ┌───────────────────┐  │
                    │  │       k3s         │  │
                    │  │  (single node)    │  │
                    │  │                   │  │
                    │  │  ┌─────────────┐  │  │
                    │  │  │  Nextcloud  │  │  │◄── NodePort :30080 (LAN clients)
                    │  │  │  + MariaDB  │  │  │
                    │  │  └─────────────┘  │  │
                    │  │                   │  │
                    │  │  ┌─────────────┐  │  │
                    │  │  │  Pi-hole    │  │  │◄── hostNetwork :53/:80 (whole LAN's DNS)
                    │  │  └─────────────┘  │  │
                    │  └───────────────────┘  │
                    │                         │
                    │  ┌─────────┐ ┌────────┐ │
                    │  │  NVMe   │ │  SATA  │ │
                    │  │ 238 GB  │ │ 447 GB │ │
                    │  │ OS+LVM  │ │ ext4   │ │
                    │  └─────────┘ └────────┘ │
                    │              /mnt/storage│
                    └────────────────────────┘
```

- **Compute/OS disk**: NVMe (238 GB), partitioned with LVM, hosts Ubuntu Server and the k3s control plane.
- **Data disk**: SATA SSD (447 GB), repurposed from a previous Windows install, reformatted to ext4 and mounted at `/mnt/storage`. All persistent application data (Nextcloud files, MariaDB database, Pi-hole config) lives here via `hostPath` volumes.
- **Networking**: The server connects over WiFi with a static IP assigned through Netplan, so its address never changes on reboot — important since Pi-hole needs to be a stable DNS target for the rest of the network.

## Tech Stack

- **OS**: Ubuntu Server 26.04 LTS (headless)
- **Orchestration**: k3s (lightweight Kubernetes, SQLite datastore, bundled containerd)
- **Networking**: Netplan (static IP over WiFi), systemd-logind (lid-switch override for headless operation)
- **Storage**: LVM (OS disk), ext4 (data disk), Kubernetes `hostPath` PV/PVC (static provisioning)
- **Applications**:
  - Nextcloud (personal cloud storage)
  - MariaDB (Nextcloud's database backend)
  - Pi-hole (network-wide DNS ad/tracker blocking)
- **Secrets management**: Kubernetes Secrets (created via `kubectl create secret`, never committed as plaintext)

## Key Technical Decisions

- **k3s over full Kubernetes or MicroK8s**: The laptop has limited CPU and RAM, so a lightweight distribution mattered more than feature completeness. k3s ships as a single binary, uses SQLite instead of etcd (removing a whole extra process to run and tune), and strips out a lot of in-tree cloud-provider cruft that's irrelevant on a single-node home server.
- **No Docker**: k3s bundles containerd directly and uses it as its container runtime. Since the goal was to deploy existing public images (not build them locally), there was no need for a separate Docker Engine installation — one less daemon competing for resources.
- **Hand-written YAML instead of Helm**: Helm would have gotten both apps running faster, but the point of this project is also to build real, from-scratch Kubernetes fluency — writing Deployments, Services, PVs/PVCs, and Secrets by hand — as direct preparation for the CKA exam, which expects exactly this kind of manifest-level knowledge.
- **Static `hostPath` PV/PVC instead of a dynamic provisioner**: With a single node and a single extra disk, a dynamic StorageClass would be solving a problem that doesn't exist here. Static PVs bound to `/mnt/storage` with an empty `storageClassName` keep the storage model simple, explicit, and easy to reason about — every PVC is bound to a specific, known location on disk.
- **`hostNetwork: true` for Pi-hole**: DNS resolution requires the pod to be reachable on port 53 at the server's actual IP address, not behind a NodePort or ClusterIP. Any device on the LAN needs to be able to point its DNS settings straight at the server, so the Pi-hole pod runs on the host's network namespace instead of the default pod network.

## Interesting Problem Solved

After deploying Pi-hole, the pod reported `Running` and DNS/web worked fine when tested *from the server itself* — but no other device on the network could reach it. The pod logs looked normal, and `ss -tulpn` confirmed port 80 was genuinely listening locally. The actual cause turned out to be k3s's bundled Traefik Ingress Controller silently claiming the server's IP on ports 80/443 via a `LoadBalancer` Service, intercepting external traffic before it ever reached Pi-hole — even though locally the Pi-hole pod did own the port.

This turned into a full diagnostic exercise in telling apart "the process is listening" from "external traffic can actually get there," and in understanding how k3s's default `LoadBalancer` Service type manipulates iptables rules on the node.

Full step-by-step writeup, including every command run and what it revealed: [`docs/traefik-troubleshooting.md`](docs/traefik-troubleshooting.md).

## What's Next

- **Home Assistant + Alexa integration**, exposed securely via a Cloudflare Tunnel (HTTPS without opening any ports on the home router).
- **CUPS + Avahi** to turn the server into a shared WiFi print server.
- **Prometheus + Grafana** for cluster monitoring — both as a practical need and as further hands-on CKA practice.
- **LVM expansion**: there's roughly 135 GB of unallocated space on the NVMe disk still available to grow the OS volume group.

## Repository Structure

```
homelab/
├── README.md
├── docs/
│   └── traefik-troubleshooting.md
└── manifests/
    ├── nextcloud/
    │   ├── namespace.yaml
    │   ├── storage.yaml
    │   ├── mariadb.yaml
    │   └── nextcloud.yaml
    └── pihole/
        └── pihole.yaml
```

---

**Note**: All IP addresses, hostnames, and passwords in this repository are placeholders (e.g. `<YOUR_SERVER_IP>`, `<CHANGE_ME>`). Replace them with your own values before deploying. This repository is intended as an infrastructure reference and does not contain any real secrets or credentials.
