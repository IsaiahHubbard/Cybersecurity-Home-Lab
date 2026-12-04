# 04 / Adversary emulation and network monitoring

> **Focus:** Installed MITRE Caldera and worked through a Security Onion deployment, documenting boot, login, package, and service problems.

## Goal

Add an adversary-emulation platform and a network monitoring system to the existing security lab.

## What I did

1. Deployed Caldera on a dedicated Proxmox VM and addressed Python environment and package installation errors.
2. Recovered enough of the Caldera service to reach its login interface.
3. Created a Security Onion VM, investigated boot and login failures, and repaired the local operating system account.
4. Resolved SELinux labeling and setup script location problems.
5. Reached Security Onion standalone management/network configuration review.

## How I built it

### 1. Caldera setup

Used an appropriate Python environment, read server logs and fixed startup errors until the login page was visible.

### 2. Security Onion boot recovery

Investigated ISO boot issues, GRUB entry editing, filesystem and user-account recovery.

### 3. Installer recovery

Found the installer path, corrected permissions/labels where needed, and reached the standalone configuration workflow.

### 4. Network settings

Recorded the intended management address `10.10.1.56/24`, gateway `10.10.1.254` and allowed network `10.10.1.0/24`.

## Results checked

- Caldera login interface appeared and some HTTP endpoints responded.
- Security Onion login was restored and the standalone settings review screen was reached.

## Limits and follow-up checks

- No end-to-end Caldera adversary-emulation run was captured.
- Security Onion SOC portal operation, packet ingestion, and Suricata/Zeek alerts were not confirmed.

## Selected screenshots

**Login Visible**

![Login Visible](screenshots/caldera-and-security-onion-08-login-visible.png)

**Review Settings**

![Review Settings](screenshots/caldera-and-security-onion-04-review-settings.png)

**Fixed Bridge Ping**

![Fixed Bridge Ping](screenshots/caldera-and-security-onion-03-fixed-bridge-ping.png)

[Browse all 39 screenshots](SCREENSHOTS.md).

## Detailed technical walkthroughs

- [Proxmox Network and Storage](guides/01-Proxmox-Network-and-Storage.md)
- [Caldera Installation and Recovery](guides/02-Caldera-Installation-and-Recovery.md)
- [Security Onion Installation and Login Recovery](guides/03-Security-Onion-Installation-and-Login-Recovery.md)
- [Security Onion Static Setup](guides/04-Security-Onion-Static-Setup.md)
- [Validation Limits and Lessons](guides/05-Validation-Limits-and-Lessons.md)

## Related documentation

- [Network and VM inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](../docs/COMMAND-REFERENCE.md)
- [Troubleshooting record](../docs/TROUBLESHOOTING.md)
- [Validation and remaining checks](../docs/VALIDATION.md)
