# hardening

CIS/NIST-aligned OS hardening: wraps `devsec.hardening.os_hardening` / `devsec.hardening.ssh_hardening`,
adds unattended security upgrades / `dnf-automatic`, AIDE file-integrity checks, and auditd rules
(including a Kubernetes-aware ruleset template, applied once a container runtime exists).
Firewall tasks are split per `ansible_os_family` (`Debian.yml` uses `ufw`, `RedHat.yml` uses
`ansible.posix`/`firewalld`).

## Required variables

- `hardening_ssh_allowed_source_cidr` — source CIDR allowed to reach SSH. No default on purpose;
  the literal value `"any"` is accepted (open to the world) but must be chosen explicitly.

## Other variables

- `hardening_unattended_upgrades_automatic_reboot` (default `false`)
- `hardening_unattended_upgrades_automatic_reboot_time` (default `"03:30"`)
- `hardening_aide_check_timer_oncalendar` (default `"daily"`)
- `kubelet_max_pods`, `nf_conntrack_max`, `neigh_gc_thresh1/2/3`, `inotify_max_user_instances`,
  `inotify_max_user_watches` — kernel limits sized for the pod density you intend to run, set by the
  caller (no role default).
