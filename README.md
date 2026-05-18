# octave-log

A hardware job scheduler and resource manager for brick — a headless Arch Linux desktop with an RTX 4060.

Submit long-running tasks (simulations, 3D renders, ML training) from anywhere on the Tailscale network. Brick picks them up, runs them, logs everything, and notifies you when they're done.

## Architecture

```
job submission → queue → job runner → log files / status JSON
                                               ↑
                                   SSE server tails these
                                               ↑
                                     browser dashboard
```

The backend and UI are intentionally separate — jobs keep running even if the dashboard is down.

## Phases

### Phase 1 — Backend
- Job queue (submit, cancel, prioritize)
- Job runner (executes tasks, streams logs to disk)
- Status tracking (JSON per job)
- Notifications when jobs complete

### Phase 2 — Dashboard
- Live web UI over SSE
- Job progress, logs, GPU/CPU resource graphs
- Queue management from the browser

## Hardware

| Component | Spec |
|-----------|------|
| CPU | AMD Ryzen 5 5600X (6 cores, 12 threads) |
| RAM | 32 GB |
| GPU | NVIDIA RTX 4060 |
| Disk | 1 TB NVMe |

## Access

```bash
ssh brick               # via Tailscale (from anywhere)
ssh alex@192.168.68.58  # local network only
```
