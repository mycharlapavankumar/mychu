# Six weeks of GPU orchestration

Each row is a learning goal. Advance one experiment at a time after reviewing evidence. Only the Day 1 runtime probe is active.

| Week | Question | Evidence the learner produces |
| --- | --- | --- |
| 1 | How does a local node become Ready? | Day 1 Docker boundary diagram. Later, after prerequisites, trace a single kind node from Docker through kubelet, CRI and Node conditions |
| 2 | How does kubelet discover devices? | Write a Go device plugin and tests for Registration.Register and DevicePlugin.ListAndWatch. Correlate two synthetic IDs with Node capacity and allocatable |
| 3 | Who selects a node and who assigns IDs? | Implement Allocate and log selected IDs. Compare three one-unit Pods competing for two slots with scheduler events. Explain why Node allocatable is not a live free counter |
| 4 | How does quota differ from placement? | Trace a Kueue LocalQueue, ClusterQueue and Workload. Distinguish a suspended Job awaiting admission from an admitted Job with a Pending Pod. Use tiny CPU inference to validate output |
| 5 | Can we explain a delay from telemetry? | Instrument synthetic health and allocation calls in Prometheus. Correlate with Pod events and CPU inference latency. Add Grafana only with headroom |
| 6 | What happens when a device becomes unhealthy? | Write an idempotent Go health controller for simulated faults. Trace plugin health, Node allocatable, existing Pods and new scheduling separately. Test plugin restart and recovery in a separate run |

If memory limits cluster work, exercise Go handlers with fake streams and controller tests with synthetic events. Record cluster behavior as unverified until observed.
