# octave-log

A hardware job scheduler and resource manager for brick — a headless Arch Linux desktop with an RTX 4060.

Submit long-running tasks (simulations, 3D renders, ML training) from anywhere on the Tailscale network. Brick picks them up, runs them, logs everything, and notifies you when they're done.

## Architecture

```
job submission → queue → job runner → log files / status JSON
                                               ↑
                                   SSE server tails these (Phase 2)
                                               ↑
                                     browser dashboard (Phase 2)
```

The backend and UI are intentionally separate — jobs keep running even if the dashboard is down.

## Phases

### Phase 1 — Backend ✅
- ✅ Job queue (submit via CLI)
- ✅ Job runner daemon (executes jobs, streams logs to disk)
- ✅ Status tracking (JSON per job, color-coded CLI view)
- ✅ Notifications on completion (desktop notify)
- ✅ systemd user service (runner starts on boot)
- ⬜ Cancel / prioritize jobs
- ⬜ `octave logs <job-id>` — tail a job's output

### Phase 2 — Dashboard
- Live web UI over SSE
- Job progress, logs, GPU/CPU resource graphs
- Queue management from the browser

## Usage

### Submit a job
```bash
~/octave-log/bin/octave-submit "job name" "shell command to run"
```

### Check status
```bash
~/octave-log/bin/octave-status
```

### View logs for a job
```bash
cat ~/octave-log/jobs/<job-id>/stdout.log
cat ~/octave-log/jobs/<job-id>/stderr.log
```

### Runner service
```bash
systemctl --user status octave-runner       # is it running?
journalctl --user -u octave-runner -f       # live runner logs
systemctl --user restart octave-runner      # restart it
```

## File layout

```
~/octave-log/
  jobs/<job-id>/
    job.json       # metadata: id, name, command, status, timestamps
    stdout.log     # job stdout (live during run)
    stderr.log     # job stderr (live during run)
  queue/           # symlinks → jobs/ while queued
  run/             # symlinks → jobs/ while running
  done/            # symlinks → jobs/ when finished
  bin/
    octave-submit  # submit a job
    octave-status  # view job table
    octave-runner  # runner daemon
  octave-runner.service  # systemd unit file
```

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
