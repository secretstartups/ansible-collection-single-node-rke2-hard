# secretstartups.single_node_rke2_hard

A reusable Ansible collection for bootstrapping a hardened, single-node
RKE2 + Cilium Kubernetes host. Extracted from
[`ws-kube-iac`](https://github.com/secretstartups/ws-kube-iac), which
remains the reference consumer and keeps its own copy of these roles
unchanged — this collection is the reusable, publishable form of the same
four roles, for any other pipeline (including WorkShop's Recipe runner)
that wants to run them against infrastructure.

Targets any host `ansible_os_family` reports as `Debian` or `RedHat`.

## Roles

### `hardening`

CIS/NIST-aligned OS hardening: wraps `devsec.hardening.os_hardening` /
`devsec.hardening.ssh_hardening`, adds unattended security upgrades /
`dnf-automatic`, AIDE file-integrity checks, and auditd rules (including a
Kubernetes-aware ruleset template, `k8s-audit.rules.j2`, intended to be
applied once a container runtime exists — see "What this collection does
NOT include" below). Firewall tasks are split per `ansible_os_family`
(`Debian.yml` uses `ufw`, `RedHat.yml` uses `ansible.posix`/`firewalld`).

Required variable, no default on purpose:
- `hardening_ssh_allowed_source_cidr` — source CIDR allowed to reach SSH.
  The literal value `"any"` is accepted (open to the world) but must be
  chosen explicitly.

Other variables (see `roles/hardening/defaults/main.yml`):
`hardening_unattended_upgrades_automatic_reboot` (default `false`),
`hardening_unattended_upgrades_automatic_reboot_time` (default `"03:30"`),
`hardening_aide_check_timer_oncalendar` (default `"daily"`).

Also reads (set by the caller, no role default):
`kubelet_max_pods`, `nf_conntrack_max`, `neigh_gc_thresh1/2/3`,
`inotify_max_user_instances`, `inotify_max_user_watches` — kernel limits
sized for the pod density you intend to run (used in
`templates/99-kubernetes-cilium.conf.j2`).

### `common`

Distro-agnostic prerequisites (packages, repos) and the firewall rule for
the Kubernetes API server port (6443), split the same way as `hardening`
(`Debian.yml` / `RedHat.yml`).

Required variable, no default on purpose:
- `hardening_api_allowed_source_cidr` — source CIDR allowed to reach 6443.
  Same "no silent default" rule as above.

### `rke2_server`

Installs RKE2 from `get.rke2.io`. Defaults to the `stable` channel; set
`rke2_version` to an exact version (e.g. `v1.37.3+rke2r1`) to pin instead —
it takes precedence over `rke2_channel` whenever non-empty.

Variables:
- `rke2_channel` (default `stable`)
- `rke2_version` (default `""`, unpinned)
- `rke2_install_url` (default `https://get.rke2.io`)
- `kubelet_max_pods` — also read here, to size `config.yaml.j2`
- `pod_cidr_mask_size_per_node` — per-node pod CIDR size; RKE2's bundled
  Cilium uses Kubernetes-native IPAM, so this is actually enforced via
  `kube-controller-manager --node-cidr-mask-size`, not a Cilium Helm value.

### `cilium`

Tunes RKE2's bundled Cilium CNI config
(`templates/rke2-cilium-config.yaml.j2`) — no variables of its own beyond
what `rke2_server`'s `config.yaml.j2` already establishes.

## What this collection does NOT include

`ws-kube-iac`'s own `site.yml` has `post_tasks` that are specific to its
pipeline, not part of a reusable role, and are deliberately **not**
duplicated here:
- Detecting the containerd socket path and templating the Kubernetes-aware
  audit rules (`hardening/templates/k8s-audit.rules.j2`) — this needs a
  running container runtime, so it has to run after `rke2_server` as a
  separate step, with a destination path the caller controls.
- Fetching the kubeconfig back to the control machine and rewriting its
  server address to the target's public IP/hostname.

Any consumer needing that behavior should replicate it as its own
post-task, the way `ws-kube-iac/ansible/site.yml` does.

## Installing

```bash
# Build locally (produces secretstartups-single_node_rke2_hard-<version>.tar.gz)
ansible-galaxy collection build

# Install the built tarball for local testing
ansible-galaxy collection install secretstartups-single_node_rke2_hard-*.tar.gz

# Once published (see below), consumers install it from WorkShop's Pulp
# Galaxy-compatible endpoint instead of a tarball.
```

## Publishing to WorkShop, and running it against infrastructure

WorkShop's backend (`workshop-be`) already has a complete pipeline for
Ansible Galaxy collections — nothing here needs new WorkShop code, only
these steps:

1. **Build the artifact** — `ansible-galaxy collection build` in this repo,
   producing `secretstartups-single_node_rke2_hard-<version>.tar.gz`.
2. **Register the package in WorkShop (one-time per org)** — via the
   Library tab's "Add Package" (or `POST
   organizations/:orgId/library/pulp/packages`), with `packageType:
   ansible_galaxy_collection`, `name: secretstartups.single_node_rke2_hard`,
   and **no** `upstreamUrl` — omitting it marks the package
   `WORKSHOP_HOSTED` rather than a mirror of public Galaxy, and creates the
   backing Pulp repository + distribution.
3. **Publish a version** — WorkShop's "Publish from CI" (`pulp.publish` job)
   checks out this repo at a given ref and uploads an already-built artifact
   to Pulp's content API — **confirmed**: it does not build the collection
   itself, it only uploads a path that must already exist in the repo at
   that ref. This repo therefore commits each built tarball under `dist/`
   (e.g. `dist/secretstartups-single_node_rke2_hard-1.0.0.tar.gz`, rebuilt
   and re-committed on every `galaxy.yml` version bump); give the publish
   form that path as `Artifact path`, with `Repository URL` and `Ref`
   pointing at this repo/branch.
4. **Verify** — the collection appears in the org's Library, with a Pulp
   Galaxy-compatible distribution URL
   (`<PULP_API_URL>/pulp_ansible/galaxy/<base_path>/api/`).
5. **Run it against infrastructure** — via a WorkShop Recipe's "Ansible
   Galaxy" stage, each stage specifying `collection:
   secretstartups.single_node_rke2_hard`, a `version`, one `roleName`
   (`hardening`, `common`, `rke2_server`, or `cilium`), and a target.
   Each stage installs the collection from Pulp and runs exactly one role
   against the target. To replicate the full bootstrap, chain four stages
   in one Recipe, in this order: `hardening` → `common` → `rke2_server` →
   `cilium`.

## License

MIT
