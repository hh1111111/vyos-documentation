---
myst:
  html_meta:
    description: |
      EIGRP is an advanced distance-vector routing protocol originally
      developed by Cisco and published as an informational RFC. VyOS runs
      the FRR eigrpd implementation, supports redistribution, passive
      interfaces, variance and VRF instances.
    keywords: eigrp, enhanced interior gateway routing protocol, distance
      vector, asn, autonomous system, redistribute, variance, vrf
---

(eigrp)=

# EIGRP

{abbr}`EIGRP (Enhanced Interior Gateway Routing Protocol)` is an advanced
distance-vector routing protocol originally developed by Cisco and published
as [RFC 7868](https://datatracker.ietf.org/doc/html/rfc7868).

EIGRP routers exchange routes with their neighbors, keep a topology table of
feasible successors, and converge quickly after a link change. It is an
interior gateway protocol and runs within a single autonomous system, which
is identified by an AS number.

In VyOS, EIGRP is implemented by the FRR `eigrpd` daemon.

## General configuration

```{cfgcmd} set protocols eigrp system-as \<1-65535\>

**Configure the autonomous system number of the EIGRP process.**

The option is mandatory: a commit fails with
`EIGRP system-as must be defined!` if it is not set.
```

Example:

```none
set protocols eigrp system-as 64512
```

```{cfgcmd} set protocols eigrp network \<ipv4net\>

**Enable EIGRP on all interfaces whose addresses fall within the specified
network.**

The command can be repeated to enable EIGRP on several networks.
```

Example:

```none
set protocols eigrp network 192.0.2.0/24
set protocols eigrp network 198.51.100.0/24
```

```{cfgcmd} set protocols eigrp router-id \<ipv4\>

**Override the router ID.**

If it is not configured, the router ID is derived from the interfaces that
participate in EIGRP.
```

Example:

```none
set protocols eigrp router-id 192.0.2.1
```

```{cfgcmd} set protocols eigrp passive-interface \<interface\>

**Enable passive mode on the specified interface.**

A passive interface does not form EIGRP adjacencies and does not send
updates, but the networks behind it are still advertised. The command can be
repeated.
```

Example:

```none
set protocols eigrp passive-interface eth1
```

## Metric and path selection

```{cfgcmd} set protocols eigrp maximum-paths \<1-32\>

**Configure the maximum number of equal-cost paths used for load
balancing.**
```

Example:

```none
set protocols eigrp maximum-paths 4
```

```{cfgcmd} set protocols eigrp variance \<1-128\>

**Configure the metric variance multiplier used for unequal-cost load
balancing.**

A path is used when its metric is not worse than the best metric multiplied
by this value. The default value is 1, which disables unequal-cost load
balancing.
```

Example:

```none
set protocols eigrp variance 2
```

```{cfgcmd} set protocols eigrp metric weights \<0-255\>

**Configure the K1 metric coefficient.**

The classic EIGRP metric combines bandwidth and delay by default. VyOS
exposes only the K1 coefficient, so the remaining coefficients stay at their
default values.
```

Example:

```none
set protocols eigrp metric weights 1
```

## Redistribution

```{cfgcmd} set protocols eigrp redistribute \<bgp|connected|nhrp|ospf|rip|babel|static|vnc\>

**Redistribute routes from the specified source into EIGRP.**

The command can be repeated to redistribute several sources.
```

Example:

```none
set protocols eigrp redistribute connected
set protocols eigrp redistribute static
```

```{note}
Unlike `protocols rip`, the EIGRP `redistribute` option does not accept a
`route-map` or a `metric` parameter, so redistribution filters and metrics
cannot be set from the CLI.
```

## VRF support

EIGRP can run inside a VRF. In that case the configuration lives under the
VRF, and the VRF must already exist:

```none
set vrf name red
set vrf name red table 100
set vrf name red protocols eigrp system-as 64512
set vrf name red protocols eigrp network 10.10.0.0/24
```

## Example

Two routers that exchange the `192.0.2.0/24` and `198.51.100.0/24` networks,
with the LAN interface kept passive:

**Router 1:**

```none
set interfaces ethernet eth0 address 192.0.2.1/24
set interfaces ethernet eth1 address 10.0.12.1/30
set protocols eigrp system-as 64512
set protocols eigrp network 192.0.2.0/24
set protocols eigrp network 198.51.100.0/24
set protocols eigrp network 10.0.12.0/30
set protocols eigrp passive-interface eth0
set protocols eigrp redistribute connected
```

**Router 2:**

```none
set interfaces ethernet eth0 address 198.51.100.1/24
set interfaces ethernet eth1 address 10.0.12.2/30
set protocols eigrp system-as 64512
set protocols eigrp network 192.0.2.0/24
set protocols eigrp network 198.51.100.0/24
set protocols eigrp network 10.0.12.0/30
set protocols eigrp passive-interface eth0
set protocols eigrp redistribute connected
```

## Known limitations

- Only the K1 metric coefficient can be configured; K2 to K5 keep their
  default values.
- `redistribute` accepts neither a route-map nor a metric.
- VyOS does not provide dedicated operational commands for EIGRP, so the
  learned routes are visible through the regular `show ip route` output.
