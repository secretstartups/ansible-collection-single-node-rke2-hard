# cli_tools

Installs `kubectl`, `helm` and `tfenv` as standalone binaries under `/usr/local/bin`, plus `zsh`,
set as the default shell for `root` and for any user created afterwards. Package install (`zsh`,
`git`) is split per `ansible_os_family` (`Debian.yml` / `RedHat.yml`); everything else is
OS-agnostic.

## What it does

- **kubectl** -- downloaded from `dl.k8s.io`. Skipped if `/usr/local/bin/kubectl` already exists
  (e.g. the version-matched symlink `rke2_server` creates), so run this role after `rke2_server`
  if both are in the same play.
- **helm** -- installed via the upstream `get-helm-3` script.
- **tfenv** -- cloned from GitHub into `/opt/tfenv`, with `tfenv`/`terraform` symlinked onto
  `PATH`. This role does not install a Terraform version; run `tfenv install <version>` on the
  host for that.
- **zsh** -- installed and set as `root`'s shell (`ansible.builtin.user`) and as the default for
  new users, via `/etc/default/useradd`'s `SHELL` (read by `useradd`) and, on Debian,
  `/etc/adduser.conf`'s `DSHELL` (read by `adduser`, which ignores `/etc/default/useradd`).
  Existing non-root users are left untouched.

## Variables

- `cli_tools_kubectl_version` (default `""`, latest stable) -- set to an exact version (e.g.
  `"v1.33.1"`) to pin instead.
- `cli_tools_helm_version` (default `""`, latest release).
- `cli_tools_tfenv_version` (default `"master"`) -- git ref (branch or tag) to check out for tfenv
  itself.
- `cli_tools_zsh_shell` (default `/usr/bin/zsh`).
