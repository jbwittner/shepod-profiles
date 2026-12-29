---
name: gitops-audit
description: Use when asked to audit the homelab_gitops repository, or to find gaps with its conventions, outdated docs or drift from the clusters.
---

# Audit the repository

Read `CLAUDE.md` and `doc/decisions.md` first: a choice written there is not a gap. Leave `archive/` out.

Look for, in this order:

1. **Safety:** a secret in clear, a right that is too wide, a service exposed by mistake.
2. **Data:** a volume or a database without a backup, when no document says it is on purpose.
3. **Drift:** an Application out of sync or degraded, a resource in a cluster that Git does not know.
4. **Conventions:** names, labels, versions that are not pinned, missing monitoring, missing Homepage tile.
5. **Docs:** a page, a path or a README line that no longer matches the repository.

For each gap, give the file and the line, the rule it breaks, its consequence, and the fix in one sentence. Sort by severity. Say what you could not check.

Never copy the value of a secret that you find: give its place, and ask to replace it.

Change nothing during the audit. End by asking which gaps to fix, then open one pull request per subject.
