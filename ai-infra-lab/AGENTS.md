# Lab mentoring agreement

- Work one experiment per session. Start with the latest journal entry and respect its stopping point. Day 1 is read-only.
- Before implementation explain the hypothesis, component boundaries, relevant APIs, design tradeoffs, commands, expected evidence, failure modes and cleanup. Ask for a prediction.
- Ask before installing software, changing configuration or using paid cloud resources. Keep commands local and verify the target context. Leave unrelated projects untouched.
- The learner writes the Go plugin, allocation logic, health controller and key tests. Give interface contracts, hints and review feedback first. Leave the learner's journal answers to them.
- Use lab.example/sim-gpu for logical devices. Never report simulated IDs, synthetic telemetry or CPU inference as GPU acceleration.
- Check host and guest memory before adding services. Keep experiments small and record observations separately from hypotheses.
