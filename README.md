# subract's dotfiles

# Usage

Symlink as needed to appropriate locations - I use Ansible to automate this task.

## Package notes

### pi

Pi coding agent config: `stow --adopt pi` (targets `$HOME`). Stows `settings.json`, `extensions/neuralwatt.json`, and the `skills/` dir into `~/.pi/agent/` as symlinks.

Deliberately **not** stowed (local state / secrets):

- `~/.pi/agent/auth.json` — credentials
- `~/.pi/agent/web-search.json`
- `sessions/`, `cache/`, `npm/`, `bin/`, `models-store.json`, `pi-acp/`, extension logs

Note: `settings.json` is mutated by pi itself (changelog versions, package/model changes), so expect occasional diffs to commit.

### ssh-agent

This package creates a systemd user service that starts an SSH agent, and a `.pam_environment` file that sets the appropriate environment variable. After installing the package, run 
```bash
systemctl --user enable --now ssh-agent
```
