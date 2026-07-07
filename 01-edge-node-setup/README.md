# Edge node setup

Provision **Edgelet** agents on remote Linux hosts with `iofogctl` Agent manifests.

Requires a reachable Controller (see [`00-control-plane-setup/`](../00-control-plane-setup/)) and **[edgelet v1.0.0+](https://github.com/eclipse-iofog/edgelet)** on each host.

## Files

| File | Agent name | Role |
|------|------------|------|
| [`site-a.yaml`](site-a.yaml) | `site-a` | Factory floor - production monitoring (Phase 1) |
| [`ops-b.yaml`](ops-b.yaml) | `ops-b` | Remote ops - operations center dashboard (Phase 1) |
| [`edge-c.yaml`](edge-c.yaml) | `edge-c` | Edge AI - ONNX inference for fab inspection (Phase 2) |

Phase 1 of the tutorial needs **site-a** and **ops-b**. Phase 2 also needs **edge-c**.

## Namespace

Set the current namespace before deploying (see [`00-control-plane-setup/`](../00-control-plane-setup/)):

```bash
iofogctl configure current-namespace iot-meetup
```

If you skip this step, pass `-n iot-meetup` on every command instead (for example `iofogctl deploy -n iot-meetup -f ...`).

## Deploy

Edit each file: replace `<replace-me>` for `host`, SSH `user`, `keyFile`, and `archId`.

```bash
iofogctl deploy -f 01-edge-node-setup/site-a.yaml
iofogctl deploy -f 01-edge-node-setup/ops-b.yaml
iofogctl deploy -f 01-edge-node-setup/edge-c.yaml   # Phase 2
```

## Verify

```bash
iofogctl get agents
iofogctl describe agent site-a
```

Confirm `containerEngine: edgelet` and that Router/NATS system microservices are healthy on each node.

## Next steps

1. Apply cluster resources - [`04-cluster-resources/`](../04-cluster-resources/)
2. Run the tutorial - [`03-tutorial/`](../03-tutorial/)
