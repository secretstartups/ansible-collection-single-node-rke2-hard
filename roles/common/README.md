# common

Distro-agnostic prerequisites (packages, repos) and the firewall rule for the Kubernetes API server
port (6443), split per `ansible_os_family` (`Debian.yml` / `RedHat.yml`).

## Required variables

- `hardening_api_allowed_source_cidr` — source CIDR allowed to reach 6443. No default on purpose;
  the literal value `"any"` is accepted (open to the world) but must be chosen explicitly.
