# hardening

CIS/NIST-aligned OS hardening: wraps `devsec.hardening.os_hardening` / `devsec.hardening.ssh_hardening`,
adds unattended security upgrades / `dnf-automatic`, and AIDE file-integrity checks. (The
Kubernetes-aware auditd ruleset lives in the `cilium` role instead, since it needs a container
runtime that doesn't exist yet when this role runs.) Firewall tasks are split per `ansible_os_family`
(`Debian.yml` uses `ufw`, `RedHat.yml` uses `ansible.posix`/`firewalld`).

## Required variables

- `hardening_ssh_allowed_source_cidr` — source CIDR allowed to reach SSH. No default on purpose;
  the literal value `"any"` is accepted (open to the world) but must be chosen explicitly.

## Other variables

- `hardening_unattended_upgrades_automatic_reboot` (default `false`)
- `hardening_unattended_upgrades_automatic_reboot_time` (default `"03:30"`)
- `hardening_aide_check_timer_oncalendar` (default `"daily"`)
- `kubelet_max_pods` (default `250`), `nf_conntrack_max` (default `524288`),
  `neigh_gc_thresh1/2/3` (defaults `8192`/`32768`/`65536`), `inotify_max_user_instances`
  (default `8192`), `inotify_max_user_watches` (default `524288`) — kernel limits sized for the pod
  density you intend to run; override together if you size the node differently.
  `kubelet_max_pods` must match `rke2_server`'s default of the same name.
