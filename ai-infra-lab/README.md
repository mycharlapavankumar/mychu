# AI Infrastructure Lab

## Day 1 — Where does a Docker request stop?

Predict whether a working Docker CLI inside Ubuntu proves that kind can create a node. Test that prediction without pulling an image or creating a container.

### Baseline

| Layer | Observed on this laptop |
| --- | --- |
| Windows 11 Home | Ryzen 5 5500U, 6 cores, 12 threads, firmware virtualization enabled |
| Memory and storage | 7.35 GiB usable RAM, 0.87 then 0.59 GiB free during inspection, 58.29 GiB free on C |
| Graphics | AMD Radeon, WSL exposes /dev/dxg. No NVIDIA adapter detected or compute backend tested |
| WSL 2.0.14.0 | Ubuntu 24.04.1 on WSL2, kernel 5.15.133.1, 12 logical CPUs, 3655 MiB RAM, 1024 MiB swap |
| Windows tools | Docker CLI 24.0.7, kubectl 1.28.2, Git 2.43.0, Make and VS Code detected |
| Ubuntu tools | Docker CLI 29.1.3, Git 2.43.0, Make and Python 3 detected. Go, kind, kubectl and Helm missing from the noninteractive PATH |
| Runtime | Ubuntu and both Docker Desktop distributions initially stopped. Inspection started Ubuntu. Neither default local Docker endpoint existed when tested |

WSL draws on host RAM. Its available memory cannot be added to Windows free memory. The guest filesystem reported 953 GiB free inside a virtual disk. Check the backing drive before downloading images.

### Trace the boundary

For our intended Docker provider, kind asks a Docker daemon to create Linux containers that act as nodes. Each node runs a kubelet and its own containerd. Kubelet talks to node containerd via CRI to start Pods. The Ubuntu Docker socket belongs to the outer provisioning path. A missing socket here precedes Kubernetes scheduling.

Docker Desktop can expose an engine to Ubuntu through WSL integration. A native Ubuntu daemon can also provide a Unix socket. A client binary alone identifies neither the server nor its owner. Explicit endpoints keep this experiment local and avoid an accidental remote context.

### Reproduce in PowerShell

First check which distributions are running. The Ubuntu commands wake Ubuntu if stopped. The first Docker version command reads the client only. The second requests server metadata from the Windows named pipe. The last command asks the Ubuntu socket for the engine OS via the Docker Engine info API.

```powershell
wsl.exe --list --verbose
docker --version
docker --host npipe:////./pipe/docker_engine version --format '{{.Server.Version}}'
wsl.exe -d Ubuntu --exec docker --version
wsl.exe -d Ubuntu --exec docker -H unix:///var/run/docker.sock info --format '{{.OSType}}'
```

| Result | Interpretation |
| --- | --- |
| Both clients print versions, pipe and socket missing | Observed baseline. Neither local path reaches the API. Client version skew cannot explain a missing socket |
| Windows returns a server version, Ubuntu socket missing | Investigate endpoint selection and WSL integration before considering another daemon |
| Permission denied opening socket | Check socket owner and caller identity. Avoid changing permissions |
| Ubuntu returns linux | A Linux engine answered. Node creation, cgroups and available memory remain untested |

### Local feasibility

- **Now** — Trace client and server boundaries and reason about scheduling from synthetic inventory.
- **After prerequisites and a memory recheck** — Try a single kind node, Go plugin tests, integer resource contention and simulated health transitions. Use one small workload at a time.
- **Conditional on measured headroom** — Run Kueue, a tiny CPU inference workload, short-retention Prometheus and Grafana in separate stages. Defer combined load and multi-node faults if memory stays tight.
- **Outside simulation** — No evidence for CUDA execution, GPU memory isolation, MIG, real device faults or GPU throughput. A simulated allocation grants a logical ID only. CPU inference timings measure CPU work.

### Your checkpoint

Complete the [journal](JOURNAL.md) before moving on. Draw both runtime boundaries and explain which process would receive the first request to create a kind node. Stop here even if the daemon responds.

[Six-week roadmap](ROADMAP.md) · [Mentoring agreement](AGENTS.md)
