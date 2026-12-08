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
    └── Ubuntu-Server-DevOps (VM; NAT)
        ├── Guest hostname: ubuntu-devops
        ├── SSH: 127.0.0.1:2222 → guest port 22
        └── Current role: primary administration / lab server

A second Ubuntu VM (server-02) is deferred until inter-server networking
and deployment tasks begin.
```

### Host and software baseline

| Component | Verified configuration |
|---|---|
| Host OS | Windows 11 Home |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| VM name | Ubuntu-Server-DevOps |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Guest hostname | `ubuntu-devops` |
| Kernel | `7.0.0-48-generic` |
| Architecture | x86-64 |
| VM CPU allocation | 2 vCPU |
| VM memory allocation | 4096 MB (guest reports approximately 3.3 GiB usable) |
| Virtual disk | 40 GB, dynamically allocated |
| Root logical volume / filesystem | 38 GB |
| Root filesystem free space at baseline capture | 29 GB |
| Swap | 3.8 GiB |
| Network mode | NAT |
| Guest IPv4 | `10.0.2.15/24` |
| SSH forwarding | Host `127.0.0.1:2222` → guest `10.0.2.15:22` |
| SSH validation | Successful login from Windows PowerShell |

**Resource-plan deviation:** the initial planning checklist specified a 50 GB virtual disk. The VM was provisioned with a 40 GB dynamically allocated disk instead. The actual configuration above is authoritative; the disk was not enlarged. The Ubuntu LVM root logical volume was expanded to use the available partition space.

The guest IPv4 address is assigned within VirtualBox NAT. The host connects through the configured loopback port-forwarding rule; the guest address is not a public address.

## Architecture documentation

The verified single-server topology, host-to-guest SSH flow, storage layout, and network diagram are documented in [the LAB-005 architecture record](docs/architecture/lab-architecture.md), with the [SVG architecture diagram](docs/architecture/lab-architecture.svg) and [validation evidence](evidence/lab-005-architecture.md).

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
