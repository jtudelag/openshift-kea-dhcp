# Kea DHCP on OpenShift with CUDNs

Proof of concept for running [Kea DHCP](https://www.isc.org/kea/) servers as containers in OpenShift, using [Cluster User-Defined Networks (CUDNs)](https://docs.openshift.com/container-platform/latest/networking/cluster-network-operator.html) to attach Kea pods to VLAN segments.
NOTE: For simplicty purposes this PoC uses CUDN Layer 2, but CUDN localnets are a more realistic production scenario.

Each Kea instance is deployed as a StatefulSet connected to a CUDN (with IPAM disabled), serving DHCP on the corresponding VLAN.

## Hardening

Both the Containerfile and the OpenShift manifests have been hardened beyond the defaults:

**Container image:**
- Linux file capabilities (`CAP_NET_RAW`, `CAP_NET_BIND_SERVICE`) are set on the `kea-dhcp4` binary at build time with `setcap`, so the container never needs `allowPrivilegeEscalation: true`.

**OpenShift manifests:**
- Custom SCC based on `restricted-v2` (OpenShift's most restrictive default). Only additions: `NET_RAW` and `NET_BIND_SERVICE` capabilities, which Kea requires. Stricter than `restricted-v2` in that it enforces `readOnlyRootFilesystem` and limits allowed volume types.
- All capabilities dropped (`ALL`), only `NET_RAW` and `NET_BIND_SERVICE` added back.
- Read-only root filesystem; writable paths (`/var/lib/kea`, `/var/run/kea`, `/tmp`) use `emptyDir` or PVCs.
- Runs as non-root with `RuntimeDefault` seccomp profile.
- `automountServiceAccountToken: false` to avoid exposing the API token.
- `hostNetwork`, `hostPID`, and `hostIPC` explicitly disabled.
- Dedicated ServiceAccount with a Role scoped only to using the custom SCC.

## Architecture

Namespaces use double-line borders (`══`), workloads and CUDNs use single-line borders (`──`).

```
┌──────────────────────────────────── OpenShift Cluster ────────────────────────────────────┐
│                                                                                           │
│ ╔═══════════════════════════════════════════════════════════════════════════════════╗     │
│ ║ NS: kea-dhcp-servers  (vlan=all, dhcp=true)                                       ║     │
│ ║                                                                                   ║     │
│ ║  ┌───────────────────────────┐         ┌───────────────────────────┐              ║     │
│ ║  │ STS: kea-dhcp4-vlan-10    │         │ STS: kea-dhcp4-vlan-20    │              ║     │
│ ║  │ IP: 192.168.10.2/24       │         │ IP: 192.168.20.2/24       │              ║     │
│ ║  │ Pool: .100-.200           │         │ Pool: .100-.200           │              ║     │
│ ║  └─────────────┬─────────────┘         └─────────────┬─────────────┘              ║     │
│ ╚════════════════╪══════════════════════════════════════╪═══════════════════════════╝     │
│                  │                                      │                                 │
│        ┌─────────┴───────┐                    ┌─────────┴───────┐       ┌────────────────┐│
│        │ cudn-vlan-10    │                    │ cudn-vlan-20    │       │ cudn-vlan-30   ││
│        │ Layer2          │                    │ Layer2          │       │ Layer2         ││
│        │ IPAM: Disabled  │                    │ IPAM: Disabled  │       │ IPAM:Persistent││
│        │ 192.168.10.0/24 │                    │ 192.168.20.0/24 │       │ 192.168.30.0/24││
│        └─────────────────┘                    └─────────────────┘       └────────────────┘│
│                                                                                           │
│ ╔════════════════════════════════╗  ╔══════════════════════════════════╗                  │
│ ║ NS: tenant-red-vlan-10         ║  ║ NS: tenant-shared                ║                  │
│ ║ vlan=10, dhcp=true             ║  ║ vlan=all, dhcp=true              ║                  │
│ ║                                ║  ║                                  ║                  │
│ ║  ┌──────────────────────────┐  ║  ║  ┌────────────────────────────┐  ║                  │
│ ║  │ VM: rhel9-vm-red-        │  ║  ║  │ VM: rhel9-vm-tenant-       │  ║                  │
│ ║  │     tenant-10            │  ║  ║  │     shared                 │  ║                  │
│ ║  │ net1: cudn-vlan-10       │  ║  ║  │ net1: cudn-vlan-10         │  ║                  |
│ ║  └──────────────────────────┘  ║  ║  │ net2: cudn-vlan-20         │  ║                  │
│ ║                                ║  ║  └────────────────────────────┘  ║                  │
│ ╚════════════════════════════════╝  ╚══════════════════════════════════╝                  │
│                                                                                           │
│ ╔════════════════════════════════╗  ╔══════════════════════════════════╗                  │
│ ║ NS: tenant-blue-vlan-20        ║  ║ NS: tenant-pink-vlan-30-static   ║                  │
│ ║ vlan=20, dhcp=true             ║  ║ vlan=30, dhcp=false              ║                  │
│ ║                                ║  ║                                  ║                  │
│ ║  ┌──────────────────────────┐  ║  ║  ┌────────────────────────────┐  ║                  │
│ ║  │ VM: rhel9-vm-blue-       │  ║  ║  │ VM: rhel9-vm-pink-         │  ║                  │
│ ║  │     tenant-20-only       │  ║  ║  │     tenant-30              │  ║                  │
│ ║  │ net1: cudn-vlan-20       │  ║  ║  │ net1: cudn-vlan-30-static  │  ║                  │
│ ║  └──────────────────────────┘  ║  ║  └────────────────────────────┘  ║                  │
│ ║                                ║  ║                                  ║                  │
│ ╚════════════════════════════════╝  ╚══════════════════════════════════╝                  │
│                                                                                           │
└─────────────────────────────────────────────────────────────────────────────────────────-─┘
```

## Structure

```
Containerfile.fedora              # Kea DHCP container image
manifests/
  0-cudns/                        # ClusterUserDefinedNetwork resources (Layer2, IPAM disabled)
  1-ns/                           # Namespace definitions
  2-kea-pods/                     # SCC, RBAC, ConfigMaps, and StatefulSets for Kea
  3-vms/                          # Sample VirtualMachine manifests for testing
```
