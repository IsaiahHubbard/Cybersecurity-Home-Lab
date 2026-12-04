# 05 / Windows domain and infrastructure recovery

> **Focus:** Configured Windows Server domain services and recovered major storage problems on the Proxmox host.

## Goal

Support Windows administration exercises and keep the virtual infrastructure stable as storage demands increased.

## What I did

1. Configured Windows Server roles covering Active Directory Domain Services, DNS and DHCP.
2. Created Windows users and groups, prepared an SMB share and configured Group Policy drive mapping.
3. Verified that the Windows 10 client later displayed the mapped `G:` network drive.
4. Investigated a saturated Proxmox LVM thin pool, refreshed the kernel partition table and expanded VM storage.
5. Expanded the Proxmox root filesystem and investigated a second virtual disk for ISO storage.

## How I built it

### 1. Windows services

Configured domain users/groups and DHCP scope parameters for the Windows lab network.

### 2. Shared storage policy

Set up a shared folder and mapped it to a Windows drive using Group Policy Preferences. A Windows 10 screenshot later showed the `G:` drive.

### 3. Proxmox thin-pool recovery

Created an LVM partition on additional available virtual disk space. After the new partition was recognized, extended the volume group and thin pool.

### 4. Root filesystem expansion

Investigated `/var/lib/vz` disk usage, then used `lvextend -r` to enlarge the root logical volume and filesystem.

### 5. Spare disk work

Formatted and mounted a second disk for ISO storage; interrupted copy/verification means the migration was not recorded as complete.

## Results checked

- `local-lvm` recovered from roughly 203 GiB at 100% used to about 853 GiB at 23.79% used.
- Proxmox root expanded from about 128 GB at 91% used to 325 GB at 36% used.
- The domain client displayed a mapped shared `G:` drive.

## Limits and follow-up checks

- The ISO migration to the second disk was interrupted and the final mount was not verified.
- The exact effective DHCP, domain policy application and group-policy attribution require further validation.

## Selected screenshots

**Server Roles Selection**

![Server Roles Selection](screenshots/windows-server-active-directory-04-server-roles-selection.webp)

**Windows10 Mapped Gdrive Success**

![Windows10 Mapped Gdrive Success](screenshots/windows-server-active-directory-17-windows10-mapped-gdrive-success.webp)

**Lvm Expanded Confirmed**

![Lvm Expanded Confirmed](screenshots/proxmox-storage-recovery-05-lvm-expanded-confirmed.webp)

**Root Expansion Complete**

![Root Expansion Complete](screenshots/proxmox-storage-recovery-15-root-expansion-complete.webp)

[Browse all 33 screenshots](SCREENSHOTS.md).

## Detailed technical walkthroughs

- [Windows Server AD DNS DHCP GPO](guides/01-Windows-Server-AD-DNS-DHCP-GPO.md)
- [Windows 10 Drive Mapping](guides/02-Windows-10-Drive-Mapping.md)
- [Windows Validation](guides/03-Windows-Validation.md)
- [Proxmox Storage Recovery](guides/04-Proxmox-Storage-Recovery.md)

## Related documentation

- [Network and VM inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](../docs/COMMAND-REFERENCE.md)
- [Troubleshooting record](../docs/TROUBLESHOOTING.md)
- [Validation and remaining checks](../docs/VALIDATION.md)
