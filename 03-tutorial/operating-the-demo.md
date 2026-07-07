# Operating the demo

Post-deploy guide for **Acme Smart Plant v1.1.0**. Assumes Phase 1 + Phase 2 YAML under [`steps/`](steps/) is applied on agents **site-a**, **ops-b**, and **edge-c**.

**Deploy steps:** [`README.md`](README.md)

**Image tag:** `ghcr.io/datasance/pot-edge-patterns/<service>:1.1.0` (do not mix with v1.0.0).

## Namespace

Set the current namespace before running deploy commands (see [`00-control-plane-setup/`](../00-control-plane-setup/)):

```bash
iofogctl configure current-namespace iot-meetup
```

If you skip this step, pass `-n iot-meetup` on every command instead (for example `iofogctl deploy -n iot-meetup -f ...`).

## Phase 1 deploy sequence

| Step | File | Action |
|------|------|--------|
| 1 | `01-nats-user-rules.yaml` | `iofogctl deploy -f 03-tutorial/steps/01-nats-user-rules.yaml` |
| 2 | `02-nats-account-export.yaml` | Deploy export rule for production-monitoring |
| 3 | `03-application-production-monitoring.yaml` | Deploy site-a microservices (sensor, detector, diagnostic) |
| 4 | - | **`iofogctl get nats-accounts`** - copy production-monitoring account public key |
| 5 | `04-nats-account-import.yaml` | Replace `<production-monitoring-account-id>`, deploy import rule |
| 6 | `05-service-diagnostic.yaml` | Create Service for diagnostic-service |
| 7 | - | **`iofogctl get services`** · **`iofogctl describe service diagnostic-service`** - note `bridgePort` |
| 8 | `06-application-operations-center.yaml` | Set `DIAGNOSTIC_URL` (+ optional `SNAPSHOT_URL`) with bridge ports, deploy dashboard |
| 9 | `07-service-alert-dashboard.yaml` | Service for dashboard; note bridge port for browser access via Router |
| 10 | - | Optional: set `ports.external` on alert-dashboard MS for direct agent IP access |

### Verification - Phase 1

1. sensor-simulator logs show four machines (`M001`–`M004`) publishing on `telemetry.machine.{machineId}`.
2. Dashboard **fleet panel** shows sparklines for all four machines.
3. Set `REPLAY_SEGMENT` or wait for a fault window - dashboard shows **live alert** with `faultType` (notify subject).
4. Dashboard **event journal** shows the same alert (JetStream consumer).
5. Click **Diagnose** - HTTP via `DIAGNOSTIC_URL` returns runbook JSON keyed by `faultType`.

```bash
iofogctl describe microservice sensor-simulator
iofogctl describe microservice smart-anomaly-detector
curl -s "http://router.default.svc.bridge.local:<diagnostic-bridge-port>/diagnose/M002?faultType=high_vibration"
```

Open the dashboard at `http://router.default.svc.bridge.local:<dashboard-bridge-port>/`.

## Phase 2 deploy sequence

| Step | File | Action |
|------|------|--------|
| 11 | `11-nats-user-rules-vision.yaml` | Vision user rules |
| 12 | `12-nats-account-vision.yaml` | In-account rule (no cross-app import) |
| 13 | `13-application-vision-inspection.yaml` | frame-generator @ site-a, object-detector @ edge-c, snapshot @ ops-b |
| 14 | `14-service-snapshot.yaml` | Service for snapshot-service |
| 15 | - | `iofogctl describe service snapshot-service` - set `SNAPSHOT_URL` on dashboard (step 8) |

### Verification - Phase 2

1. frame-generator logs show published `waferId` values on `vision.wafers.fab-01`.
2. object-detector logs show defect class + confidence on `vision.inspections.fab-01`.
3. `curl http://router.default.svc.bridge.local:<snapshot-bridge-port>/inspections/latest` returns inspection JSON.
4. Dashboard **Fab inspection** link opens the wafer gallery (requires `SNAPSHOT_URL`).

```bash
curl -s http://router.default.svc.bridge.local:<snapshot-bridge-port>/inspections/latest
curl -s http://router.default.svc.bridge.local:<snapshot-bridge-port>/inspections
```

## Fault replay

Named fault windows from `segments.json` - set on `sensor-simulator` env in step 3 (or redeploy after edit):

```yaml
# 03-tutorial/steps/03-application-production-monitoring.yaml (sensor-simulator container.env)
- key: REPLAY_SEGMENT
  value: fault-high-vibration-m002
- key: REPLAY_SPEED
  value: "5"
```

| Variable | Default | Description |
|----------|---------|-------------|
| `REPLAY_SEGMENT` | *(empty)* | Jump to named segment: `fault-high-vibration-m002`, `fault-overheating-m003`, `fault-quality-m004` |
| `REPLAY_SPEED` | `1` | Row interval multiplier (`5` = five times faster replay) |
| `TELEMETRY_MODE` | `replay` | `replay` (CSV) or `synthetic` (legacy random walk) |

Set `REPLAY_SEGMENT` before a fault window so alerts fire within ~30 s at `REPLAY_SPEED=5`. Clear the segment to loop the full CSV for organic fault windows. Redeploy step 3 after env changes.

## Placeholder cheat sheet

| Placeholder | How to obtain |
|-------------|---------------|
| `<production-monitoring-account-id>` | `iofogctl get nats-accounts` after step 3 |
| `<diagnostic-bridge-port>` | `iofogctl describe service diagnostic-service` |
| `<dashboard-bridge-port>` | `iofogctl describe service alert-dashboard` |
| `<snapshot-bridge-port>` | `iofogctl describe service snapshot-service` |
| `<agent-site-a>` | Your agent name (default `site-a`) |

## Patching env after Service create

If the Application was deployed before the bridge port was known:

1. Update env in `06-application-operations-center.yaml` with real ports (`DIAGNOSTIC_URL`, `SNAPSHOT_URL`).
2. `iofogctl deploy -f 03-tutorial/steps/06-application-operations-center.yaml`

Prefer YAML-as-source-of-truth for repeatable deploys.

## Rollback

```bash
iofogctl delete application operations-center
iofogctl delete application production-monitoring
iofogctl delete application vision-inspection
iofogctl delete service alert-dashboard
iofogctl delete service diagnostic-service
iofogctl delete service snapshot-service
# delete nats rules in reverse order
```

## Troubleshooting

| Symptom | Check |
|---------|-------|
| No live alerts on dashboard | Import rule account ID; `natsAccess` on both apps; user rules pub/sub |
| No alerts during fault demo | Import account ID; `REPLAY_SEGMENT` name matches `segments.json`; segment rows include High-efficiency fault rows |
| No journal history | JetStream enabled; stream export/import; detector stream create logs |
| Empty fleet charts | Redeploy steps 2 and 5 (fleet-telemetry export/import); `ops-viewer` subscribed to `telemetry.machine.>`; sensor-simulator publishing |
| Diagnostic 502/timeout | Service exists; bridge port in `DIAGNOSTIC_URL`; router MS healthy on both nodes |
| NATS auth violation | `iofogctl describe microservice <name>` - creds mount; subject vs ACL |
| Vision no detections | object-detector on edge-c reachable; `vision.wafers.>` subscribe; ONNX model path |
| ONNX error in object-detector logs | Model input shape vs thumbnail decode (640×640 export vs 224×224 thumbnail - align preprocessing) |
| Snapshot gallery empty | snapshot-service NATS user subscribed to `vision.inspections.>`; object-detector publishing |
| Replay segment not advancing | Typo in `REPLAY_SEGMENT`; redeploy step 3; check sensor-simulator logs for segment name |
