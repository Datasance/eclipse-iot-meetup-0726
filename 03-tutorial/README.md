# Acme Smart Plant Tutorial

Deploy the **Acme Smart Plant** reference demo on a live ECN using `iofogctl` YAML from this directory. No hand-built NATS credentials and no Kubernetes manifests.

**Operating guide:** [`operating-the-demo.md`](operating-the-demo.md) - verification, fault replay, troubleshooting, and rollback.

## Scenario

Acme runs a production floor with four machines (`M001`–`M004`). A **sensor-simulator** replays curated manufacturing rows. A **smart-anomaly-detector** watches telemetry and raises alerts. Operators on **ops-b** see fleet charts, live alerts, and an event journal without exposing raw factory telemetry outside the plant NATS account.

When a fault fires, the dashboard calls **diagnostic-service** on **site-a** through a **Router** bridge. Phase 2 adds wafer inspection: **frame-generator** publishes thumbnails, **object-detector** runs wafer-defect ONNX on **edge-c**, and **snapshot-service** serves a gallery on **ops-b**.

Edgelet nodes are provisioned as **site-a**, **ops-b**, and **edge-c** (see [`01-edge-node-setup/`](../01-edge-node-setup/)).

## Topology

Three Edgelet nodes, two NATS integration styles, and Router HTTP bridges:

```mermaid
flowchart LR
  subgraph siteA [site-a · production-monitoring]
    sensor[sensor-simulator]
    detector[smart-anomaly-detector]
    diag[diagnostic-service]
    fg[frame-generator]
  end
  subgraph opsB [ops-b · operations-center]
    dash[alert-dashboard]
    snap[snapshot-service]
  end
  subgraph edgeC [edge-c · vision]
    od[object-detector ONNX]
  end
  sensor -->|telemetry.machine.>| detector
  detector -->|notify.alerts| dash
  detector -->|journal.events JetStream| dash
  dash -->|HTTP via Router| diag
  fg -->|vision.wafers| od
  od -->|vision.inspections| snap
  dash -.->|SNAPSHOT_URL| snap
```

**PoT primitives in one plant story:**

| Primitive | Where you see it |
|-----------|------------------|
| In-account NATS pub/sub | Telemetry inside **production-monitoring** |
| Cross-account NATS export/import | Alerts and fleet telemetry from plant to **operations-center** |
| Router Service interconnect | Dashboard on **ops-b** calls HTTP on **site-a** |
| Edge AI placement | ONNX inference on **edge-c** for fab inspection |

## NATS subjects and cross-account rules

Phase 1 splits workloads into two NATS accounts:

| Account | Application | Edgelet node |
|---------|-------------|--------------|
| **production-monitoring** | Plant floor microservices | **site-a** |
| **operations-center** | Alert dashboard | **ops-b** |

Inside the plant account, microservices talk on subjects such as `telemetry.machine.{machineId}`. Raw telemetry stays local until you explicitly export it.

**Steps 2 and 5** wire cross-account delivery to **ops-b**:

| Subject pattern | NATS kind | Purpose |
|-----------------|-----------|---------|
| `notify.alerts.>` | Service export/import | Live alert panel (ephemeral) |
| `journal.events.>` | Stream export/import | Event journal (JetStream, durable) |
| `telemetry.machine.>` | Service export/import | Read-only fleet sparklines on the dashboard |

When the detector fires, it publishes the same alert JSON on two paths: `notify.alerts.{machineId}` for immediate UI updates and `journal.events.{machineId}` for audit history.

Phase 2 adds **vision-inspection** with subjects `vision.wafers.>` and `vision.inspections.>`. Vision traffic stays in one account across three nodes. There is no cross-application import for the fab pipeline.

## Demo image version (v1.1.0)

Use **`ghcr.io/datasance/pot-edge-patterns/*:1.1.0`** for every microservice. Do not mix `:1.0.0` and `:1.1.0` images in one Application.

| Area | v1.0.0 (deprecated) | v1.1.0 (this tutorial) |
|------|---------------------|------------------------|
| Telemetry subject | `telemetry.temperature` | `telemetry.machine.{machineId}` |
| Telemetry payload | Single °C value | Multi-metric JSON + status/faultType |
| Vision subjects | `vision.frames.*` / `vision.detections.*` | `vision.wafers.*` / `vision.inspections.*` |
| Vision model | MobileNet / forklift images | Wafer defect ONNX |
| Dashboard | Alert list only | Fleet sparklines + fault types + fab link |

A full redeploy is required when moving from v1.0.0. Update NATS user rules (steps 1 and 11), re-apply export/import (steps 2 and 5), redeploy Applications with `:1.1.0` images, and recreate Services if bridge ports change.

## Prerequisites

Before you start:

1. A provisioned ECN on platform train **v3.8.0** with Controller reachable
2. **Edgelet v1.0.0+** nodes provisioned. Phase 1 needs **site-a** and **ops-b**. Phase 2 also needs **edge-c**
3. **iofogctl v3.8.0** configured for your namespace
4. Completed [`00-control-plane-setup/`](../00-control-plane-setup/), [`01-edge-node-setup/`](../01-edge-node-setup/), and [`04-cluster-resources/`](../04-cluster-resources/)

Set the current namespace before deploying:

```bash
iofogctl configure current-namespace iot-meetup
```

If you skip this step, pass `-n iot-meetup` on every command instead (for example `iofogctl deploy -n iot-meetup -f ...`).

## Step index

Follow these steps in order. YAML steps map to files under [`steps/`](steps/).

### Phase 1: Smart factory

| Step | Action | Type | File |
|------|--------|------|------|
| 1 | Deploy NATS user rules | YAML | [steps/01-nats-user-rules.yaml](steps/01-nats-user-rules.yaml) |
| 2 | Deploy production-monitoring export rule | YAML | [steps/02-nats-account-export.yaml](steps/02-nats-account-export.yaml) |
| 3 | Deploy **site-a** microservices (sensor, detector, diagnostic) | YAML | [steps/03-application-production-monitoring.yaml](steps/03-application-production-monitoring.yaml) |
| 4 | `iofogctl get nats-accounts` - copy account public key | Manual | - |
| 5 | Replace `<production-monitoring-account-id>`, deploy import rule | YAML | [steps/04-nats-account-import.yaml](steps/04-nats-account-import.yaml) |
| 6 | Create diagnostic Service | YAML | [steps/05-service-diagnostic.yaml](steps/05-service-diagnostic.yaml) |
| 7 | `iofogctl describe service diagnostic-service` - note bridge port | Manual | - |
| 8 | Set `DIAGNOSTIC_URL`, deploy operations-center Application | YAML | [steps/06-application-operations-center.yaml](steps/06-application-operations-center.yaml) |
| 9 | Create alert-dashboard Service | YAML | [steps/07-service-alert-dashboard.yaml](steps/07-service-alert-dashboard.yaml) |
| 10 | Optional: set `ports.external` on alert-dashboard for direct agent IP access | Manual | - |

### Phase 2: Fab vision inspection

| Step | Action | Type | File |
|------|--------|------|------|
| 11 | Deploy vision NATS user rules | YAML | [steps/11-nats-user-rules-vision.yaml](steps/11-nats-user-rules-vision.yaml) |
| 12 | Deploy in-account vision NATS rule | YAML | [steps/12-nats-account-vision.yaml](steps/12-nats-account-vision.yaml) |
| 13 | Deploy frame-generator, object-detector, snapshot microservices | YAML | [steps/13-application-vision-inspection.yaml](steps/13-application-vision-inspection.yaml) |
| 14 | Create snapshot Service | YAML | [steps/14-service-snapshot.yaml](steps/14-service-snapshot.yaml) |
| 15 | `iofogctl describe service snapshot-service` - set `SNAPSHOT_URL` on dashboard | Manual | - |

## Deploy commands

Run from the repository root on a configured ECN:

```bash
iofogctl configure current-namespace iot-meetup
# Or pass -n iot-meetup on each deploy command below

# Phase 1
iofogctl deploy -f 03-tutorial/steps/01-nats-user-rules.yaml
iofogctl deploy -f 03-tutorial/steps/02-nats-account-export.yaml
iofogctl deploy -f 03-tutorial/steps/03-application-production-monitoring.yaml
# Step 4: iofogctl get nats-accounts
iofogctl deploy -f 03-tutorial/steps/04-nats-account-import.yaml
iofogctl deploy -f 03-tutorial/steps/05-service-diagnostic.yaml
# Step 7: iofogctl describe service diagnostic-service
iofogctl deploy -f 03-tutorial/steps/06-application-operations-center.yaml
iofogctl deploy -f 03-tutorial/steps/07-service-alert-dashboard.yaml

# Phase 2
iofogctl deploy -f 03-tutorial/steps/11-nats-user-rules-vision.yaml
iofogctl deploy -f 03-tutorial/steps/12-nats-account-vision.yaml
iofogctl deploy -f 03-tutorial/steps/13-application-vision-inspection.yaml
iofogctl deploy -f 03-tutorial/steps/14-service-snapshot.yaml
# Step 15: set SNAPSHOT_URL in step 6 YAML, then redeploy step 8
```

Replace placeholders in YAML before deploying steps 5 and 8. Re-deploy step 8 if the bridge port was unknown on first apply.

## Placeholder cheat sheet

| Placeholder | How to obtain |
|-------------|---------------|
| `<production-monitoring-account-id>` | `iofogctl get nats-accounts` after step 3 |
| `<diagnostic-bridge-port>` | `iofogctl describe service diagnostic-service` |
| `<dashboard-bridge-port>` | `iofogctl describe service alert-dashboard` |
| `<snapshot-bridge-port>` | `iofogctl describe service snapshot-service` |
| `<agent-site-a>` | Your agent name (default `site-a`) |

## Verification checklist

After Phase 1:

- sensor-simulator logs show four machines publishing on `telemetry.machine.{machineId}`
- Dashboard fleet panel shows sparklines for **M001**–**M004**
- Fault replay or dataset window produces live alerts with `faultType`
- Event journal shows the same alert after page refresh
- **Diagnose** returns runbook JSON via Router

After Phase 2:

- frame-generator publishes `waferId` values on `vision.wafers.fab-01`
- object-detector logs defect class and confidence on `vision.inspections.fab-01`
- Snapshot gallery opens from the dashboard **Fab inspection** link

For detailed verification commands, fault replay env vars, troubleshooting, and rollback, see [`operating-the-demo.md`](operating-the-demo.md).

## Related docs

- [iofogctl](https://github.com/eclipse-iofog/iofogctl)
- [edgelet](https://github.com/eclipse-iofog/edgelet)
- [Acme Smart Plant tutorial (Datasance docs)](https://docs.datasance.com/tutorials/acme-smart-plant)
