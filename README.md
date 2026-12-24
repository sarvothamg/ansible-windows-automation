# Ansible Windows Automation

Personal lab examples for Windows Server administration with Ansible and WinRM. Hostnames use fictional example.com addresses; never run against employer infrastructure.

See [docs/architecture.md](docs/architecture.md) for the WinRM execution, TLS validation, approval gate, and offline CI architecture diagram.

## Setup and syntax checks

From the repository root, in a Linux/WSL controller:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install ansible-core pywinrm
ansible-galaxy collection install -r requirements.yml
for playbook in playbooks/*.yml; do ansible-playbook "$playbook" --syntax-check || exit 1; done
```

Set LAB_WINRM_USER and LAB_WINRM_PASSWORD securely in the local environment (do not commit credentials). Replace the fictional inventory addresses only with your own authorized lab hosts. Use trusted WinRM TLS certificates.

## Examples

- Read-only information collection: `ansible-playbook playbooks/collect_windows_info.yml`.
- Other playbooks intentionally require explicit `lab_change_approved=true` and a limited host selection. For example:

```bash
ansible-playbook playbooks/create_directory.yml --limit server01 -e lab_change_approved=true
```

Review each task before approval. Reboot, update, service, file deletion and user creation change the target host. The local user playbook also requires LAB_LOCAL_USER_PASSWORD. Check mode behavior varies by module and does not guarantee safety.

## Structure

- `inventory/`: fictional inventory and variable files
- `playbooks/`: Windows information, files, users, services, features, updates and reboot
- `roles/windows_info/`: read-only facts example
- `files/`: fictional sample
- `requirements.yml`: Ansible collection

CI performs syntax checks only. Real WinRM connectivity, Windows module execution and idempotence require separate authorized lab verification.
