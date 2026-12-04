# 01 / Platform and network foundation

> **Focus:** Built a nested virtualization lab using VMware Workstation Pro and Proxmox VE. Configured pfSense, multiple virtual networks, Kali Linux, Ubuntu Server, and Docker with Portainer.

## Goal

Create a manageable lab where training systems and security tools can run on separate virtual networks.

## What I did

1. Set up Proxmox VE inside a VMware Workstation Pro virtual machine and reviewed the Proxmox VM inventory.
2. Configured the lab bridge `vmbr1` and pfSense interfaces for an untagged LAN plus VLANs 10, 20, and 30.
3. Assigned Kali Linux to the security workstation network and Ubuntu Server to VLAN 30.
4. Installed Docker and Portainer on the Ubuntu Docker server and confirmed the Portainer service was accessible over HTTPS.
5. Used both the Proxmox console and SSH to administer systems and troubleshoot network access.

## How I built it

### 1. Virtualization

Enabled nested virtualization, created the Proxmox virtual machine, and reviewed storage and network bridges.

### 2. Firewall and VLANs

Configured pfSense WAN/LAN interfaces, VLAN interfaces, and initial firewall rules. The subnet design separated security systems, Windows systems, and vulnerable targets.

### 3. Linux hosts

Installed Kali Linux and Ubuntu Server, confirmed IP settings, and connected the Ubuntu server to the Docker lab.

### 4. Container management

Installed Docker Engine and Portainer and opened Portainer over TCP 9443. Docker services run inside VM 203, not on the Proxmox host.

## Results checked

- Proxmox management was reachable at `192.168.10.10` during the build.
- The Ubuntu Docker VM was later verified at `10.10.30.50` on VLAN 30.
- Portainer returned HTTP 200 through an authenticated SSH tunnel.

## Limits and follow-up checks

- The existence of VLANs and firewall rules does not prove strong isolation. Restrict egress and test permitted/denied paths before exposing vulnerable targets.

## Selected screenshots

**Proxmox Virtual Machines**

![Proxmox Virtual Machines](screenshots/network-setup-proxmox-virtual-machines.png)

**Pfsense Vlan Configuration**

![Pfsense Vlan Configuration](screenshots/pfsense-firewall-pfsense-vlan-configuration.png)

**Portainer Dashboard**

![Portainer Dashboard](screenshots/docker-portainer-portainer-dashboard.png)

[Browse all 19 screenshots](SCREENSHOTS.md).

## Detailed technical walkthroughs

- [Proxmox and Virtualization](guides/01-Proxmox-and-Virtualization.md)
- [pfSense and VLANs](guides/02-pfSense-and-VLANs.md)
- [Kali Linux](guides/03-Kali-Linux.md)
- [Ubuntu Server](guides/04-Ubuntu-Server.md)
- [Docker and Portainer](guides/05-Docker-and-Portainer.md)

## Related documentation

- [Network and VM inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](../docs/COMMAND-REFERENCE.md)
- [Troubleshooting record](../docs/TROUBLESHOOTING.md)
- [Validation and remaining checks](../docs/VALIDATION.md)
