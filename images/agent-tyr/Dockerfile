# The image of tyr: Shepod's agent, with kubectl and helm.
#   docker build -t shepod-agent-tyr:dev images/agent-tyr
# Only COPY, no RUN: the arm64 image needs no emulation.
FROM registry.k8s.io/kubectl:v1.36.8@sha256:77966e0fd3e051675279e947dd669df39ed9875f46ca4a0320a99e0d20c5f7e3 AS kubectl
# helm comes from ArgoCD's own image, so that tyr renders a chart with the same version as ArgoCD.
# Keep the version of homelab_gitops (clusters/bleu-malygos/argocd).
FROM quay.io/argoproj/argocd:v3.6.7@sha256:a7a33ec4006a976e962585ba7333777e5c065ba92e7860b4d5f8a91f6e826910 AS argocd

# The same tag as the core, or the one just before: the core refuses an older contract.
FROM ghcr.io/jbwittner/shepod-agent:main-20261227144527-d93b29f@sha256:b065e623d0866f1ebdb153155f1d21348d18d92868f41aede60d77c8c5ea9d97
COPY --from=kubectl /bin/kubectl /usr/local/bin/kubectl
COPY --from=argocd /usr/local/bin/helm /usr/local/bin/helm
