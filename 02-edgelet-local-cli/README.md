# Local ControlPlane (edgelet CLI)

Optional path for running a **local** ControlPlane on your workstation using the [edgelet](https://github.com/eclipse-iofog/edgelet) CLI. Manifests use `apiVersion: edgelet.iofog.org/v1` (not the remote `iofog.org/v3` API used elsewhere in this repo).

Use this for local development and smoke tests. For the meetup demo and Acme Smart Plant tutorial, prefer the remote ControlPlane in [`00-control-plane-setup/`](../00-control-plane-setup/).

## Files

| File | Kind | Purpose |
|------|------|---------|
| [`1-registry.yaml`](1-registry.yaml) | Registry | Container registry credentials |
| [`2-ms.yaml`](2-ms.yaml) | Microservice | Simple test workload |
| [`3-controlplane.yaml`](3-controlplane.yaml) | ControlPlane | Local Controller on `localhost` |

## Deploy order

Replace placeholder credentials in `1-registry.yaml` before applying.

```bash
edgelet deploy -f 02-edgelet-local-cli/1-registry.yaml
edgelet deploy -f 02-edgelet-local-cli/3-controlplane.yaml
edgelet deploy -f 02-edgelet-local-cli/2-ms.yaml
```

The ControlPlane manifest sets `publicUrl: http://localhost:51121` and embedded auth with HTTP allowed for local use.

## Verify

```bash
edgelet controlplane get
edgelet ms ls
edgelet registry ls
edgelet image ls
```

## Next steps

For the full ECN demo, switch to the remote setup flow:

1. [`00-control-plane-setup/`](../00-control-plane-setup/)
2. [`01-edge-node-setup/`](../01-edge-node-setup/)
3. [`03-tutorial/`](../03-tutorial/)
