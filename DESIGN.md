# octave-log — Design Document

## What is a job?

A job is a discrete unit of work submitted to brick. It has:

- **id** — unique identifier (e.g. `job_20260518_040129_bee401`)
- **name** — human-readable label (e.g. `"doorway sim run 3"`)
- **command** — the shell command to execute
- **status** — `queued | running | done | failed | cancelled`
- **submitted_at** — ISO 8601 timestamp (UTC)
- **started_at** — set when runner picks it up
- **finished_at** — set on completion
- **exit_code** — integer, set on completion

## File layout

```
~/octave-log/
  jobs/
    <job-id>/
      job.json       # metadata (id, name, command, status, timestamps)
      stdout.log     # live stdout from the job
      stderr.log     # live stderr
  queue/             # symlinks to queued jobs (in submission order)
  run/               # symlink to currently running job
  done/              # symlinks to finished/failed jobs
```

Files are the source of truth. No database in Phase 1 — everything is readable with standard tools over SSH.

## Components

### Submitter (`bin/octave-submit`) ✅
Takes a name and shell command. Writes `job.json` + empty log files, drops a symlink in `queue/`. Prints the job ID on success.

### Runner (`bin/octave-runner`) ✅
Long-running daemon. Polls `queue/` every 2 seconds. When a job appears:
1. Moves its symlink `queue/ → run/`
2. Updates `job.json` status to `running`, sets `started_at`
3. Runs the command via `subprocess.Popen` with stdout/stderr piped to log files
4. Waits for completion, records `exit_code` and `finished_at`
5. Sets status to `done` or `failed`
6. Moves symlink `run/ → done/`
7. Calls notifier

One job runs at a time. Parallelism comes later if needed.

### Notifier ✅ (basic)
Called by the runner on job completion. Currently fires `notify-send` for desktop notifications. Silently skips if not available (headless). Future: Tailscale ping, email, webhook.

### Status CLI (`bin/octave-status`) ✅
Reads all `job.json` files and prints a color-coded table (yellow = queued, blue = running, green = done, red = failed). Works over SSH with no UI needed.

### systemd user service (`octave-runner.service`) ✅
Runs the runner as a persistent user service. Starts on login, restarts on failure. Install:
```bash
cp octave-runner.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now octave-runner
```

### SSE Server (Phase 2)
Tails log files and job.json, pushes updates to connected browsers via Server-Sent Events.

### Dashboard (Phase 2)
Web UI. Job list with live status, log tail, resource graphs (GPU/CPU/RAM), queue controls (cancel, reprioritize).

## Design principles

- **Backend is primary.** Jobs run and log whether or not the UI is up.
- **Files are the source of truth.** Readable with `cat`, `tail -f`, `jq` — no special tooling needed.
- **Simple first.** One job at a time in Phase 1. Parallelism comes when we need it.
- **SSH is always the fallback.** The CLI tools work anywhere you can reach brick.
- **Notifications are best-effort.** A failed notify never blocks a job.
