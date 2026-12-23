# ansible-ubuntu-patcher

Ansible playbook to patch Ubuntu VMs: `apt update`, `apt upgrade`, optional dist-upgrade, optional autoremove, and reboot.

## Setup

1. Edit `inventory.ini` — add your hosts and set `ansible_user`.
2. Run the playbook (see examples below).

## Usage

### Standard patch (update + safe-upgrade + reboot if needed)
```bash
ansible-playbook -i inventory.ini patch.yml
```

### With dist-upgrade
```bash
ansible-playbook -i inventory.ini patch.yml -e do_dist_upgrade=true
```

### With autoremove
```bash
ansible-playbook -i inventory.ini patch.yml -e do_autoremove=true
```

### Full run (dist-upgrade + autoremove + force reboot)
```bash
ansible-playbook -i inventory.ini patch.yml \
  -e do_dist_upgrade=true \
  -e do_autoremove=true \
  -e force_reboot=true
```

### Target a subset of hosts
```bash
ansible-playbook -i inventory.ini patch.yml -l web1,web2
```

### Rolling updates (patch N hosts at a time)
```bash
ansible-playbook -i inventory.ini patch.yml -e batch_size=5
```

## Sudo passwords

If all hosts share the same sudo password, pass `-K` at runtime — Ansible will prompt once:
```bash
ansible-playbook -i inventory.ini patch.yml -K
```

For **different sudo passwords per host**, store them in encrypted `host_vars/` files:

```bash
# Create an encrypted vars file for each host (prompts for a vault password)
ansible-vault create host_vars/web1.yml
```

Add this inside each file:
```yaml
ansible_become_password: "host_specific_password"
```

Then run with `--ask-vault-pass` (or `--vault-password-file`):
```bash
ansible-playbook -i inventory.ini patch.yml --ask-vault-pass
```

Ansible automatically picks up `ansible_become_password` from `host_vars/` — no changes needed in the playbook.

To edit an existing vault file later:
```bash
ansible-vault edit host_vars/web1.yml
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `do_dist_upgrade` | `false` | Run `apt dist-upgrade` |
| `do_autoremove` | `false` | Run `apt autoremove --purge` |
| `force_reboot` | `false` | Reboot even if `/var/run/reboot-required` is absent |
| `reboot_timeout` | `600` | Seconds to wait for host to come back after reboot |
| `batch_size` | `0` | Hosts to patch at once (`0` = all in parallel) |
| `target_hosts` | `ubuntu_hosts` | Inventory group to target |

## Forgejo upgrades (`forgejo-upgrade.yml`)

Upgrades a binary-installed Forgejo (`/usr/local/bin/forgejo` + systemd unit) to the newest stable release on Codeberg. It:

1. Finds the newest stable release **on the installed major version** (e.g. 15.0.2 → 15.0.14).
2. Downloads the binary and verifies its SHA-256 against the published checksum.
3. Takes a `forgejo dump` backup (keeps the last 3 in `/var/backups/forgejo`).
4. Stops Forgejo, swaps the binary (old one kept as `forgejo.prev`), starts it and waits for `/api/healthz`.
5. If the health check fails, restores the previous binary and fails the run.

Add the Forgejo host(s) to a `forgejo_hosts` group in your inventory:
```ini
[forgejo_hosts]
scm-ubuntu
```

```bash
# Patch-level upgrade within the current major
ansible-playbook -i inventory.ini forgejo-upgrade.yml

# Major upgrade (read the release notes first: majors can include breaking changes and DB migrations)
ansible-playbook -i inventory.ini forgejo-upgrade.yml -e forgejo_allow_major=true

# Pin a specific version
ansible-playbook -i inventory.ini forgejo-upgrade.yml -e forgejo_version=15.0.14
```

Hosts without `/usr/local/bin/forgejo` are skipped, and hosts already on the target version are a no-op, so it is safe to schedule.

**Restoring a dump** (only needed if a major upgrade migrated the database and the old binary then won't start): see the Forgejo docs on `forgejo dump` / restore — unzip the dump, restore the database file/SQL and `data/`, and put back `app.ini`.

| Variable | Default | Description |
|---|---|---|
| `forgejo_version` | `latest` | Target version, or `latest` (newest on current major) |
| `forgejo_allow_major` | `false` | Allow moving to a new major version |
| `forgejo_backup` | `true` | Take a `forgejo dump` before upgrading |
| `forgejo_backup_keep` | `3` | Dumps to keep |
| `forgejo_bin` / `forgejo_config` / `forgejo_work_dir` | `/usr/local/bin/forgejo` / `/etc/forgejo/app.ini` / `/var/lib/forgejo` | Install paths |
| `forgejo_health_url` | `http://127.0.0.1:3000/api/healthz` | Health check endpoint |

## GitHub mirrors (`forgejo-mirror.yml`)

Creates a Forgejo pull mirror for every GitHub repo you own. GitHub stays the primary; Forgejo pulls changes every hour, and mirrors are read-only there. The playbook only adds missing mirrors, so schedule it (e.g. daily) to pick up new repos. It never changes or deletes existing Forgejo repos.

It runs on the `forgejo_hosts` group, the same as `forgejo-upgrade.yml`, and needs no sudo. It reads these from the environment of the machine running Ansible (in Semaphore, use a variable group and store them as secrets):

| Environment variable | Value |
|---|---|
| `FORGEJO_TOKEN` | Forgejo token with `read:user` and `write:repository` |
| `GITHUB_TOKEN` | Fine-grained GitHub token: all repositories, read-only **Contents** and **Metadata** |

```bash
ansible-playbook -i inventory.ini forgejo-mirror.yml
```

| Variable | Default | Description |
|---|---|---|
| `forgejo_url` | `http://127.0.0.1:3000` | Forgejo's address as seen from the Forgejo host |
| `mirror_interval` | `1h0m0s` | How often Forgejo pulls (set when the mirror is created) |
| `mirror_forks` | `true` | Include forks |
| `mirror_exclude` | `[]` | Repo names to skip |

Branches, tags and commits are mirrored; issues, pull requests, releases and wikis are not. Forgejo stores the GitHub token for private mirrors, so when it expires, update it in each private mirror's repository settings. Mirrors follow force-pushes and branch deletions on GitHub, so they are not a substitute for backups.
