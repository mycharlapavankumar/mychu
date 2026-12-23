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

**Learner observation** — Both clients reported versions. Neither reached a daemon.

**Hypothesis** — Windows and Ubuntu use separate daemons.

**Follow-up evidence** — Ubuntu has /usr/bin/dockerd, but pgrep found no running dockerd. systemd was not PID 1, so systemctl could not report service state. Docker Desktop was previously stopped.

**Open question** — Could both clients reach Docker Desktop while Ubuntu's own daemon stays stopped? Predict what the two server IDs would show. No Docker startup or configuration change performed.

### Server identity probe

PowerShell returned file not found opening the docker_engine named pipe. The active default context targets that pipe. Neither engine pipe was present, no Docker Desktop or backend process was observed, and docker-desktop was stopped while Ubuntu was running. The failure was before the Engine API returned an ID. Retry after Desktop is ready. The shared versus separate daemon hypothesis remains open.
Ubuntu also returned no such file or directory for /var/run/docker.sock when run as root. Neither client obtained a server ID.

### Result — shared Docker engine

After Desktop started, Windows returned an ID. Ubuntu reached the daemon but requested API 1.52, above the server maximum of 1.43. The diagnostic shell had no DOCKER_API_VERSION override. No native Ubuntu dockerd process was observed.

Ubuntu probe: `DOCKER_API_VERSION=1.43 docker info --format '{{.ID}}'`

The IDs matched and both clients reported server 24.0.7. The separate-daemon hypothesis is ruled out for these endpoints in this run. The override applied only to the probe. Default Ubuntu CLI compatibility remains unresolved. No persistent settings changed.

### Day 1 decision — native Docker in Ubuntu

The learner started dockerd directly and observed a different server ID. Verified a local dockerd process and a successful unmodified Docker CLI call to Linux Engine 29.1.3. Use Ubuntu native Docker for the lab. Keep the foreground daemon running during experiments. The earlier Desktop API workaround is unnecessary here.

Day 1 runtime checkpoint complete. Next experiment after installation approval and a host memory recheck: trace a single kind node to Ready. Ubuntu had 3068 MiB available while Windows reported about 723 MiB free. Neither kind nor kubectl was on the checked Ubuntu PATH.

### Day 1 tooling checkpoint

Installed approved Linux amd64 binaries kind v0.33.0 and kubectl v1.37.0 in /usr/local/bin after verifying both SHA-256 checksums. The kubectl version matches the default kind node release. Verified kind version, kubectl version --client and kind get clusters as the regular Ubuntu user. No clusters found. Host free memory was about 714 MiB.

WSL exposes /dev/dxg and libdxcore.so. GPU compute in Ubuntu or containers remains unverified. The simulated resource will provide scheduling inventory only.

### Scheduling prediction — awaiting experiment

The learner predicts that the API accepts the Pod and the scheduler leaves it Pending because no node has the requested resource. Under default admission, a limit of one lab.example/sim-gpu with no explicit request becomes a request for one. A matching node label alone cannot supply a count. NodeResourcesFit checks allocatable units against existing requests and the incoming request.

Expected evidence on an otherwise healthy single node: PodScheduled=False, reason Unschedulable, and a FailedScheduling event mentioning Insufficient lab.example/sim-gpu. No cluster or Pod has been created yet.

### Failed bootstrap — Day 1

Kubernetes v1.37.0 kubeadm init reached wait-control-plane. Repeated POSTs to the internal API on port 6443 for the admin ClusterRoleBinding returned no HTTP status. The client exhausted its deadline. No 403 or 429 was reported. Docker events confirm exit 1 followed by node removal. Later kubectl fell back to localhost:8080 with no current context.

Docker uses cgroup v1. The warning alone cannot establish the root cause. Next diagnostic after approval: retry with --retain and isolated kubeconfig, then inspect kubelet journal and crictl ps -a inside the node before changing configuration.

### Root cause confirmed on retained node

The kubelet journal at 09:08:43 UTC reports configuration validation refused cgroup v1. The node cgroup filesystem is tmpfs and crictl ps -a returned zero containers. The systemd cgroup driver setting does not select the kernel hierarchy version. Kubelet exits before starting static Pods, so kubeadm cannot contact the API server. No settings changed. A lab-only test could set failCgroupV1 to false in the retained node configuration and check for further startup errors. A successful kubelet start alone would not finish the failed kubeadm workflow.

### Cgroup v2 migration and verification

1. Saved the failed kubelet journal locally and backed up /etc/wsl.conf to /etc/wsl.conf.pre-gpu-lab. Enabled systemd=true under [boot], preserving DNS settings. Systemd alone left Docker on v1.
2. Created Windows %USERPROFILE%\.wslconfig with [wsl2] and kernelCommandLine=cgroup_no_v1=all systemd.unified_cgroup_hierarchy=1. This affects every WSL2 distribution. Restarted WSL. The kernel now exposes cgroup2fs and Docker reports 2 systemd.
3. The packaged Docker service selected the separate, empty system containerd store. Restored access to the original Docker-managed store using /etc/systemd/system/docker.service.d/90-lab-store.conf with [Service], an empty ExecStart=, ExecStart=/usr/bin/dockerd -H fd:// and TemporaryFileSystem=/run/containerd:rw. This gives the daemon a private writable runtime directory. Verified all three original containers were visible.
4. Started only the retained lab node. Inside it, stat -fc %T /sys/fs/cgroup returned cgroup2fs, kubelet became active, crictl showed all four static Pods running and the API readyz endpoint returned ok. The node registered but reported NetworkPluginNotReady (CNI uninitialized). The earlier aborted bootstrap still requires recovery or clean recreation.

Rollback if needed: stop lab workloads and Docker first. Remove only the new Docker drop-in and restore the saved wsl.conf, preserving any subsequent edits. Revert the two kernel flags in the newly created Windows file. Run wsl.exe --shutdown from PowerShell after saving work in all distributions. The previous setup used a manually started dockerd. Reverting to v1 would reintroduce the kubelet failure.

### Clean recreation verified

The learner recreated gpu-lab. Kubernetes v1.37.0 reported one Ready node, no taints and nine running system Pods including kindnet and both CoreDNS replicas. No lab.example/sim-gpu inventory was advertised. The saved context belongs to root. Verified temporary access as the regular Ubuntu user through kind get kubeconfig and Bash process substitution. Next exercise: learner authors a one-unit Pod and checks the scheduling condition and event. No test Pod submitted yet.

### Experiment 01 — prediction confirmed

Applied [gpu-pod.yaml](experiments/01-gpu-scheduling/gpu-pod.yaml) to kind-gpu-lab. The API stored a request of one lab.example/sim-gpu from the limit alone. The Pod remained Pending with no nodeName, PodScheduled=False and reason Unschedulable. The FailedScheduling event reported Insufficient lab.example/sim-gpu. Evicting workloads cannot create missing inventory. Left default/gpu-test in place to observe rescheduling when inventory appears. The pause container requires no GPU compute.

### Experiment 02 — automatic scheduling after a Node status update

Prediction confirmed. The original default/gpu-test was Pending with no node assigned. It was the only requester. With no device plugin managing this key, we changed only the synthetic capacity from absent to two in the disposable lab.

```bash
kubectl --context kind-gpu-lab patch node gpu-lab-control-plane --subresource=status --type=merge \
  -p '{"status":{"capacity":{"lab.example/sim-gpu":"2"}}}'
```

The patch response showed capacity 2 while allocatable still lacked the key. After kubelet reconciliation, allocatable was 2. The scheduler can requeue an unschedulable Pod when allocatable increases. The Scheduled event confirmed binding to gpu-lab-control-plane. The UID was unchanged and the Pod became Running and Ready. No scheduler trace was collected to distinguish the precise queue trigger from a periodic retry.

One unit requested out of two leaves one available for another request. Allocatable stays at two. No device IDs, plugin Allocate RPC or GPU acceleration were involved. Left the Pod and synthetic capacity in place. Before plugin tests, remove the manual inventory and use a fresh Pod so an existing binding cannot be mistaken for plugin allocation.

### Experiment 03 — exhaustion and release

All three predictions held. We reused the Experiment 01 pause manifest, changing only metadata.name, and waited for gpu-test-2 to become Ready before creating gpu-test-3.

| Stage | Running | Pending | Allocatable | Assigned requests |
| --- | --- | --- | ---: | ---: |
| Baseline | gpu-test | none | 2 | 1 |
| Saturated | gpu-test, gpu-test-2 | gpu-test-3 | 2 | 2 |
| After deleting gpu-test | gpu-test-2, gpu-test-3 | none | 2 | 2 |

The third Pod had no node assignment and a FailedScheduling event reporting Insufficient lab.example/sim-gpu and no preemption victims. After deleting only the original Pod, the same third Pod (UID prefix 827ece73) received Scheduled, Created and Started events and became Ready. No inventory patch or Pod recreation was needed. The unbound request did not count against the node. Both remaining pause Pods were left running. No hardware devices were assigned.
