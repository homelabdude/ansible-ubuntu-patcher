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
