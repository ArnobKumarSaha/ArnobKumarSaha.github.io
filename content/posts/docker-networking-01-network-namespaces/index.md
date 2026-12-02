---
title: "Docker Networking #01: What Is a Network Namespace?"
date: 2026-12-02T00:00:00+06:00
draft: false
tags: ["docker", "networking", "linux"]
series: ["Docker Networking"]
weight: 1
summary: "Before touching Docker, build the thing every container network starts from: a Linux network namespace."
---

Welcome to a 10-part series on Docker networking. We start with **no Docker at all**.
Docker doesn't invent networking. It uses features already in the Linux kernel. Learn those by hand first, and Docker networking will make sense when we get to it.

Today's goal: create an empty, isolated network, look inside it, and prove it really is isolated.

## Your lab

You need a Linux machine where you have root. A throwaway VM is best.
(Docker Desktop won't work. It runs Linux inside a hidden VM, so you can't see the parts we want to look at.)

```bash
ip -V
# ip utility, iproute2-6.1.0, libbpf 1.3.0
```

## Step 1: Look at your host's network first

To see what "isolated" means, start with what's *not* isolated: your normal machine.

```bash
ip link       # network interfaces
ip addr       # IP addresses on those interfaces
ip route      # where packets go
```

You'll see `lo` (loopback), your real network card (`eth0`, `ens3`...), and a default route to your router.
Every program on this machine shares this **one** set of interfaces, addresses, routes, and ports.
That's why two programs can't both listen on port 8000.

## Step 2: What is a network namespace?

A **network namespace** is a separate copy of the kernel's network stack. Each namespace has its own:

- network interfaces
- IP addresses and routing table
- firewall (iptables) rules
- ports: port 8000 in one namespace has nothing to do with port 8000 in another

Think of an office building. The host is the main office. A namespace is a new, empty room with no network cable.
Whatever happens in that room stays there until you run a cable in.

**Every Docker container gets a room like this.** That's why each container has its own `eth0` and its own IP.

## Step 3: Create one and look inside

```bash
sudo ip netns add red
ip netns list
# red
```

`ip netns exec <name> <command>` runs a command *inside* the namespace:

```bash
sudo ip netns exec red ip link
```

```text
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

```bash
sudo ip netns exec red ip route     # prints nothing
```

Compare that with Step 1: no `eth0`, no routes, only a loopback interface, and it's `DOWN`. The room is completely empty.

## Step 4: Even localhost doesn't work yet

```bash
sudo ip netns exec red ping -c 2 127.0.0.1
# ping: connect: Network is unreachable
```

Because `lo` is down, the namespace can't even talk to itself. Bring it up:

```bash
sudo ip netns exec red ip link set lo up
sudo ip netns exec red ip addr
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
```

`lo` is now `UP` and has its addresses: `127.0.0.1` for IPv4 and `::1` for IPv6. Try again:

```bash
sudo ip netns exec red ping -c 2 127.0.0.1
# 64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.016 ms
# 64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.016 ms
# 2 packets transmitted, 2 received, 0% packet loss
```

Docker does the same: it brings up `lo` in every container it creates.

## Step 5: Prove the isolation with two web servers

We'll run two web servers on **the same port**. Normally that's impossible.

```bash
mkdir -p /tmp/host-site /tmp/red-site
echo "hello from the HOST" > /tmp/host-site/index.html
echo "hello from RED"      > /tmp/red-site/index.html

python3 -m http.server 8000 --bind 127.0.0.1 --directory /tmp/host-site &
```

Try to start a **second** one on the host, same port:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory /tmp/red-site
# OSError: [Errno 98] Address already in use
```

As expected. Now start it inside `red` instead:

```bash
sudo ip netns exec red python3 -m http.server 8000 --bind 127.0.0.1 --directory /tmp/red-site &
```

No error. Ask each one for its page:

```bash
curl 127.0.0.1:8000
# hello from the HOST

sudo ip netns exec red curl 127.0.0.1:8000
# hello from RED
```

Same address, same port, two different answers. Each namespace has its own `127.0.0.1` and its own port 8000.
This is why ten nginx containers can all listen on port 80.

Tip: run `sudo ip netns exec red bash` to get a shell inside `red`.
Run `ip addr` there and you'll see only `lo`, but `ls ~` still shows your files. **Only the network is isolated.** Docker isolates files and processes too, using other kinds of namespaces. Type `exit` to leave.

## Going deeper

```bash
readlink /proc/$$/ns/net
# net:[4026533150]          <- your shell's namespace

sudo ip netns exec red readlink /proc/self/ns/net
# net:[4026534320]          <- a different number = a different namespace
```

Your numbers will differ. What matters is that the two are different. Now list every network namespace while the `red` web server is still running:

```bash
sudo lsns -t net
```

```text
        NS TYPE NPROCS   PID USER NETNSID    NSFS           COMMAND
4026533150 net       3     1 root unassigned                bash
4026534320 net       1  2112 root unassigned /run/netns/red python3 -m http.server 8000 ...
```

- Every process belongs to exactly one network namespace. `/proc/<pid>/ns/net` shows which one.
- A namespace normally disappears when its last process exits.
  `ip netns add` keeps `red` alive by bind-mounting it at `/run/netns/red`.
- That's the `NSFS` column above: `red` is pinned at `/run/netns/red`, and our Python server is the process living inside it.

## Cleanup

```bash
sudo pkill -f "http.server 8000"
sudo ip netns del red
rm -rf /tmp/host-site /tmp/red-site
```

Stop the servers *before* deleting the namespace. `ip netns del` only removes the name; a namespace with a process still running in it stays alive until that process exits.

## Recap

- A network namespace is a separate, empty copy of the network stack: just a `DOWN` loopback.
- Ports and addresses in one namespace don't clash with another.
- Every container runs inside one.

Right now `red` is an island: it can't reach the host or anything else. **Next episode:** we run our first cable into the room with a *veth pair* and get two namespaces talking.

## References

- [network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
