# rke2_server

Installs RKE2 from `get.rke2.io`.

## Variables

- `rke2_channel` (default `stable`)
- `rke2_version` (default `""`, unpinned) — set to an exact version (e.g. `v1.37.3+rke2r1`) to pin
  instead; takes precedence over `rke2_channel` whenever non-empty.
- `rke2_install_url` (default `https://get.rke2.io`)
- `rke2_token` (default `""`, auto-generated) — the cluster token written into
  `config.yaml`. When left empty, the role reuses a token already persisted at
  `/etc/rancher/rke2/rke2-token` on the target, or generates a new random one
  and persists it there, so re-runs don't rotate it. Set it explicitly to use
  a token managed elsewhere (e.g. a secret store).
- `kubelet_max_pods` (default `250`) — also read by the `hardening` role, to size
  `99-kubernetes-cilium.conf.j2`; must match that role's default of the same name.
- `pod_cidr_mask_size_per_node` (default `24`) — per-node pod CIDR size; RKE2's bundled Cilium uses
  Kubernetes-native IPAM, so this is actually enforced via
  `kube-controller-manager --node-cidr-mask-size`, not a Cilium Helm value.
