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

## Planned lab architecture

```text
Windows 11 Host
└── Ubuntu virtual machines
    ├── server-01 — administration, SSH, networking, Nginx
    └── server-02 — application / deployment target
```

The hypervisor and VM networking configuration will be documented in `docs/architecture/` and `docs/installation/` once selected and validated.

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

Suggested task states:

- [ ] Not started
- [x] Completed and validated

A checked item should have corresponding implementation and/or evidence in the repository.

## Initial environment

- Host OS: Windows 11 Home
- Target server OS: Ubuntu Server (version to be recorded after installation)
- Virtualization: to be selected and documented
- Git hosting: GitHub

Exact VM resources, network mode, Ubuntu release, and tool versions will be recorded after the lab environment is created and tested.

## Security

This is a learning lab. Use non-production credentials and isolated networking where appropriate. Do not expose SSH or application services to the public internet unless the task explicitly requires it and the security implications have been reviewed.

## License

No license has been selected yet. Until one is added, all rights are reserved by the repository owner.
