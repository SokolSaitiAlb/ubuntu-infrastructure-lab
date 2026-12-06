# Ubuntu Infrastructure Lab

A hands-on infrastructure and DevOps learning project focused on building, securing, automating, monitoring, and documenting Linux server environments.

The lab is developed incrementally. Each task should produce working infrastructure, reproducible commands or configuration, validation evidence, and concise documentation.

## Objectives

- Administer Ubuntu Server from the command line.
- Manage users, groups, permissions, processes, services, logs, storage, and packages.
- Configure SSH access and apply basic server hardening.
- Understand IP addressing, DNS, ports, routing, and host firewalls.
- Deploy and operate Nginx.
- Write Bash automation with input validation, logging, and reliable exit codes.
- Build Python tools for infrastructure checks and automation.
- Implement monitoring, backup, restore, and troubleshooting procedures.
- Practice Git-based change management and, in later stages, CI/CD and container workflows.

## Lab architecture

```text
Windows 11 Home (Host)
└── Oracle VirtualBox 7.2.22
    ├── ubuntu-server-01 — administration, SSH, networking, Nginx
    └── ubuntu-server-02 — application / deployment target (later phase)
```

### Host and software baseline

| Component | Selected configuration |
|---|---|
| Host OS | Windows 11 Home |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| Guest OS | Ubuntu Server 26.04.1 LTS (ISO selected; installation pending) |
| Initial VM | ubuntu-server-01 |
| Initial VM CPU | 2 vCPU |
| Initial VM memory | 4096 MB |
| Initial VM disk | 50 GB, dynamically allocated |
| Initial VM network | NAT |
| Git hosting | GitHub |

The initial VM resource allocation is a lab baseline and can be adjusted after installation and performance validation. A second VM will be introduced only when inter-server networking and deployment tasks begin.

## Repository layout

| Path | Purpose |
|---|---|
| `docs/architecture/` | Architecture decisions, diagrams, and network design |
| `docs/installation/` | Host, VM, and server installation procedures |
| `docs/troubleshooting/` | Fault investigation and resolutions |
| `docs/runbooks/` | Repeatable operational procedures |
| `server-01/ssh/` | SSH configuration and access controls |
| `server-01/networking/` | Network configuration and diagnostics |
| `server-01/nginx/` | Nginx configuration and deployment notes |
| `server-02/` | Second-server configuration and application deployment |
| `bash/` | Shell automation scripts |
| `python/` | Python infrastructure utilities |
| `monitoring/` | Health checks, metrics, logs, and alerting exercises |
| `backup-restore/` | Backup, restore, and recovery procedures |
| `evidence/` | Sanitized test output, screenshots, and validation records |

## Working principles

1. **Understand before automating:** document the manual procedure before scripting it.
2. **Verify every change:** include commands and expected results for validation.
3. **Keep secrets out of Git:** never commit passwords, private keys, tokens, or sensitive host data.
4. **Make work reproducible:** record prerequisites, commands, configuration, and rollback steps.
5. **Document evidence:** add sanitized evidence for completed milestones.
6. **Do not claim completion without proof:** update `TODO.md` only after acceptance criteria pass.

## How progress is tracked

See [TODO.md](TODO.md) for the implementation checklist, task IDs, acceptance criteria, and status.

A checked item means its acceptance criteria have been verified and supporting implementation or evidence is committed.

## Security

This is a learning lab. Use non-production credentials and isolated networking where appropriate. Do not expose SSH or application services to the public internet unless the task explicitly requires it and the security implications have been reviewed.

## License

No license has been selected yet. Until one is added, all rights are reserved by the repository owner.
