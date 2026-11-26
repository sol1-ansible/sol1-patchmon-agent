# sol1-patchmon-agent

Ansible role to deploy and configure the [PatchMon](https://patchmon.io) agent via the auto-enrollment script.

The role is idempotent: it skips installation if `/etc/patchmon/config.yml` already exists, and uses `blockinfile` to manage only the integrations block on subsequent runs.

## Requirements

- `curl` must be available on the target host
- `systemd` must be the init system

## Role Variables

### Required

| Variable | Description |
|---|---|
| `patchmon_url` | Base URL of your PatchMon instance (e.g. `https://patchmon.example.com`) |
| `patchmon_token_key` | Auto-enrollment token key |
| `patchmon_token_secret` | Auto-enrollment token secret |

### Optional

| Variable | Default | Description |
|---|---|---|
| `patchmon_friendly_name` | `{{ inventory_hostname }}` | Display name shown in the PatchMon UI |
| `patchmon_docker_enabled` | `false` | Enable Docker integration |
| `patchmon_compliance_mode` | `"on-demand"` | Compliance scan mode (`on-demand`, `scheduled`, etc.) |
| `patchmon_openscap_enabled` | `true` | Enable OpenSCAP compliance scanning |
| `patchmon_docker_bench_enabled` | `false` | Enable Docker Bench security scanning |
| `patchmon_ssh_proxy_enabled` | `false` | Enable SSH proxy |
| `patchmon_rdp_proxy_enabled` | `false` | Enable RDP proxy |

## Example Playbook

Minimal — required vars only:

```yaml
- name: Deploy PatchMon agent
  hosts: all
  become: true
  roles:
    - role: sol1-patchmon-agent
      vars:
        patchmon_url: "https://patchmon.example.com"
        patchmon_token_key: "mykey"
        patchmon_token_secret: "mysecret"
```

With all options:

```yaml
- name: Deploy PatchMon agent
  hosts: all
  become: true
  roles:
    - role: sol1-patchmon-agent
      vars:
        patchmon_url: "https://patchmon.example.com"
        patchmon_token_key: "mykey"
        patchmon_token_secret: "mysecret"
        patchmon_friendly_name: "web-prod-01"
        patchmon_docker_enabled: true
        patchmon_compliance_mode: "on-demand"
        patchmon_openscap_enabled: true
        patchmon_docker_bench_enabled: true
        patchmon_ssh_proxy_enabled: false
        patchmon_rdp_proxy_enabled: false
```

Storing credentials in a vault file (`group_vars/all/vault.yml`):

```yaml
vault_patchmon_token_key: "mykey"
vault_patchmon_token_secret: "mysecret"
```

```yaml
- name: Deploy PatchMon agent
  hosts: all
  become: true
  roles:
    - role: sol1-patchmon-agent
      vars:
        patchmon_url: "https://patchmon.example.com"
        patchmon_token_key: "{{ vault_patchmon_token_key }}"
        patchmon_token_secret: "{{ vault_patchmon_token_secret }}"
```

## License

