# Control plane setup

Provision an ioFog Controller for platform train **v3.8.0**. Choose one deployment path below.

## Create a namespace

```bash
iofogctl create namespace iot-meetup
iofogctl configure current-namespace iot-meetup
```

If you skip setting the current namespace, pass `-n iot-meetup` on every `iofogctl` command instead (for example `iofogctl deploy -n iot-meetup -f ...`).

## Option A - Remote ControlPlane (recommended for this meetup)

Deploy the Controller to a Linux host over SSH using [`remote-cp.yaml`](remote-cp.yaml).

```bash
# Edit remote-cp.yaml: replace all <replace-me> placeholders
# (host, TLS cert/key/ca, iofogUser, bootstrap password, SSH keyFile, arch, etc.)

iofogctl deploy -f 00-control-plane-setup/remote-cp.yaml
```

The manifest deploys:

- Controller (`ghcr.io/eclipse-iofog/controller:3.8.0`)
- Router and NATS system microservices
- Embedded auth with NATS JetStream enabled

After deploy, connect `iofogctl` to the Controller public URL (`spec.controller.publicUrl`).

## Option B - Kubernetes ControlPlane

If you already run Kubernetes, use [`k8s-cp.yaml`](k8s-cp.yaml) instead.

```bash
# Edit k8s-cp.yaml: kubeconfig path, user details, bootstrap password, etc.

iofogctl deploy -f 00-control-plane-setup/k8s-cp.yaml
```

This creates Controller, Router, and NATS workloads inside your cluster. Uncomment the `database` section for multi-replica Controller setups.

## Verify

```bash
iofogctl get controllers
iofogctl get system-microservices
```

## Next steps

1. Provision edge agents - [`01-edge-node-setup/`](../01-edge-node-setup/)
2. Apply cluster resources - [`04-cluster-resources/`](../04-cluster-resources/)
3. Run the Acme Smart Plant tutorial - [`03-tutorial/`](../03-tutorial/)

## References

- [iofogctl](https://github.com/eclipse-iofog/iofogctl)
- [edgelet](https://github.com/eclipse-iofog/edgelet)
