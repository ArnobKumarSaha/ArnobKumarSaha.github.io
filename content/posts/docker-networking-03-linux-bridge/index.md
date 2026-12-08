---
title: "Docker Networking #03: Many Namespaces, One Linux Bridge"
date: 2026-12-08T00:00:00+06:00
draft: false
tags: ["docker", "networking", "linux"]
series: ["Docker Networking"]
weight: 3
summary: "Plug three network namespaces into a Linux bridge, a virtual switch, and give the bridge an IP so the host can talk to them too. This is docker0, built by hand."
---

Last episode we ran a veth cable between `red` and `blue` and got them pinging each other.

One cable for two rooms is fine. But to connect every pair of 10 rooms directly you'd need 45 cables, and adding an 11th room means 10 more.
Today we fix that with one device that every room plugs into.

## Step 1: What is a bridge?

A **Linux bridge** is a virtual switch living in the kernel. A switch is a box with many ports: a frame (an Ethernet packet) that arrives on one port goes out of the port where its destination lives.

Each room now needs only **one** cable, from itself to the bridge:

```text
   ┌── red ───┐       ┌── blue ──┐       ┌── green ─┐
   │ veth-red │       │veth-blue │       │veth-green│
   │ 10.0.0.2 │       │ 10.0.0.3 │       │ 10.0.0.4 │
   └────┬─────┘       └────┬─────┘       └────┬─────┘
        │                  │                  │
   veth-red-br       veth-blue-br       veth-green-br
   ┌────┴──────────────────┴──────────────────┴─────┐
   │              br0   10.0.0.1/24                 │  (host)
   └────────────────────────────────────────────────┘
```

The veth ends inside the namespaces get the IPs. The `-br` ends stay on the host and become **ports** of `br0`.
We also give `br0` itself an IP, `10.0.0.1`, which puts the host on the same network as the rooms.

## Step 2: Create the bridge

```bash
sudo ip link add br0 type bridge
sudo ip addr add 10.0.0.1/24 dev br0
sudo ip link set br0 up
ip addr show br0
```

```text
824: br0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether de:e9:90:d1:56:f9 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.1/24 scope global br0
       valid_lft forever preferred_lft forever
```

We switched it on (`UP`), yet it says `NO-CARRIER` and `state DOWN`. Same as last episode's lone veth end: a switch with nothing plugged in has no live link.

## Step 3: Plug in three rooms

For each room we do what we did last episode, with one new line: `ip link set <dev> master br0` plugs a host-side veth end into the bridge.

```bash
n=2
for ns in red blue green; do
  sudo ip netns add $ns
  sudo ip netns exec $ns ip link set lo up
  sudo ip link add veth-$ns type veth peer name veth-$ns-br
  sudo ip link set veth-$ns netns $ns
  sudo ip link set veth-$ns-br master br0
  sudo ip link set veth-$ns-br up
  sudo ip netns exec $ns ip addr add 10.0.0.$n/24 dev veth-$ns
  sudo ip netns exec $ns ip link set veth-$ns up
  n=$((n + 1))
done
```

`red` gets `10.0.0.2`, `blue` `10.0.0.3`, `green` `10.0.0.4`. Now list the bridge's ports:

```bash
bridge link show
```

```text
825: veth-red-br@if826: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
827: veth-blue-br@if828: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
829: veth-green-br@if830: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
```

- `master br0`: this interface is a port of `br0`.
- `state forwarding`: the port passes traffic.
- `@if826`: the peer's ifindex, the trick from last episode. Interface 826 is `veth-red` inside `red`.

On the test machine this list also had Docker's veths with `master docker0`. Keep that in mind: `docker0` is a bridge just like ours.

With live ports plugged in, `ip -br addr show br0` now reports `br0` as `UP`, no longer `NO-CARRIER`.

## Step 4: Ping everyone

Room to room, through the bridge:

```bash
sudo ip netns exec red ping -c 2 10.0.0.3
# 64 bytes from 10.0.0.3: icmp_seq=1 ttl=64 time=0.034 ms
# 2 packets transmitted, 2 received, 0% packet loss, time 1010ms
```

`red → green` and `blue → green` work the same way: three rooms, three cables, every pair connected.

The host reaches a room, and a room reaches the host, through the bridge's IP:

```bash
ping -c 2 10.0.0.2
# 64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=0.038 ms
sudo ip netns exec green ping -c 2 10.0.0.1
# 64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=0.045 ms
```

Now look at `red`'s ARP table. All of its neighbours sit behind the same interface:

```bash
sudo ip netns exec red ip neigh
```

```text
10.0.0.3 dev veth-red lladdr 42:73:50:07:2e:69 REACHABLE
10.0.0.1 dev veth-red lladdr de:e9:90:d1:56:f9 DELAY
10.0.0.4 dev veth-red lladdr 82:fe:f2:74:8a:7a REACHABLE
```

From `red`'s point of view, it has one cable and three neighbours at the end of it. The bridge is invisible.

## Step 5: Unplug a room

`nomaster` pulls a cable out of the bridge:

```bash
sudo ip link set veth-blue-br nomaster
sudo ip netns exec red ping -c 2 -W 1 10.0.0.3
# 2 packets transmitted, 0 received, 100% packet loss, time 1005ms
sudo ip link set veth-blue-br master br0
sudo ip netns exec red ping -c 2 10.0.0.3
# 2 packets transmitted, 2 received, 0% packet loss, time 1026ms
```

The cable and both IPs never changed. Only the bridge connected them.

## Going deeper

**MAC learning.** How does the bridge know which port leads to `10.0.0.3`? It doesn't look at IPs at all. It reads the **source MAC** of every frame that arrives and remembers which port it came in on. That table is the **FDB** (forwarding database):

```bash
bridge fdb show br br0 | grep -v permanent
```

```text
5e:8f:23:92:9b:3e dev veth-red-br master br0
42:73:50:07:2e:69 dev veth-blue-br master br0
82:fe:f2:74:8a:7a dev veth-green-br master br0
```

Compare with the rooms' MACs: `5e:8f:...` is `veth-red`, `42:73:...` is `veth-blue`. When a frame for `42:73:50:07:2e:69` arrives, the bridge sends it out of `veth-blue-br` only.
For a destination MAC it hasn't learned yet, it **floods**: sends the frame out of every port except the one it came in on.

On the test run these entries were there *before* the first ping. As soon as an interface comes up, it sends a few IPv6 setup packets, and the bridge learns from any frame, not just pings.
The full `bridge fdb show` also lists many `permanent` entries: the ports' own MACs and multicast addresses. Those are fixed, not learned.

**Forgetting.** Learned entries expire if the MAC goes quiet:

```bash
cat /sys/class/net/br0/bridge/ageing_time
# 30000
```

That's in hundredths of a second: 300 seconds.

## Cleanup

```bash
sudo ip netns del red
sudo ip netns del blue
sudo ip netns del green
sudo ip link del br0
```

Deleting each namespace destroys its veth pair, so the bridge's ports disappear with it.

## Recap

- A bridge is a virtual switch: one cable per namespace instead of one per pair.
- `ip link set <dev> master br0` plugs a veth end in; `nomaster` unplugs it.
- Giving the bridge an IP puts the host on the namespaces' network.
- The bridge forwards by MAC, learned from source addresses into the FDB (`bridge fdb show`).

**Next episode:** `red` can reach the host but not the internet. We add a default route, turn on forwarding and NAT, and `curl` out.

## References

- [bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html)
- [ip-link(8)](https://man7.org/linux/man-pages/man8/ip-link.8.html)
- [Linux kernel docs: Ethernet Bridging](https://docs.kernel.org/networking/bridge.html)
- [sysfs bridge attributes (ageing_time)](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-net)
