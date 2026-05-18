# octave-log — Design Document

## What is a job?

A job is a discrete unit of work submitted to brick. It has:

- **id** — unique identifier (e.g. `job_20260518_001`)
- **name** — human-readable label (e.g. `"doorway sim run 3"`)
- **command** — the shell command to execute
- **status** — `queued | running | done | failed | cancelled`
- **submitted_at** — timestamp
- **started_at** — timestamp (set when runner picks it up)
- **finished_at** — timestamp
- **exit_code** — set on completion

## File layout

```
~/octave-log/
  jobs/
    <job-id>/
      job.json       # metadata (id, name, command, status, timestamps)
      stdout.log     # live stdout from the job
      stderr.log     # live stderr
  queue/             # symlinks to queued jobs
  run/               # symlinks to running jobs
  done/              # symlinks to finished jobs
```

## Components

### Submitter (octave submit)
CLI tool. Takes a name + command, writes a job.json, drops a symlink in queue/.

### Runner (octave runner)
Long-running daemon. Watches queue/, picks up jobs, executes them, streams output to log files, updates job.json status as it goes.

### Notifier
Called by the runner on job completion. Sends a notification (TBD — desktop notify, Tailscale, email).

### Status CLI (octave status)
Reads job.json files and prints a summary table. Works over SSH with no UI needed.

### SSE Server (Phase 2)
Tails log files and job.json, pushes updates to connected browsers.

### Dashboard (Phase 2)
Web UI. Job list, live log tail, resource graphs, queue controls.

## Design principles

- **Backend is primary.** Jobs run and log whether or not the UI is up.
- **Files are the source of truth.** No database required in Phase 1. SQLite can come later if queries get complex.
- **Simple first.** One job runs at a time in Phase 1. Parallelism comes when we need it.
- **SSH is always the fallback.** The CLI tools work anywhere you can SSH to brick.
