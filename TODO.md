# Implementation Checklist

This file is the source of truth for project progress. Complete tasks in order unless a dependency is explicitly marked otherwise.

**Status rule:** mark a task complete only after its acceptance criteria pass and the relevant implementation or sanitized evidence is committed.

## Phase 0 — Project and environment

- [x] **LAB-001** — Confirm the virtualization platform for the Windows 11 host.
  - Result: Windows 11 Home with Oracle VirtualBox 7.2.22 selected.
- [x] **LAB-002** — Define the initial VM resource and network plan.
  - Result: planned server-01 baseline was 2 vCPU, 4096 MB RAM, 50 GB dynamically allocated disk, NAT networking.
  - Actual provisioned disk is 40 GB; see the measured baseline in [README.md](README.md) and [LAB-003 evidence](evidence/lab-003-baseline.md).
  - Note: second VM is deferred until the inter-server networking phase.
- [x] **LAB-003** — Install Ubuntu Server on server-01.
  - Result: Ubuntu Server 26.04.1 LTS boots successfully in VirtualBox VM `Ubuntu-Server-DevOps`; guest hostname is `ubuntu-devops`.
  - Verified resources: 2 vCPU, 4096 MB configured RAM, 40 GB dynamically allocated virtual disk, 38 GB root filesystem, 3.8 GiB swap.
  - Verified network: NAT, guest IPv4 `10.0.2.15/24`; Windows-to-guest SSH login succeeds through `127.0.0.1:2222` → guest port 22.
  - Evidence: `evidence/lab-003-baseline.md`.
- [ ] **LAB-004** — Create and install Ubuntu Server on server-02.
  - Acceptance: second VM boots and has a unique hostname and network identity.
- [x] **LAB-005** — Document the lab architecture.
  - Result: verified Windows 11 / VirtualBox / Ubuntu Server architecture, storage layout, NAT addressing, and SSH port-forwarding flow documented.
  - Deliverables: `docs/architecture/lab-architecture.md` and `docs/architecture/lab-architecture.svg`.
  - Evidence: `evidence/lab-005-architecture.md`; host-to-guest TCP and interactive SSH login both verified.

## Phase 1 — Linux administration

- [ ] **LINUX-001** — Inspect OS, kernel, hardware allocation, storage, and filesystem.
  - Acceptance: diagnostic notes include commands and observed output.
- [ ] **LINUX-002** — Create administrative and standard users.
  - Acceptance: users and group memberships are verified; least privilege is applied.
- [ ] **LINUX-003** — Practice ownership, permissions, and ACL fundamentals.
  - Acceptance: access tests prove allowed and denied operations.
- [ ] **LINUX-004** — Manage processes and systemd services.
  - Acceptance: start, stop, restart, enable, inspect, and troubleshoot a service.
- [ ] **LINUX-005** — Inspect and filter system logs.
  - Acceptance: document a repeatable method to investigate a service failure.
- [ ] **LINUX-006** — Manage packages and system updates.
  - Acceptance: package installation, verification, and update procedure documented.

## Phase 2 — SSH and server security

- [ ] **SSH-001** — Configure SSH access to server-01.
  - Acceptance: remote login works from the host or approved lab client.
- [ ] **SSH-002** — Configure key-based authentication.
  - Acceptance: key login succeeds and permissions are verified.
- [ ] **SSH-003** — Apply basic SSH hardening.
  - Acceptance: configuration is validated, service remains accessible, and rollback steps are documented.
- [ ] **SSH-004** — Verify access restrictions and recovery procedure.
  - Acceptance: authorized and unauthorized access cases are tested without locking out administration.

## Phase 3 — Networking

- [ ] **NET-001** — Document IP addressing, interfaces, routes, and DNS.
  - Acceptance: each VM's network configuration is recorded.
- [ ] **NET-002** — Diagnose connectivity using standard network tools.
  - Acceptance: demonstrate checks for interface, route, DNS resolution, and port reachability.
- [ ] **NET-003** — Configure and validate the host firewall.
  - Acceptance: only required lab traffic is allowed and test results are recorded.
- [ ] **NET-004** — Verify communication between server-01 and server-02.
  - Acceptance: name/IP resolution and required port connectivity are tested.

## Phase 4 — Nginx

- [ ] **NGINX-001** — Install and inspect Nginx on server-01.
  - Acceptance: service is active and the default page responds locally.
- [ ] **NGINX-002** — Configure a dedicated site.
  - Acceptance: site configuration passes syntax validation and serves the expected content.
- [ ] **NGINX-003** — Inspect access and error logs.
  - Acceptance: generate requests and identify them in the correct logs.
- [ ] **NGINX-004** — Troubleshoot a deliberately introduced configuration issue.
  - Acceptance: capture symptoms, root cause, fix, and verification in a runbook.

## Phase 5 — Bash automation

- [ ] **BASH-001** — Create a Bash scripting conventions note.
  - Acceptance: document quoting, arguments, exit codes, strict-mode considerations, and safe temporary files.
- [ ] **BASH-002** — Build a system information script.
  - Acceptance: reports hostname, uptime, disk, memory, and load with sensible error handling.
- [ ] **BASH-003** — Build a service health-check script.
  - Acceptance: detects service state, returns meaningful exit codes, and logs results.
- [ ] **BASH-004** — Build a backup script.
  - Acceptance: validates inputs, creates timestamped backups, logs actions, and fails safely.
- [ ] **BASH-005** — Add automated tests or repeatable validation cases.
  - Acceptance: success and failure paths are demonstrated.

## Phase 6 — Python automation

- [ ] **PY-001** — Set up a Python project and virtual environment.
  - Acceptance: dependencies and setup steps are documented; environment is excluded from Git.
- [ ] **PY-002** — Build an infrastructure information utility.
  - Acceptance: collects selected host/system information and handles errors.
- [ ] **PY-003** — Build a network/service health checker.
  - Acceptance: checks configured hosts and ports, reports status, and exits predictably.
- [ ] **PY-004** — Add structured logging and configuration.
  - Acceptance: configuration is external to code and logs are useful for diagnosis.
- [ ] **PY-005** — Add unit tests.
  - Acceptance: tests cover normal and failure cases and can be run with one documented command.

## Phase 7 — Monitoring and operations

- [ ] **MON-001** — Define service and host health indicators.
  - Acceptance: thresholds and check intervals are documented with rationale.
- [ ] **MON-002** — Implement a repeatable health-check workflow.
  - Acceptance: results are timestamped and distinguish healthy, degraded, and failed states.
- [ ] **MON-003** — Document log inspection and incident triage.
  - Acceptance: runbook supports diagnosis from symptom to likely cause.

## Phase 8 — Backup and recovery

- [ ] **BACKUP-001** — Define backup scope, retention, and destination.
  - Acceptance: policy and exclusions are documented.
- [ ] **BACKUP-002** — Implement backup automation.
  - Acceptance: backup integrity can be checked and failures are reported.
- [ ] **BACKUP-003** — Perform a restore test.
  - Acceptance: restore to a clean target and verify recovered data.
- [ ] **BACKUP-004** — Document recovery procedure and recovery results.
  - Acceptance: another person can follow the runbook without undocumented steps.

## Phase 9 — Deployment between servers

- [ ] **DEPLOY-001** — Define a simple application/service deployment target on server-02.
  - Acceptance: application requirements and ports are documented.
- [ ] **DEPLOY-002** — Deploy from server-01 or the approved control machine.
  - Acceptance: deployment is repeatable and does not rely on manual undocumented changes.
- [ ] **DEPLOY-003** — Verify service health and rollback.
  - Acceptance: deployment checks pass and rollback restores the previous working state.

## Phase 10 — Git, CI, and portfolio quality

- [ ] **GIT-001** — Use branches and focused commits for project changes.
  - Acceptance: commit history communicates the purpose of each change.
- [ ] **CI-001** — Add CI checks for Bash and Python assets.
  - Acceptance: workflow runs on pull requests and fails on a deliberate test/lint error.
- [ ] **DOC-001** — Complete architecture, installation, and operations documentation.
  - Acceptance: a new learner can reproduce the lab from the documentation.
- [ ] **DOC-002** — Review repository for secrets and sensitive data.
  - Acceptance: no credentials, private keys, tokens, or sensitive personal/system details are committed.
- [ ] **PORTFOLIO-001** — Publish a project summary and sanitized evidence.
  - Acceptance: README explains the architecture, implemented work, validation, limitations, and next steps.

## Later extensions — Deferred

These are intentionally out of the initial implementation scope. Do not install them until the core lab is stable.

- [ ] **EXT-001** — Explore LXD for Linux containers and VM lifecycle management.
- [ ] **EXT-002** — Explore Juju for application orchestration.
- [ ] **EXT-003** — Explore MAAS for bare-metal provisioning.
- [ ] **EXT-004** — Evaluate Docker, Kubernetes, Terraform, and Ansible based on demonstrated project needs.

---

## Progress summary

- Total tracked tasks: 46
- Completed: 4
- In progress: 0
- Blocked: 0
- Not started: 42

Update this summary whenever task status changes. Do not count a task as complete until its acceptance criteria are verified.
