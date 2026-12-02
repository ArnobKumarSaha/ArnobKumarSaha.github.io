# Docker Networking — Series Plan

10 daily posts, 2026-12-03 → 2026-12-12. Linux + Docker only (Kubernetes gets its own series).

## Learning path

| Stage | Episodes | Reader walks away with |
|---|---|---|
| Foundations (beginner) | 1–4 | Builds a container network by hand with plain Linux tools |
| Docker mapped onto Linux (beginner → intermediate) | 5–7 | Explains what Docker does under the hood for bridge, ports and DNS |
| Beyond the default (intermediate) | 8–10 | Picks the right network mode/driver and debugs it |

Rule: each episode uses only what earlier episodes introduced. No forward references.

## Post conventions

- Path: page bundle `content/posts/docker-networking-NN-<slug>/index.md` (e.g. `docker-networking-01-network-namespaces/index.md`); optional `cover.png` beside it
- Front matter: same shape as `content/posts/docker-networking-01-network-namespaces/index.md` — `title`, `date`, `draft`, `tags`, `series: ["Docker Networking"]`, `weight: NN` (episode order), `summary`; add `cover: {image: cover.png, alt: "...", relative: true}` only once the image exists
- Title prefix: `Docker Networking #NN: <title>`
- Tags: `["docker", "networking", "linux"]`
- Length: ~180 lines (160–200)
- Layout of every post:
  1. One-line recap of the previous episode
  2. Concept + why it matters
  3. ASCII diagram
  4. Copy-paste commands with expected output
  5. "Going deeper" box (intermediate readers)
  6. Cleanup
  7. One-line teaser for the next episode

## Lab prerequisites (stated in Ep 1)

- A Linux VM with root (not Docker Desktop — its daemon runs inside a hidden VM, so host-side commands won't show Docker's interfaces)
- `iproute2`, `iptables`, `tcpdump`, `curl`; Docker Engine from Ep 5 onward
- A second machine/VM on the same LAN for Ep 10

## Episodes

### 1 — What is a network namespace? (Dec 3, beginner)
- **Concept:** a namespace gives a process its own interfaces, routes, ARP table and firewall rules. A container's network is a namespace.
- **Hands-on:** `ip netns add red`; `ip netns exec red ip a` shows only a DOWN `lo`; bring `lo` up and ping 127.0.0.1.
- **Going deeper:** `lsns -t net`, `/proc/<pid>/ns/net`, why `ip netns` bind-mounts to `/run/netns` (namespace lives without a process).
- **Refs:** https://man7.org/linux/man-pages/man7/network_namespaces.7.html, https://man7.org/linux/man-pages/man8/ip-netns.8.html

### 2 — Wiring two namespaces with a veth pair (Dec 4, beginner)
- **Concept:** a veth pair is a virtual cable; a packet in one end comes out the other.
- **Hands-on:** create `red` + `blue`, a veth pair, move each end in, assign `10.0.0.1/24` and `10.0.0.2/24`, ping.
- **Going deeper:** the `@ifN` suffix in `ip link` reveals the peer's ifindex — how to find which host veth belongs to which namespace.
- **Refs:** https://man7.org/linux/man-pages/man4/veth.4.html

### 3 — Many namespaces, one Linux bridge (Dec 5, beginner)
- **Concept:** point-to-point cables don't scale; a bridge is a virtual switch. Giving the bridge an IP makes it the gateway.
- **Hands-on:** create `br0` (`10.0.0.1/24`), attach 3 namespaces via veths, ping between all of them — this is `docker0` built by hand.
- **Going deeper:** MAC learning, `bridge fdb show`, `bridge link`.
- **Refs:** https://man7.org/linux/man-pages/man8/bridge.8.html

### 4 — Reaching the internet: routing, NAT and iptables (Dec 6, beginner)
- **Concept:** a namespace needs a default route, the host must forward packets, and private IPs must be NATed on the way out.
- **Hands-on:** default route via `br0`, `sysctl net.ipv4.ip_forward=1`, `iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -j MASQUERADE`, then `curl` out.
- **Going deeper:** packet path through PREROUTING → FORWARD → POSTROUTING; connection tracking with `conntrack -L`; why a FORWARD policy of DROP blocks you.
- **Refs:** https://man7.org/linux/man-pages/man8/iptables.8.html

### 5 — Docker's default bridge, demystified (Dec 7, beginner → intermediate)
- **Concept:** Docker automates Eps 1–4: `docker0` = your `br0`, one veth per container, a MASQUERADE rule.
- **Hands-on:** `docker network inspect bridge`; match a container's `eth0@ifN` to its host veth; view Docker's NAT rule.
- **New tool:** `nsenter -t <pid> -n` — run host tools inside a container's namespace (works on images without `ip`).
- **Going deeper:** changing the subnet (`bip`, `default-address-pools` in `daemon.json`) when `172.17.0.0/16` clashes with a VPN/office network.
- **Refs:** https://docs.docker.com/engine/network/drivers/bridge/, https://man7.org/linux/man-pages/man1/nsenter.1.html

### 6 — How `-p 8080:80` actually works (Dec 8, intermediate)
- **Concept:** publishing a port = a DNAT rule rewriting `host:8080` → `container:80`, plus `docker-proxy` for cases NAT can't handle (e.g. traffic from localhost).
- **Hands-on:** run nginx with `-p 8080:80`; find the rule in the `DOCKER` chain.
- **New tool:** `tcpdump -i docker0` — watch the rewritten packet hit the container.
- **Going deeper:** `-p 127.0.0.1:8080:80` to avoid exposing to the world; published ports bypass UFW rules because Docker's rules run first.
- **Refs:** https://docs.docker.com/engine/network/packet-filtering-firewalls/

### 7 — User-defined bridges and built-in DNS (Dec 9, intermediate)
- **Concept:** the default bridge has no name resolution; user-defined bridges get Docker's embedded DNS at `127.0.0.11` and their own isolated subnet.
- **Hands-on:** `docker network create app`; two containers ping each other by name; show it fails on the default bridge; read `/etc/resolv.conf` inside.
- **Going deeper:** `--network-alias` for multiple containers behind one name; `--internal` networks with no outbound access.
- **Refs:** https://docs.docker.com/engine/network/drivers/bridge/#differences-between-user-defined-bridges-and-the-default-bridge

### 8 — Network modes: `host`, `none`, `container:` (Dec 10, intermediate)
- **Concept:** `host` = no network namespace of its own; `none` = only `lo`; `container:<name>` = join another container's namespace.
- **Hands-on:** compare `ip a` in each mode; with `container:`, reach an app via `localhost` from a second container.
- **New tool:** `nicolaka/netshoot` attached with `--network container:<name>` — debug a minimal image that has no shell tools.
- **Going deeper:** `host` mode trade-offs (no port mapping, port clashes, no isolation); `none` for untrusted batch jobs.
- **Refs:** https://docs.docker.com/engine/network/drivers/host/, https://docs.docker.com/engine/network/drivers/none/, https://github.com/nicolaka/netshoot

### 9 — Multiple networks with Docker Compose (Dec 11, intermediate)
- **Concept:** a container can join several networks; separating them limits who can talk to whom. Compose creates a project network by default.
- **Hands-on:** compose file with `frontend` and `backend` networks — web on both, db on `backend` only; prove web→db works and frontend→db doesn't. `docker network connect/disconnect` on a live container.
- **Going deeper:** `internal: true` for the db network; one interface per network inside a multi-homed container (`ip a`, `ip route`).
- **Refs:** https://docs.docker.com/compose/how-tos/networking/

### 10 — macvlan and ipvlan (Dec 12, intermediate)
- **Concept:** skip the bridge+NAT — give the container its own IP directly on the LAN. macvlan: unique MAC per container. ipvlan: shares the parent's MAC.
- **Hands-on:** create a macvlan network on the host NIC; reach the container from another LAN machine.
- **Gotcha (key lesson):** the host itself can't reach its macvlan containers; fix with a macvlan shim interface on the host. Many Wi-Fi/cloud networks drop unknown MACs → use ipvlan there.
- **Going deeper:** ipvlan L2 vs L3 mode.
- **Series wrap-up:** one diagram tying every driver/mode back to Eps 1–4.
- **Refs:** https://docs.docker.com/engine/network/drivers/macvlan/, https://docs.docker.com/engine/network/drivers/ipvlan/

## Before publishing each post

- [ ] Run every command on a fresh VM; paste real output
- [ ] Check every reference link opens
- [ ] ~180 lines (160–200)
- [ ] `hugo --minify` passes
