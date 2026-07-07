# Eclipse ioFog - EdgeOps at Enterprise Scale

Deployment manifests and the **Acme Smart Plant** tutorial for the [Eclipse IoT Meetup](https://www.crowdcast.io/c/july09-26-eclipseiot).

Platform train **v3.8.0** (greenfield). Edge nodes run **[edgelet](https://github.com/eclipse-iofog/edgelet)**, not the legacy Java agent. Deploy with **[iofogctl](https://github.com/eclipse-iofog/iofogctl)**.

## Prerequisites

- Linux hosts (or VMs) for the Controller and edge nodes
- SSH access and a configured `iofogctl` namespace
- **[iofogctl v3.8.0](https://github.com/eclipse-iofog/iofogctl#install--iofogctl)** - install the CLI on your workstation


```bash
iofogctl version
```

## Repository layout

| Directory | Purpose |
|-----------|---------|
| [`00-control-plane-setup/`](00-control-plane-setup/) | Provision the Controller (remote SSH or Kubernetes) |
| [`01-edge-node-setup/`](01-edge-node-setup/) | Provision Edgelet agents |
| [`02-edgelet-local-cli/`](02-edgelet-local-cli/) | Optional: local ControlPlane via the edgelet CLI |
| [`04-cluster-resources/`](04-cluster-resources/) | Registry, catalog, secrets, RBAC, and other ECN resources |
| [`03-tutorial/`](03-tutorial/) | Acme Smart Plant deploy steps and operating guide |

## Quick start

1. **Install the Controller** - follow [`00-control-plane-setup/README.md`](00-control-plane-setup/README.md)
2. **Provision agents** - follow [`01-edge-node-setup/README.md`](01-edge-node-setup/README.md) (`site-a`, `ops-b`, `edge-c`)
3. **Apply cluster resources** - follow [`04-cluster-resources/README.md`](04-cluster-resources/README.md)
4. **Run the tutorial** - follow [`03-tutorial/README.md`](03-tutorial/README.md)

```bash
iofogctl create namespace iot-meetup
iofogctl configure current-namespace iot-meetup
```

If you skip setting the current namespace, pass `-n iot-meetup` on every `iofogctl` command instead.

## Tutorial scenario

**Acme Smart Plant** deploys a reference demo on a live ECN:

- **Phase 1 - Smart factory:** four CNC/press machines on **site-a**, remote operations dashboard on **ops-b**
- **Phase 2 - Fab vision inspection:** wafer frames on **site-a**, ONNX inference on **edge-c**, inspection gallery on **ops-b**

Demo microservice images: `ghcr.io/datasance/pot-edge-patterns/*:1.1.0`

After deployment, use [`03-tutorial/operating-the-demo.md`](03-tutorial/operating-the-demo.md) for verification, fault replay, troubleshooting, and rollback.

## Related projects

- [eclipse-iofog/iofogctl](https://github.com/eclipse-iofog/iofogctl) - CLI for installing and operating Edge Compute Networks
- [eclipse-iofog/edgelet](https://github.com/eclipse-iofog/edgelet) - edge node runtime and local CLI
- [Acme Smart Plant tutorial (Datasance docs)](https://docs.datasance.com/tutorials/acme-smart-plant) - extended reference for the same scenario
