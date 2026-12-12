# rke2_server

Installs RKE2 from `get.rke2.io`.

## Variables

- `rke2_channel` (default `stable`)
- `rke2_version` (default `""`, unpinned) — set to an exact version (e.g. `v1.37.3+rke2r1`) to pin
  instead; takes precedence over `rke2_channel` whenever non-empty.
- `rke2_install_url` (default `https://get.rke2.io`)
- `kubelet_max_pods` — also read here, to size `config.yaml.j2`.
- `pod_cidr_mask_size_per_node` — per-node pod CIDR size; RKE2's bundled Cilium uses
  Kubernetes-native IPAM, so this is actually enforced via
  `kube-controller-manager --node-cidr-mask-size`, not a Cilium Helm value.
