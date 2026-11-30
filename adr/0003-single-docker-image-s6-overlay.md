# ADR-0003: Single Docker image supervised by s6-overlay

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Deployment must stay as simple as for a single-binary media server: one image, one `compose.yaml` entry. Docker runs one main process per container and does not restart a child process that crashes inside it.

## Decision

The `lartheca/server` image ships both binaries, FFmpeg and s6-overlay. s6-overlay runs as PID 1 and:

- starts `stream-rust` first, and `server-go` only once the gRPC socket is ready;
- restarts either process if it crashes;
- stops the container if a process keeps failing, so the orchestrator (Docker restart policy, Kubernetes) takes over;
- forwards signals for clean shutdown.

## Consequences

- Administrators deploy one image, as promised.
- Health checks must cover both processes (`/health` on `server-go` reports the state of `stream-rust`).
- Logs from both processes are written to stdout with a process prefix.
- Splitting into two containers stays possible later for advanced setups, since the processes already talk over a socket.
