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

## Structure

```
Containerfile.fedora              # Kea DHCP container image
manifests/
  0-cudns/                        # ClusterUserDefinedNetwork resources (Layer2, IPAM disabled)
  1-ns/                           # Namespace definitions
  2-kea-pods/                     # SCC, RBAC, ConfigMaps, and StatefulSets for Kea
  3-vms/                          # Sample VirtualMachine manifests for testing
```
