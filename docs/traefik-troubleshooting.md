# Troubleshooting: Pi-hole Unreachable from the LAN (Traefik Port Hijack)

## Summary

After deploying Pi-hole on k3s with `hostNetwork: true`, the pod was `Running`, its logs looked healthy, and it responded correctly to requests made **from the server itself**. However, no other device on the home network could reach the Pi-hole web UI or use it as a DNS server. The root cause was k3s's default bundled Ingress Controller, **Traefik**, which had claimed the node's IP on ports 80/443 through a `LoadBalancer` Service and was intercepting external traffic before it reached Pi-hole.

This document walks through the diagnostic process step by step, including the exact commands used and what each one revealed.

## Symptom

- `kubectl get pods` showed the Pi-hole pod as `Running`, no restarts, no crash loops.
- Accessing the Pi-hole admin panel from a phone or laptop on the same WiFi network returned a `404`.
- DNS queries pointed at the server's IP from other devices did not resolve.
- Everything worked when tested locally, from the server itself.

This split — "works locally, fails from the network" — was the key signal that this was **not** an application problem, but a networking/routing problem sitting in front of the pod.

## Step 1 — Check the pod logs

```bash
kubectl logs -n pihole deploy/pihole
```

**Result**: Nothing unusual. Pi-hole's own logs showed it starting up cleanly and binding its web server to `0.0.0.0:80`, with no errors. This ruled out an application-level crash or misconfiguration inside the container.

## Step 2 — Test locally, from the server itself

```bash
curl -I http://localhost/admin/
```

**Result**: A valid HTTP response came back with headers matching Pi-hole's web interface. This confirmed the pod itself was healthy and correctly serving traffic — the problem had to be somewhere between the server's network interface and the outside world, not inside the container.

## Step 3 — Confirm the port is actually listening

```bash
sudo ss -tulpn | grep ':80'
```

**Result**: Port 80 was listening, owned by the expected process. At this point it looked like the port genuinely belonged to Pi-hole at the OS level — which made the external failure more confusing, not less. This is the step that later turned out to be misleading: *a process listening on a port locally does not guarantee that externally-arriving traffic is actually routed to that process*, especially once `iptables`/service routing gets involved.

## Step 4 — Test from another device on the network

```bash
# From a laptop on the same WiFi network:
curl -I http://<YOUR_SERVER_IP>/admin/
```

**Result**: A `404 Not Found` came back — but with response headers that did **not** match Pi-hole's web server at all. Different `Server` header, different response structure. This was the real turning point: the response wasn't a Pi-hole error, it was coming from an entirely different piece of software answering on the same IP and port.

## Step 5 — Identify what's actually answering on port 80/443

Examining the response headers and body from Step 4 pointed to **Traefik**, the Ingress Controller that k3s installs and enables automatically by default — without ever being explicitly requested. This project never intended to use an Ingress Controller: Nextcloud is exposed via a `NodePort` Service, and Pi-hole uses `hostNetwork` directly. Traefik had never been part of the design, but k3s ships it enabled out of the box.

## Step 6 — Confirm with `kubectl get svc -A`

```bash
kubectl get svc -A
```

**Result**: This showed a `traefik` Service in the `kube-system` namespace, of type `LoadBalancer`, with an `EXTERNAL-IP` matching the server's own IP address (k3s's built-in `ServiceLB` assigns the node's IP to `LoadBalancer` Services when no external cloud load balancer is available). This confirmed it directly: Traefik's Service had claimed ports 80/443 at the node/IP level, ahead of anything running via `hostNetwork`.

## Step 7 — Understand the mechanism

The confusion in Step 3 now made sense. Two different things were true at once:

- **Locally**, the Pi-hole pod (via `hostNetwork: true`) genuinely was bound to port 80 on the host's network namespace — which is why `ss -tulpn` and local `curl` both looked correct.
- **Externally**, k3s's `ServiceLB` had installed `iptables` rules to route traffic destined for the node's IP on ports 80/443 to the Traefik Service first, since `ServiceLB` operates at the Service/`LoadBalancer` layer, ahead of a plain host-bound process.

This is the core lesson from this incident: **"a process is listening on a port"** and **"externally-arriving traffic actually reaches that process"** are two separate facts, and Kubernetes networking (via `iptables`, Services, and `ServiceLB`/`kube-proxy` rules) can make the second one false even when the first one is true. Debugging Kubernetes networking issues requires checking both layers independently, not just the process/socket layer.

## Step 8 — Fix: disable Traefik

Since this deployment doesn't use an Ingress Controller anywhere — Nextcloud is `NodePort`, Pi-hole is `hostNetwork` — the correct fix was to disable Traefik at the k3s level entirely, rather than trying to work around it with Ingress rules or port remapping.

Edit (or create) `/etc/rancher/k3s/config.yaml`:

```yaml
# /etc/rancher/k3s/config.yaml
disable:
  - traefik
```

Then restart k3s to apply the change:

```bash
sudo systemctl restart k3s
```

## Step 9 — Verify the fix

```bash
kubectl get svc -A
```

**Result**: The `traefik` Service in `kube-system` was gone. Re-running the Step 4 test from another device on the network:

```bash
curl -I http://<YOUR_SERVER_IP>/admin/
```

now returned Pi-hole's actual response headers, and the admin panel loaded correctly from other devices on the LAN. DNS queries against the server's IP also started resolving correctly from other machines.

## Takeaways

- `Running` status and healthy logs only confirm the container started — they say nothing about whether traffic can actually reach it from outside the node.
- Always validate connectivity from **both** the local host and an external client; a mismatch between the two is a strong signal that something in front of the pod (Ingress, Service routing, firewall) is intercepting traffic.
- `ss -tulpn` proves a socket is bound; it does not prove that *all* traffic to that port at the node's IP is actually delivered to it — Kubernetes Services can rewrite that path via `iptables`.
- k3s enables Traefik as its default Ingress Controller automatically. If a project doesn't use Ingress resources, it's worth explicitly disabling it (`disable: [traefik]` in `/etc/rancher/k3s/config.yaml`) to avoid exactly this kind of silent port collision.
