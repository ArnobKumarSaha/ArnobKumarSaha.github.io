---
title: "Docker Networking #02: Wiring Two Namespaces with a veth Pair"
date: 2026-12-03T00:00:00+06:00
draft: false
tags: ["docker", "networking", "linux"]
series: ["Docker Networking"]
weight: 2
summary: "Run the first cable between two network namespaces with a veth pair, give each end an IP, and get them pinging each other."
---

Last episode we built `red`, a network namespace: an empty room with only a loopback interface. It could talk to itself, and nothing else.

Today we run a cable between two rooms and get them talking.

## Step 1: What is a veth pair?

A **veth pair** ("virtual Ethernet") is two network interfaces joined like the two ends of a cable.
A packet sent into one end comes out of the other. Always. There's no third end.

The trick: each end can live in a **different** namespace. Put one end in `red`, the other in `blue`, and the rooms are connected.

```text
   ┌────────── red ──────────┐            ┌────────── blue ─────────┐
   │                         │            │                         │
   │  veth-red  10.0.0.1/24  ├────────────┤  veth-blue  10.0.0.2/24 │
   │                         │  veth pair │                         │
   └─────────────────────────┘            └─────────────────────────┘
```

This is exactly how a Docker container gets its `eth0`: one end of a veth pair sits inside the container, the other stays on the host.

## Step 2: Create two namespaces

Same as last episode, now twice, with `lo` up in each:

```bash
sudo ip netns add red
sudo ip netns add blue
sudo ip netns exec red  ip link set lo up
sudo ip netns exec blue ip link set lo up
```

## Step 3: Create the cable

```bash
sudo ip link add veth-red type veth peer name veth-blue
```

This one command creates **both** ends at once, on the host:

```bash
ip link show veth-red
ip link show veth-blue
```

```text
491: veth-red@veth-blue: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 56:70:da:a8:8b:07 brd ff:ff:ff:ff:ff:ff
490: veth-blue@veth-red: <BROADCAST,MULTICAST,M-DOWN> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 42:73:50:07:2e:69 brd ff:ff:ff:ff:ff:ff
```

- `491:` is the **ifindex**, the kernel's number for the interface. Yours will differ.
- `veth-red@veth-blue` means "`veth-red`, whose other end is `veth-blue`".
- `state DOWN`: a new interface starts switched off.
- `link/ether ...` is a MAC address. Each end gets its own, like a real network card.

## Step 4: Plug each end into a room

`ip link set <dev> netns <name>` moves an interface into a namespace.

```bash
sudo ip link set veth-red  netns red
sudo ip link set veth-blue netns blue
ip link show veth-red
# Device "veth-red" does not exist.
```

An interface lives in exactly one namespace, so moving it means it leaves the host. Look inside `red`:

```bash
sudo ip netns exec red ip link
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
491: veth-red@if490: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 5e:8f:23:92:9b:3e brd ff:ff:ff:ff:ff:ff link-netns blue
```

`red` now has a second interface. Two things changed in its line:
- `@veth-blue` became `@if490`. From inside `red`, the peer's name isn't visible, so `ip` shows its ifindex instead.
- `link-netns blue` tells you which namespace the other end lives in.

## Step 5: Give each end an IP and switch it on

```bash
sudo ip netns exec red  ip addr add 10.0.0.1/24 dev veth-red
sudo ip netns exec blue ip addr add 10.0.0.2/24 dev veth-blue
```

`10.0.0.1/24` means "my address is `10.0.0.1`, and every address from `10.0.0.0` to `10.0.0.255` is on my local network".
Now switch on only the `red` end:

```bash
sudo ip netns exec red ip link set veth-red up
sudo ip netns exec red ip link show veth-red
# 491: veth-red@if490: <NO-CARRIER,BROADCAST,MULTICAST,UP> ... state LOWERLAYERDOWN ...
```

`UP` means we switched it on. `NO-CARRIER` means nothing is live at the far end: `veth-blue` is still off. Switch it on:

```bash
sudo ip netns exec blue ip link set veth-blue up
sudo ip netns exec red ip addr show veth-red
```

```text
491: veth-red@if490: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 5e:8f:23:92:9b:3e brd ff:ff:ff:ff:ff:ff link-netns blue
    inet 10.0.0.1/24 scope global veth-red
       valid_lft forever preferred_lft forever
    inet6 fe80::5c8f:23ff:fe92:9b3e/64 scope link tentative
       valid_lft forever preferred_lft forever
```

`NO-CARRIER` is gone and `LOWER_UP` appears: the cable has a live end on both sides.

## Step 6: Ping across the cable

```bash
sudo ip netns exec red ping -c 2 10.0.0.2
```

```text
PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=0.030 ms
64 bytes from 10.0.0.2: icmp_seq=2 ttl=64 time=0.017 ms

--- 10.0.0.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1061ms
```

Two isolated rooms, talking. How did `red` know to use `veth-red`? Check its routing table:

```bash
sudo ip netns exec red ip route
# 10.0.0.0/24 dev veth-red proto kernel scope link src 10.0.0.1
```

Last episode this printed nothing. Adding `10.0.0.1/24` made the kernel add this route: "anything in `10.0.0.0/24` goes straight out of `veth-red`."

Before sending, `red` needs `blue`'s MAC address. It asked with **ARP** (Address Resolution Protocol: "who has `10.0.0.2`?") and remembered the answer:

```bash
sudo ip netns exec red ip neigh
# 10.0.0.2 dev veth-red lladdr 42:73:50:07:2e:69 REACHABLE
```

That MAC is `veth-blue`'s from Step 3. The answer really came from the other end of the cable.

## Going deeper

**Finding a veth's peer.** On a real Docker host you'll see dozens of `veth...` interfaces and need to know which container each belongs to.
The `@ifN` suffix is the answer: it's the peer's ifindex. Inside `red` we saw `veth-red@if490`, so its peer is interface 490. Ask `blue` for interface 490 and you get a match:

```bash
sudo ip netns exec blue ip -o link | grep '^490:'
# 490: veth-blue@if491: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ... link-netns red
```

Each end points at the other: 491 → 490 and 490 → 491. The same trick matches a container's `eth0` to its host-side veth.

**A shorter way to type it.** `sudo ip -n red addr` is shorthand for `sudo ip netns exec red ip addr`.

## Cleanup

```bash
sudo ip netns del red
sudo ip netns del blue
```

Deleting a namespace destroys the interfaces inside it, and a veth pair can't exist with one end, so both ends go.

## Recap

- A veth pair is a virtual cable: two interfaces, and whatever goes into one comes out the other.
- Moving each end into a different namespace connects the two namespaces.
- Adding an IP with a `/24` adds a route for that network; ARP finds the peer's MAC.
- `@ifN` in `ip link` is the peer's ifindex: that's how you trace a veth to its other end.

**Next episode:** cables between every pair of rooms don't scale. We build a virtual switch, a Linux *bridge*, and plug three namespaces into it.

## References

- [veth(4)](https://man7.org/linux/man-pages/man4/veth.4.html)
- [ip-link(8)](https://man7.org/linux/man-pages/man8/ip-link.8.html)
- [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- [ip-neighbour(8)](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html)
