# Learning journal

## Day 1 — Docker request path

**Question** — Can the Ubuntu client reach a local Linux engine suitable for further kind checks?

**Inspection evidence** — Windows CLI 24.0.7 and Ubuntu CLI 29.1.3 printed versions. The Windows docker_engine pipe and Ubuntu /var/run/docker.sock were missing. Docker Desktop distributions were stopped at initial inspection. No node creation was attempted.

### Your entry

1. Before repeating the probe, what output do you predict for each Docker command?
2. Draw the path from kind to a node container and the separate path from kubelet to a workload container. Mark the first failed boundary.
3. Record your actual output. What does it prove, and what remains unknown about WSL integration?
4. If Windows returned a server version while Ubuntu still failed, what read-only check would you choose next and why?
5. With 3655 MiB visible to WSL and less than 1 GiB free on Windows, which measurement would you repeat before starting a cluster?

**Status** — Awaiting your explanation. No installation or configuration change approved.
