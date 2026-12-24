# Windows Automation Lab Architecture

This diagram shows the WinRM execution flow, credential isolation, TLS validation, approval gates, and offline syntax CI pipeline for the personal Windows Server lab.

```mermaid
flowchart LR
    subgraph Controller["Linux / WSL Ansible Controller"]
        ENV["Local Env Vars<br/>LAB_WINRM_USER<br/>LAB_WINRM_PASSWORD<br/>LAB_LOCAL_USER_PASSWORD"]
        CFG["ansible.cfg +<br/>inventory/hosts.ini<br/>inventory/group_vars/windows.yml"]
        PB["Playbooks<br/>(read-only + gated mutating)"]
    end

    subgraph Gates["Safety Controls"]
        APP["Explicit Gate<br/>lab_change_approved=true<br/>(mutating playbooks)"]
        TLS["WinRM HTTPS :5986<br/>server_cert_validation: validate"]
    end

    subgraph Targets["Authorized Personal Windows Lab"]
        W1["win01.example.com"]
        W2["win02.example.com"]
    end

    subgraph CI["GitHub Actions (Offline)"]
        SYN["ansible-playbook<br/>--syntax-check"]
    end

    ENV --> PB
    CFG --> PB
    PB --> APP
    APP --> TLS
    TLS -->|"NTLM / HTTPS"| W1
    TLS -->|"NTLM / HTTPS"| W2
    PB -.->|"PR / Push"| SYN
```

## Validation Scope

- **Verified offline in CI:** `ansible-playbook --syntax-check` across all playbooks under `playbooks/*.yml` using `ansible-core`, `pywinrm`, and `ansible.windows`.
- **Deferred to authorized personal lab:** Live WinRM HTTPS handshake, trusted CA certificates, Windows module execution, and idempotence testing.
- **Safety boundaries:** Never point `inventory/hosts.ini` at employer systems; never commit `.env` files, vault passwords, or logs containing secrets.
