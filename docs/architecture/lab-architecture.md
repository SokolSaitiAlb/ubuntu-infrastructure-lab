# LAB-005 — Lab Architecture

## Purpose

This document records the verified single-server lab architecture hosted on Windows 11 Home using Oracle VirtualBox. The second Ubuntu VM is intentionally deferred.

## Architecture

See [lab-architecture.svg](lab-architecture.svg) for the network and host-to-guest diagram.

### Host

| Component | Verified configuration |
|---|---|
| Operating system | Windows 11 Home |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| Management shell | PowerShell 7.7.0 |
| VM name | `Ubuntu-Server-DevOps` |
| Virtual disk file | `%USERPROFILE%\VirtualBox VMs\Ubuntu-Server-DevOps\Ubuntu-Server-DevOps.vdi` |
| Virtual disk format | VDI |
| Virtual disk capacity | 40 GB |
| Allocation | Dynamically allocated |

The VDI capacity is the configured virtual capacity, not necessarily the current physical size of the VDI file on the host.

## Guest

| Component | Verified configuration |
|---|---|
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Hostname | `ubuntu-devops` |
| Kernel | `7.0.0-48-generic` |
| Architecture | x86-64 |
| vCPU | 2 |
| Configured memory | 4096 MB |
| Guest IPv4 | `10.0.2.15/24` |
| Network attachment | VirtualBox NAT |

### Storage layout

| Layer | Device | Capacity |
|---|---|---:|
| Virtual disk | `/dev/sda` | 40 GB |
| Boot partition | `/dev/sda2` | 2 GB |
| LVM physical partition | `/dev/sda3` | 38 GB |
| LVM volume group | `ubuntu-vg` | 38 GB |
| LVM logical volume | `ubuntu-lv` | 38 GB |
| Root filesystem | `/` | 38 GB |

At the 2026-12-08 verification, root usage was 7.2 GB, available space was 29 GB, and utilization was 21%. The volume group reported 0 GB free because the logical volume uses the available volume-group extents.

## Network and SSH flow

VirtualBox NAT port forwarding is configured as follows:

| Rule | Value |
|---|---|
| Rule name | SSH |
| Protocol | TCP |
| Host address | `127.0.0.1` |
| Host port | `2222` |
| Guest address | `10.0.2.15` |
| Guest port | `22` |

Connection path:

1. The administrator runs an SSH client on the Windows host.
2. The client connects to `127.0.0.1:2222`.
3. VirtualBox NAT forwards the TCP connection to `10.0.2.15:22`.
4. The Ubuntu guest accepts the connection through the enabled and active `ssh.socket`.
5. SSH authentication completes and the interactive shell opens as the configured guest account.

The guest's NAT address is private to the VirtualBox NAT network. Host-side access is performed through the loopback forwarding rule; this configuration does not establish public SSH exposure.

## Verification record

Verified on 2026-12-08:

### Ubuntu guest

- `lsblk` showed a 40 GB `/dev/sda`, a 2 GB `/boot` partition, and a 38 GB LVM partition.
- `vgs` reported `ubuntu-vg` at approximately 38 GB with 0 free extents.
- `lvs` reported `ubuntu-lv` at approximately 38 GB.
- `df -h /` reported 38 GB total, 7.2 GB used, 29 GB available, 21% utilization.
- `systemctl status ssh.socket --no-pager` reported `active (running)`, `enabled`, listening on `0.0.0.0:22` and `[::]:22`.

### Windows host

PowerShell command:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

Observed result: `TcpTestSucceeded : True`.

SSH command:

```powershell
ssh alb@127.0.0.1 -p 2222
```

Observed result: password authentication succeeded, Ubuntu 26.04.1 LTS login banner displayed, and the interactive prompt identified the guest as `alb@ubuntu-devops`.

## Scope and limitations

- This document describes the currently verified single-VM topology.
- A second server is not provisioned as part of this architecture baseline.
- SSH key-based authentication and SSH hardening have not been demonstrated by these checks.
- Firewall policy, Nginx, monitoring, and application deployment are separate future tasks.
- No credentials or private key material are included in this repository.

## Related records

- [LAB-003 installation baseline](../../evidence/lab-003-baseline.md)
- [LAB-005 architecture evidence](../../evidence/lab-005-architecture.md)
- [Project task checklist](../../TODO.md)
