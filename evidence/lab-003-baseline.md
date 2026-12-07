# LAB-003 — Ubuntu Server Installation and Baseline Evidence

## Result

**Status: Complete.** Ubuntu Server boots successfully in VirtualBox and is reachable from the Windows 11 host over the configured SSH port-forward.

## Environment

| Item | Observed value |
|---|---|
| Windows host | Windows 11 Home |
| Hypervisor | Oracle VirtualBox 7.2.22 |
| Virtual machine name | `Ubuntu-Server-DevOps` |
| Guest hostname | `ubuntu-devops` |
| Guest OS | Ubuntu 26.04.1 LTS |
| Kernel | `7.0.0-48-generic` |
| Architecture | x86-64 |
| Virtual CPUs | 2 |
| Configured guest memory | 4096 MB |
| Memory reported usable by guest | approximately 3.3 GiB |
| Virtual disk | 40 GB, dynamically allocated |
| Root logical volume / filesystem | 38 GB |
| Root filesystem usage at evidence capture | 7.2 GB used, 29 GB available (21%) |
| Swap | 3.8 GiB |
| Network adapter | NAT |
| Guest IPv4 | `10.0.2.15/24` |
| SSH daemon | enabled and active |
| SSH port forwarding | host `127.0.0.1:2222` → guest `10.0.2.15:22` |

## Resource-plan deviation

The original LAB-002 plan specified a 50 GB dynamically allocated virtual disk. The actual VM was created with a 40 GB dynamically allocated disk. The VM was not resized. The guest's LVM root logical volume was extended to consume the available space in its partition, resulting in a 38 GB root filesystem.

The 40 GB virtual disk capacity and 38 GB root filesystem are different layers and are both recorded above.

## Guest verification

Commands executed inside the Ubuntu guest:

```bash
hostnamectl
df -h /
free -h
ip -br addr
sudo systemctl status ssh
sudo lvs
sudo vgs
```

Key observed output:

- `hostnamectl`: static hostname `ubuntu-devops`; Ubuntu 26.04.1 LTS; kernel `7.0.0-48-generic`; x86-64; VirtualBox virtualization.
- `df -h /`: root filesystem `/dev/mapper/ubuntu--vg-ubuntu--lv`, size 38G, 7.2G used, 29G available, 21% use.
- `free -h`: 3.3 GiB memory total, approximately 2.9 GiB available; 3.8 GiB swap, unused at capture.
- `ip -br addr`: interface `enp0s3` is UP with IPv4 `10.0.2.15/24`.
- `systemctl status ssh`: SSH service is enabled and active; sshd listens on port 22.
- LVM verification: logical volume `ubuntu-lv` is approximately 38 GiB; volume group `ubuntu-vg` has no free extents remaining after root expansion.

## Host-to-guest SSH verification

Commands executed in Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
ssh alb@127.0.0.1 -p 2222
```

Observed results:

- `Test-NetConnection` returned `TcpTestSucceeded : True`.
- SSH authentication succeeded and displayed the Ubuntu 26.04.1 LTS login banner.
- The interactive shell prompt identified the guest as `alb@ubuntu-devops`.

The username is recorded only as the login identity used for this validation; no password, private key, or credential material is stored in this repository.

## Acceptance criteria

- [x] VM boots successfully.
- [x] OS release is recorded.
- [x] Guest hostname is recorded.
- [x] CPU and memory allocation are recorded.
- [x] Virtual disk and root filesystem capacity are recorded.
- [x] Guest network interface and IPv4 address are recorded.
- [x] SSH service is active.
- [x] Windows host can reach the forwarded SSH port and complete an SSH login.

## Scope notes

This evidence confirms the installation and initial connectivity baseline only. It does not claim that SSH key authentication, SSH hardening, firewall configuration, Nginx, or the second VM have been completed. Those remain separate tasks in `TODO.md`.
