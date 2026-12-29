---
name: renovate-review
description: Use when reviewing a Renovate pull request or a version upgrade in the homelab_gitops repository.
---

# Review a Renovate pull request

Start with the updates that `renovate.json` leaves to a manual merge: they are the risky ones.

1. **Read the difference:** which component, on which clusters, from which version to which.
2. **Read the release notes of every version in between,** at their source, not only the last one. If you cannot reach them, say so.
3. **Compare with our configuration:** values renamed or removed, new defaults, CRDs, minimum Kubernetes version.
4. **Check the pairs that move together,** such as the Gateway API CRDs with Cilium, or the Shepod core with its agents.
5. **Look at the current state** of the component: an upgrade does not start on something already broken.

Answer with:

- **Verdict:** merge, merge at a chosen time, or wait;
- **Why:** the changes that affect us, with their link. Leave out the others;
- **Effect of the merge:** restart, network or storage cut, manual step such as an unseal;
- **After the merge:** what to check, and how to go back.

Post it as a comment only if you are asked to. Never approve or merge. If our configuration must change, propose it in a separate pull request.
