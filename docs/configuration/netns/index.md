---
myst:
  html_meta:
    description: |
      VyOS can create Linux network namespaces and place dummy and
      virtual-ethernet interfaces inside them, so that an interface and its
      addressing live in a separate network stack.
    keywords: netns, network namespace, namespace, container, isolation,
      dummy interface, virtual ethernet
---

(netns)=

# Network namespaces

A Linux network namespace is a separate network stack with its own
interfaces, addresses and routing table. VyOS can create network namespaces
and move interfaces into them, which is useful when an interface must be
handed to another consumer, such as a container runtime, and must not be part
of the main routing domain.

Unlike a VRF, a network namespace is not a routing table that VyOS routes
into: an interface placed in a namespace is simply moved out of the default
namespace.

## Configuration

```{cfgcmd} set netns name \<name\>

**Create a network namespace.**

The name may contain alphanumeric characters, hyphens and underscores, and
must not exceed 100 characters.
```

Example:

```none
set netns name red
```

```{cfgcmd} set netns name \<name\> description \<text\>

**Add a description to the namespace.**
```

Example:

```none
set netns name red description 'Container side network'
```

```{cfgcmd} set interfaces \<type\> \<interface\> netns \<name\>

**Place an interface inside the specified network namespace.**

The namespace must already be configured under `set netns name`.
```

Example:

```none
set interfaces virtual-ethernet veth0 netns red
set interfaces dummy dum0 netns red
```

```{note}
Only the `dummy` and `virtual-ethernet` interface types currently expose the
`netns` option. Other interface types cannot be moved into a namespace from
the VyOS CLI.
```

## Behavior

Namespaces are created with `ip netns add` and removed with `ip netns del`;
they are visible in `/run/netns/<name>`. An interface is moved with
`ip link set dev <interface> netns <name>`, and its addresses and DHCP client
are then configured inside that namespace.

A namespace cannot be removed while it still contains member interfaces. The
commit fails with:

```none
Cannot remove network namespace "red", it still has member interfaces!
```

Remove the `netns` option from the member interfaces first, then delete the
namespace.

## Limitations

While an interface is inside a network namespace, VyOS does not apply several
features to it, because they are configured in the default namespace:

- VRF assignment
- TCP MSS clamping
- IPv4 and IPv6 source validation
- Traffic mirroring and redirect
- MTU, IPv6 and sysctl tuning

Those settings must be applied by whatever runs inside the namespace.

## Example

Hand a virtual ethernet interface to a container runtime, while leaving a
dummy interface in the same namespace for management:

```none
set netns name red description 'Container side network'
set interfaces virtual-ethernet veth0 netns red
set interfaces dummy dum0 netns red
```

To check the result, list the namespaces and the interfaces inside one of
them:

```none
ip netns list
ip netns exec red ip link show
```
