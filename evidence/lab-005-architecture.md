# LAB-005 — Architecture Documentation Evidence

## Result

**Status: Complete.** The verified single-server lab architecture and its network flow are documented and diagrammed under `docs/architecture/`.

## Deliverables

- [Architecture document](../docs/architecture/lab-architecture.md)
- [Architecture diagram (SVG)](../docs/architecture/lab-architecture.svg)

## Evidence basis

The documentation is based on the following observed results supplied during the 2026-12-08 lab verification:

### Host and VM

- Host OS: Windows 11 Home.
- Hypervisor: Oracle VirtualBox 7.2.22.
- VM: `Ubuntu-Server-DevOps`.
- Guest: Ubuntu Server 26.04.1 LTS, hostname `ubuntu-devops`.
- Guest kernel: `7.0.0-48-generic`, architecture x86-64.
- VM allocation: 2 vCPU and 4096 MB RAM.
- Virtual disk: 40 GB VDI, dynamically allocated.

### Storage

- `lsblk`: `/dev/sda` 40 GB; `/dev/sda2` 2 GB mounted at `/boot`; `/dev/sda3` 38 GB for LVM.
- `vgs`: `ubuntu-vg` approximately 38 GB, 0 GB free.
- `lvs`: `ubuntu-lv` approximately 38 GB.
- `df -h /`: 38 GB total, 7.2 GB used, 29 GB available, 21% utilization.

### Network and SSH

- Guest interface: `enp0s3`, IPv4 `10.0.2.15/24`.
- VirtualBox NAT forwarding: TCP host `127.0.0.1:2222` to guest `10.0.2.15:22`.
- `systemctl status ssh.socket --no-pager`: socket enabled and active; listeners shown on `0.0.0.0:22` and `[::]:22`.
- Windows PowerShell `Test-NetConnection 127.0.0.1 -Port 2222`: `TcpTestSucceeded : True`.
- Windows PowerShell `ssh alb@127.0.0.1 -p 2222`: authentication succeeded and an interactive Ubuntu guest shell opened.

## Acceptance criteria

- [x] Host and hypervisor are documented.
- [x] Guest OS, hostname, CPU, and memory are documented.
- [x] VDI capacity and guest storage layers are documented.
- [x] NAT addressing and SSH port-forwarding path are documented.
- [x] Host-to-guest TCP reachability is verified.
- [x] Interactive SSH login is verified.
- [x] Architecture diagram is saved in `docs/architecture/`.
- [x] Documentation and diagram are committed to the existing branch.

## Scope boundaries

This task documents the current architecture. It does not claim completion of LAB-004 (second VM), SSH key authentication, SSH hardening, firewall configuration, Nginx, or application deployment.
