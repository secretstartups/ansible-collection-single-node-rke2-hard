# secretstartups.single_node_rke2_hard

A reusable Ansible collection for bootstrapping a hardened, single-node
RKE2 + Cilium Kubernetes host. Extracted from
[`ws-kube-iac`](https://github.com/secretstartups/ws-kube-iac), which
remains the reference consumer and keeps its own copy of these roles
unchanged — this collection is the reusable, publishable form of the same
roles, for any other pipeline (including WorkShop's Recipe runner)
that wants to run them against infrastructure.

Targets any host `ansible_os_family` reports as `Debian` or `RedHat`.

## Roles

### `hardening`

CIS/NIST-aligned OS hardening: wraps `devsec.hardening.os_hardening` /
`devsec.hardening.ssh_hardening`, adds unattended security upgrades /
`dnf-automatic`, and AIDE file-integrity checks. (The Kubernetes-aware
auditd ruleset, `k8s-audit.rules.j2`, moved to the `cilium` role — see that
role below — since it needs a container runtime that doesn't exist yet when
this role runs.) Firewall tasks are split per `ansible_os_family`
(`Debian.yml` uses `ufw`, `RedHat.yml` uses `ansible.posix`/`firewalld`).

Required variable, no default on purpose:
- `hardening_ssh_allowed_source_cidr` — source CIDR allowed to reach SSH.
  The literal value `"any"` is accepted (open to the world) but must be
  chosen explicitly.

Other variables (see `roles/hardening/defaults/main.yml`):
`hardening_unattended_upgrades_automatic_reboot` (default `false`),
`hardening_unattended_upgrades_automatic_reboot_time` (default `"03:30"`),
`hardening_aide_check_timer_oncalendar` (default `"daily"`).

Also reads: `kubelet_max_pods` (default `250`), `nf_conntrack_max`
(default `524288`), `neigh_gc_thresh1/2/3` (defaults `8192`/`32768`/`65536`),
`inotify_max_user_instances` (default `8192`), `inotify_max_user_watches`
(default `524288`) — kernel limits sized for the pod density you intend to
run (used in `templates/99-kubernetes-cilium.conf.j2`); override together if
you size the node differently. `kubelet_max_pods` must match `rke2_server`'s
default of the same name.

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
- `kubelet_max_pods` (default `250`) — also read by the `hardening` role, to
  size `99-kubernetes-cilium.conf.j2`; must match that role's default of the
  same name.
- `pod_cidr_mask_size_per_node` (default `24`) — per-node pod CIDR size;
  RKE2's bundled Cilium uses Kubernetes-native IPAM, so this is actually
  enforced via `kube-controller-manager --node-cidr-mask-size`, not a Cilium
  Helm value.

#### Troubleshooting a failed token resolve or config template

Resolving/persisting `rke2_token` and templating it into
`/etc/rancher/rke2/config.yaml` are redacted (`no_log`) by default since
both handle it in plaintext. On failure, a non-redacted hint is always
shown pointing at the likely cause (permissions, disk space).

Two variables go further, the same way as `workshop_register`'s:
- `rke2_server_debug` (default `false`) — on failure, also print the failed
  task's own (non-secret) error message, without exposing `rke2_token`.
  Safe to leave on, including in production.
- `rke2_server_no_log` (default `true`) — set to `false` to disable
  redaction entirely and see the full, unredacted output, including
  `rke2_token` in plaintext. Use this only for a one-off manual run, never
  routinely or in CI, and don't let the output linger in stored logs.

### `cilium`

Tunes RKE2's bundled Cilium CNI config
(`templates/rke2-cilium-config.yaml.j2`). Also templates the
Kubernetes-aware auditd ruleset (`templates/k8s-audit.rules.j2`) once the
node is Ready — this needs a live containerd socket, which only exists once
`rke2_server` has started, so it lives here (the last role in the chain)
rather than in `hardening`. Assumes auditd is already installed, which the
`hardening` role does earlier in the chain.

Variables:
- `containerd_socket_path` (default `/run/k3s/containerd/containerd.sock`)
  — socket watched by the templated auditd rule; override if a consumer's
  container runtime path differs.

### `cli_tools`

Installs `kubectl`, `helm` and `tfenv` as standalone binaries under `/usr/local/bin`, plus `zsh`,
set as the default shell for `root` and for any user created afterwards. Independently usable;
runs after `rke2_server` in `site.yml` so it doesn't clobber the version-matched `kubectl` symlink
that role creates.

Variables (see `roles/cli_tools/defaults/main.yml`):
- `cli_tools_kubectl_version` (default `""`, latest stable).
- `cli_tools_helm_version` (default `""`, latest release).
- `cli_tools_tfenv_version` (default `"master"`) -- git ref to check out for tfenv itself; this
  role doesn't install a Terraform version, only the version manager.
- `cli_tools_zsh_shell` (default `/usr/bin/zsh`).

### `workshop_register`

Opt-in: does nothing unless `workshop_cluster_registration_token` is set, so
the collection works standalone without WorkShop. Runs after `cilium`, since
it needs an up cluster, not just an installed one.

Exchanges a WorkShop-issued registration token for a `KubernetesCluster`
record: `POST {{ workshop_api_url }}/infrastructures/clusters/self-register`
with the node's `/etc/machine-id` as the dedup key (`externalId`) and its
RKE2 kubeconfig. Registering again with the same `externalId` refreshes the
existing cluster instead of creating a duplicate, so rerunning this role (or
the whole playbook) against the same host is harmless — see
`ClusterRegistrationService` in `workshop-be`.

RKE2's own kubeconfig (`/etc/rancher/rke2/rke2.yaml`) points `server` at
`127.0.0.1`, which only resolves on the node itself. The copy sent to
WorkShop is rewritten to `workshop_registration_public_address` first; the
file on disk is left untouched. Get a registration token from WorkShop's
`POST infrastructures/registration-tokens`.

Variables (see `roles/workshop_register/defaults/main.yml`):
- `workshop_cluster_registration_token` (default `""`) — unset, this role
  is a no-op.
- `workshop_api_url` (default `""`) — required once the token is set.
- `workshop_registration_public_address` (default: the address Ansible
  connected through) — override if that isn't the address WorkShop can
  reach the node on (e.g. behind a NAT gateway or load balancer).
- `workshop_registration_cluster_name` (default: the inventory hostname) —
  only used the first time this node registers.
- `workshop_registration_install_addons` (default `true`).

#### Troubleshooting a failed registration

Before attempting registration, this role checks that `workshop_api_url` is
reachable (DNS + TCP) and fails fast with a clear message if not, rather than
burning three silent 30s retries. If the API call itself fails, the error is
classified (bad/expired token, wrong URL, WorkShop-side error, connectivity
failure) and that hint is always shown — the task's own request/response is
redacted (`no_log`) because it carries `workshop_cluster_registration_token`
and the node's kubeconfig, but the classification never needs those.

Two variables go further:
- `workshop_debug` (default `false`) — on failure, also print a sanitized
  summary (status code, URL, response body, timing, attempt count) that
  still never includes the token or kubeconfig. Safe to leave on, including
  in production.
- `workshop_register_no_log` (default `true`) — set to `false` to disable
  redaction entirely and see the full, unredacted request/response,
  including the token and kubeconfig in plaintext. Use this only for a
  one-off manual run, never routinely or in CI, and don't let the output
  linger in stored logs.

## What this collection does NOT include

`ws-kube-iac`'s own `site.yml` has one `post_task` that is specific to its
pipeline, not part of a reusable role, and is deliberately **not**
duplicated here:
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
   (`hardening`, `common`, `rke2_server`, `cilium`, `cli_tools`, or
   `workshop_register`), and a target. Each stage installs the collection
   from Pulp and runs exactly one role against the target. To replicate the
   full bootstrap, chain stages in one Recipe, in this order: `hardening` →
   `common` → `rke2_server` → `cilium`. Add a `cli_tools` stage anywhere
   after `rke2_server` for `kubectl`/`helm`/`tfenv`/`zsh` (it's optional and
   independent of the cluster itself). Add a final `workshop_register`
   stage, with `workshop_cluster_registration_token` set from a token the
   Recipe injects (e.g. as a sealed variable), to have the Recipe register
   the cluster it just built with WorkShop automatically.

## License

MIT
