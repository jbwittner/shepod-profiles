---
name: cluster-diagnosis
description: Use when something is broken, degraded or out of sync on a homelab cluster, before proposing a fix.
---

# Diagnose, then fix in Git

1. **Start broad:** nodes, events, pods that are not ready, on the right `--context`. ArgoCD runs on `bleu-malygos`: the state of every Application is there, those of kalecgos included.
2. **Narrow down** to the first thing that failed, not the loudest one. Follow the dependencies: secret, storage, network, certificate.
3. **Compare with Git:** what `main` asks for, what runs, and the last commits on this component.
4. **Prove the cause** with an observation. Without a proof, call it a hypothesis and say how to check it.
5. **Choose the way out:**
   - the cause is in Git: open a pull request with the fix;
   - the cause is elsewhere (hardware, DNS, OpenBao, Talos): say who does what, with the exact command;
   - the service is down and Git is too slow: give the command that restores it, then the pull request that makes it last.

Report the cause in one sentence, the proof, then the fix. Say how to see that it worked once merged.
