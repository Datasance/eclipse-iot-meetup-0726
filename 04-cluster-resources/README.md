# Cluster resources

Shared ECN resources applied after the ControlPlane and agents are provisioned. Deploy in numeric order.

Steps 7 and 8 are optional sample Applications on **ops-b** (secrets/configmaps in step 7, WASM workloads in step 8). Phase 1 of the tutorial only needs **site-a** and **ops-b**; you can skip steps 7–8 and go straight to the Acme Smart Plant tutorial.

## Namespace

Set the current namespace before deploying (see [`00-control-plane-setup/`](../00-control-plane-setup/)):

```bash
iofogctl configure current-namespace iot-meetup
```

If you skip this step, pass `-n iot-meetup` on every command instead (for example `iofogctl deploy -n iot-meetup -f ...`).

## Deploy sequence

| Order | File | Resource | Purpose |
|-------|------|----------|---------|
| 1 | [`1-registry.yaml`](1-registry.yaml) | Registry | Private registry credentials for pulling images |
| 2 | [`2-catalog.yaml`](2-catalog.yaml) | CatalogItem | Alpine Linux and Node-RED catalog entries |
| 3 | [`3-certificate.yaml`](3-certificate.yaml) | CertificateAuthority | Self-signed CA for the ECN |
| 4 | [`4-secret.yaml`](4-secret.yaml) | Secret | Opaque secret (`iot-meetup-secret`) for sample workloads |
| 5 | [`5-configmap.yaml`](5-configmap.yaml) | ConfigMap | Sample config data and NATS accounts config |
| 6 | [`6-volume-mount.yaml`](6-volume-mount.yaml) | VolumeMount | Mount secret and configmaps into microservices |
| 7 | [`7-app.yaml`](7-app.yaml) | Application | Sample app on **ops-b** using secrets, configmaps, and volume mounts |
| 8 | [`8-wasm-app.yaml`](8-wam-app.yaml) | Application | WASM sample workloads on **ops-b** (Spin + edgelet-wasmtime) |
| 9 | [`9-role.yaml`](9-role.yaml) | Role | RBAC rules for microservice and resource management |
| 10 | [`10-role-bindings.yaml`](10-role-bindings.yaml) | RoleBinding | Bind `iot-meeting-role` to users and groups |

```bash
iofogctl deploy -f 04-cluster-resources/1-registry.yaml
iofogctl deploy -f 04-cluster-resources/2-catalog.yaml
iofogctl deploy -f 04-cluster-resources/3-certificate.yaml
iofogctl deploy -f 04-cluster-resources/4-secret.yaml
iofogctl deploy -f 04-cluster-resources/5-configmap.yaml
iofogctl deploy -f 04-cluster-resources/6-volume-mount.yaml
iofogctl deploy -f 04-cluster-resources/7-app.yaml
iofogctl deploy -f 04-cluster-resources/8-wasm-app.yaml
iofogctl deploy -f 04-cluster-resources/9-role.yaml
iofogctl deploy -f 04-cluster-resources/10-role-bindings.yaml
```

Edit `1-registry.yaml` with your registry URL and credentials before deploying. Update placeholder values in `4-secret.yaml`, `5-configmap.yaml`, and `10-role-bindings.yaml` for your environment.

Step 8 requires WASM shims on **ops-b** (see agent `package.wasm` in [`01-edge-node-setup/ops-b.yaml`](../01-edge-node-setup/ops-b.yaml)).

## Verify

```bash
iofogctl get registries
iofogctl get catalog
iofogctl get secrets
iofogctl get configmaps
iofogctl get applications
iofogctl describe application iot-meetup-app
iofogctl describe application wasm
iofogctl get roles
iofogctl get rolebindings
```

## Next step

Run the Acme Smart Plant tutorial — [`03-tutorial/README.md`](../03-tutorial/README.md).
