---
name: gitops-app
description: Use when adding, moving or removing an application or a component in the homelab_gitops repository.
---

# Add or remove an application

Read `CLAUDE.md`, `doc/arborescence.md` and a similar, recent component first. Copy its shape.

## Add

1. **Choose the cluster:** infrastructure on `bleu-malygos`, workloads on `bleu-kalecgos`. Ask if it is not clear.
2. **Choose the source:** the official Helm chart first. Kustomize on a tagged URL only without a chart.
3. **Pin every version,** chart and image, in the manifest itself.
4. **Check each of these,** and say which do not apply:
   - the Application: name, `layer` label, namespace, sync policy;
   - secrets: OpenBao with External Secrets, never a value in Git;
   - storage, and whether the data needs a backup;
   - exposure: the `HTTPRoute`, and the relay on malygos for a service of kalecgos;
   - monitoring: `ServiceMonitor` or `PodMonitor`;
   - the Homepage tile, for a web page;
   - the "Déployé" section of the README, and the page of `doc/`.
5. **List what a person does by hand,** in order: fill a secret, create a DNS name, and so on. Say what must be done before the merge.

## Remove

1. **Find every reference** to the name in the repository: routes, relay, tile, secrets, monitoring, README, `doc/`.
2. **Say what `prune` will delete** and what stays behind. An Application without a finalizer leaves its resources in place.
3. **Name the data that would be lost** (volumes, databases) and its last backup. Ask before you open the pull request if there is any.
