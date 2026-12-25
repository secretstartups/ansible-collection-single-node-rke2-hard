# cli_tools

Installs `kubectl`, `helm`, `tfenv` and `flux` as standalone binaries under `/usr/local/bin`, plus
`zsh` and `oh-my-zsh`, set up as the default shell/config for `root` and for any user created
afterwards. Package install (`zsh`, `git`) is split per `ansible_os_family` (`Debian.yml` /
`RedHat.yml`); everything else is OS-agnostic.

## What it does

- **kubectl** -- downloaded from `dl.k8s.io`. Skipped if `/usr/local/bin/kubectl` already exists
  (e.g. the version-matched symlink `rke2_server` creates), so run this role after `rke2_server`
  if both are in the same play.
- **helm** -- installed via the upstream `get-helm-3` script.
- **tfenv** -- cloned from GitHub into `/opt/tfenv`, with `tfenv`/`terraform` symlinked onto
  `PATH`. This role does not install a Terraform version; run `tfenv install <version>` on the
  host for that.
- **flux** -- installed via the upstream `install.sh` script. Skipped (via the task's `creates`
  guard) if `/usr/local/bin/flux` already exists.
- **zsh** -- installed and set as `root`'s shell (`ansible.builtin.user`) and as the default for
  new users, via `/etc/default/useradd`'s `SHELL` (read by `useradd`) and, on Debian,
  `/etc/adduser.conf`'s `DSHELL` (read by `adduser`, which ignores `/etc/default/useradd`).
  Existing non-root users are left untouched.
- **oh-my-zsh** -- cloned from GitHub into `~/.oh-my-zsh` for both `root` and `/etc/skel` (so it's
  present in any home directory created afterwards, the same new-user-defaults mechanism as the
  shell change above), with a templated `.zshrc` enabling `cli_tools_omz_plugins`. Existing
  non-root users are left untouched.

## Variables

- `cli_tools_kubectl_version` (default `""`, latest stable) -- set to an exact version (e.g.
  `"v1.33.1"`) to pin instead.
- `cli_tools_helm_version` (default `""`, latest release).
- `cli_tools_tfenv_version` (default `"master"`) -- git ref (branch or tag) to check out for tfenv
  itself.
- `cli_tools_flux_version` (default `""`, latest release).
- `cli_tools_zsh_shell` (default `/usr/bin/zsh`).
- `cli_tools_omz_version` (default `"master"`) -- git ref (branch or tag) to check out for
  oh-my-zsh itself.
- `cli_tools_omz_theme` (default `"robbyrussell"`).
- `cli_tools_omz_plugins` (default `[git, aws, kubectl, vault, terraform]`).
