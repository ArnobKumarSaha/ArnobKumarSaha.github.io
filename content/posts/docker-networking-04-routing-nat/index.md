---
title: "Docker Networking #04: Reaching the Internet: Routing, NAT and iptables"
date: 2026-12-09T00:00:00+06:00
draft: false
tags: ["docker", "networking", "linux"]
series: ["Docker Networking"]
weight: 4
summary: "Give a namespace a way out: a default route, a host that forwards packets, and a MASQUERADE rule that hides private addresses behind the host's own."
---

Last episode we plugged namespaces into `br0` and they could reach each other and the host.

But try to reach anything beyond the host and you hit a wall. Today we fix that with three pieces: a route out, a host that forwards packets, and an address swap called NAT. Each piece is one command, and we'll watch each failure before we fix it.

We need one room, `red`, plugged into `br0` with the gateway at `10.0.0.1`. These are last episode's commands for a single room:

```bash
sudo ip link add br0 type bridge && sudo ip addr add 10.0.0.1/24 dev br0 && sudo ip link set br0 up
sudo ip netns add red && sudo ip netns exec red ip link set lo up
sudo ip link add veth-red type veth peer name veth-red-br
sudo ip link set veth-red netns red && sudo ip link set veth-red-br master br0 up
sudo ip netns exec red ip addr add 10.0.0.2/24 dev veth-red
sudo ip netns exec red ip link set veth-red up
```

Here is the whole path we're building. A packet from `red` goes through the bridge into the host, and the host sends it out of its real network card (`enp11s0` on the test machine; yours may be `eth0` or `ens3`):

```text
 ┌── red ─────────┐        ┌──────── host ─────────────────────┐
 │ veth-red       │        │ br0          routing   enp11s0    │      ┌────────┐
 │ 10.0.0.2  ─────┼────────┼─► 10.0.0.1 ──► + NAT ──► 10.2.0.223┼─────►│ router │──► internet
 │ default via    │        │                                   │      │10.2.0.1│
 │   10.0.0.1     │        └───────────────────────────────────┘      └────────┘
 └────────────────┘
```

## Step 1: No route, no way out

`1.1.1.1` is a public DNS server that answers pings. Try it from `red`:

```bash
sudo ip netns exec red ping -c 2 -W 1 1.1.1.1
# ping: connect: Network is unreachable
```

The packet never even left. To see why, look at `red`'s **routing table**, the list the kernel checks to decide where each packet goes:

```bash
sudo ip netns exec red ip route
# 10.0.0.0/24 dev veth-red proto kernel scope link src 10.0.0.2
```

There is one line, and the kernel added it on its own when we assigned `10.0.0.2/24`. It says "`10.0.0.x` addresses are directly on `veth-red`." `1.1.1.1` matches no line, so the kernel gives up. The host has the line `red` is missing. Ask it where `1.1.1.1` would go:

```bash
sudo ip route get 1.1.1.1
# 1.1.1.1 via 10.2.0.1 dev enp11s0 src 10.2.0.223 uid 0
```

This comes from the host's **default route**: "for anything I don't know, hand it to the router at `10.2.0.1`." The **gateway** is the next hop that handles traffic you can't deliver yourself.

## Step 2: Add a default route

`red`'s gateway is the bridge, `10.0.0.1`. That address belongs to the host, so the host becomes `red`'s router:

```bash
sudo ip netns exec red ip route add default via 10.0.0.1
sudo ip netns exec red ip route get 1.1.1.1
# 1.1.1.1 via 10.0.0.1 dev veth-red src 10.0.0.2 uid 0
sudo ip netns exec red ping -c 2 -W 1 1.1.1.1
# 2 packets transmitted, 0 received, 100% packet loss, time 1011ms
```

No more "unreachable", but no reply either. Something further along is missing.

## Step 3: Let the host forward

A Linux machine normally keeps only the packets addressed to itself. Passing a packet from one interface to another, from `br0` to `enp11s0`, is **forwarding**, and a kernel switch controls it:

```bash
sysctl net.ipv4.ip_forward
# net.ipv4.ip_forward = 1
sudo sysctl -w net.ipv4.ip_forward=1     # only if yours shows 0
```

On the test machine it was already `1`, turned on by Docker and other tools there. The kernel default is `0`.

The firewall gets a say too. **iptables** is the command that manages the kernel's packet-filtering rules. Rules live in **chains**, and every forwarded packet walks the `FORWARD` chain. If no rule matches, the chain's **policy** decides what happens to the packet:

```bash
sudo iptables -S FORWARD
# -P FORWARD ACCEPT
# -A FORWARD -j DOCKER-USER   (and more Docker, Tailscale and libvirt chains)
```

`-P FORWARD ACCEPT` means forwarded packets pass by default. If you see `-P FORWARD DROP` instead, allow `br0` traffic out and its replies back in:

```bash
sudo iptables -I FORWARD -i br0 ! -o br0 -j ACCEPT
sudo iptables -I FORWARD -o br0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

With forwarding on, the ping still fails on the test machine. So let's watch the host's network card with `tcpdump`, a tool that prints every packet passing through an interface:

```bash
sudo tcpdump -ni enp11s0 icmp and host 1.1.1.1      # terminal 1
sudo ip netns exec red ping -c 2 -W 1 1.1.1.1      # terminal 2
```

```text
19:38:15.220107 IP 10.0.0.2 > 1.1.1.1: ICMP echo request, id 2635, seq 1, length 64
19:38:16.242765 IP 10.0.0.2 > 1.1.1.1: ICMP echo request, id 2635, seq 2, length 64
```

The host forwards the pings. They leave the machine with the source address `10.0.0.2`. That address exists only inside this host, and the router at `10.2.0.1` has never heard of it. No reply ever comes back.

## Step 4: NAT, borrowing the host's address

`10.0.0.0/24` is a **private** range (RFC 1918). Routers on the internet are expected to filter out routes to private networks. A packet from `10.0.0.2` needs a source address the outside world can send replies to.

**NAT** (Network Address Translation) rewrites addresses on packets as they pass through. **MASQUERADE** is the NAT flavour that swaps the source for the address of the outgoing interface:

```bash
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 ! -o br0 -j MASQUERADE
```

The rule reads: in the `nat` table, in the `POSTROUTING` chain (the last stop before a packet leaves), for packets **from** `10.0.0.0/24` that **don't** go back out `br0`, masquerade. Ping with `tcpdump` running:

```text
19:38:23.260433 IP 10.2.0.223 > 1.1.1.1: ICMP echo request, id 2794, seq 1, length 64
19:38:23.262414 IP 1.1.1.1 > 10.2.0.223: ICMP echo reply, id 2794, seq 1, length 64
```

`ping` now reports `64 bytes from 1.1.1.1: icmp_seq=1 ttl=53 time=2.02 ms` and `0% packet loss`. On the wire, the request now leaves as `10.2.0.223`, the host's own address. The reply comes back to the host, and the host rewrites it to `10.0.0.2` and hands it to `red`.

## Step 5: curl out

```bash
sudo ip netns exec red curl -sS -o /dev/null -w '%{http_code}\n' http://1.1.1.1
# 301
sudo ip netns exec red curl -sS -o /dev/null -w '%{http_code}\n' https://example.com
# curl: (6) Could not resolve host: example.com
```

The IP works, but the name doesn't. `red` shares the host's `/etc/resolv.conf`, which on the test machine says `nameserver 127.0.0.53`. That's a resolver listening on the **host's** loopback. Inside `red`, `127.0.0.53` is `red`'s own `lo`, as we saw in Ep 1, and nothing listens there. `ip netns exec` has a fix: a file in `/etc/netns/<name>/` replaces the matching file in `/etc` for that namespace only:

```bash
sudo mkdir -p /etc/netns/red
echo "nameserver 1.1.1.1" | sudo tee /etc/netns/red/resolv.conf
sudo ip netns exec red curl -sS -o /dev/null -w '%{http_code}\n' https://example.com
# 200
```

## Going deeper

**The packet's path.** Inside the host, our outbound packet passes through these iptables chains: `PREROUTING` (arrives on `br0`), a routing decision (goes out `enp11s0`), `FORWARD` (passes through), and `POSTROUTING` (MASQUERADE swaps the source). The reply walks the same path the other way.

**Connection tracking.** How does the host know which reply belongs to `red`? The kernel's **conntrack** table remembers every connection and its address swap. Look at the counters on our rule:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

```text
 pkts bytes target     prot opt in     out     source               destination
    4   261 MASQUERADE  0    --  *      !br0    10.0.0.0/24          0.0.0.0/0
```

`red` sent far more than 4 packets: pings, a DNS lookup, two HTTP requests. The `nat` table "is consulted when a packet that creates a new connection is encountered", so the rule matched the first packet of each connection. conntrack applied the same swap to every packet after it. `conntrack -L` (package `conntrack`) lists the tracked entries.

**When FORWARD is DROP.** Docker's docs say that if Docker turns `ip_forward` on itself, it also sets the firewall "to drop forwarded packets unless they are explicitly accepted". On such a machine, `red`'s traffic needs Step 3's two `ACCEPT` rules. Our test machine's policy was `ACCEPT`, so we couldn't show this case here.

## Cleanup

```bash
sudo iptables -t nat -D POSTROUTING -s 10.0.0.0/24 ! -o br0 -j MASQUERADE
sudo ip netns del red
sudo ip link del br0
sudo rm -r /etc/netns/red
```

If you added the two `FORWARD` rules, delete them with the same arguments and `-D` instead of `-I`. If you flipped `ip_forward` from `0`, set it back.

## Recap

- A namespace needs a default route to reach anything beyond its own subnet; here, the bridge IP.
- The host must forward (`net.ipv4.ip_forward=1`, and a `FORWARD` chain that lets the traffic through).
- Private source addresses get no replies; MASQUERADE swaps them for the host's address, and conntrack swaps replies back.
- `/etc/netns/<name>/resolv.conf` gives a namespace its own DNS server.

**Next episode:** we install Docker, start a container, and find our bridge, veth, route and MASQUERADE rule already built for us, under new names.

## References

- [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [ip-netns(8): /etc/netns](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- [Kernel docs: ip_forward](https://docs.kernel.org/networking/ip-sysctl.html)
- [iptables(8)](https://man7.org/linux/man-pages/man8/iptables.8.html) and [iptables-extensions(8): MASQUERADE](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [Docker docs: Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
