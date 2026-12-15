# cilium

Tunes RKE2's bundled Cilium CNI config. Also templates the Kubernetes-aware auditd ruleset
(`templates/k8s-audit.rules.j2`) once the node is Ready -- this needs a live containerd socket to
watch, which only exists once `rke2_server` has started, so it runs here (the last role in the
chain) rather than in `hardening`. Assumes auditd is already installed, which the `hardening` role
does earlier in the chain.

## Variables

- `containerd_socket_path` (default `/run/k3s/containerd/containerd.sock`) — socket watched by the
  templated auditd rule; override if a consumer's container runtime path differs.
