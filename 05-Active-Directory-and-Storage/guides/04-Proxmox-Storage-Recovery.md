> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# Proxmox storage and connectivity recovery — December 3, 2026

> **Project:** Ultimate Cybersecurity Home Lab  
> **Purpose:** Recover nested Proxmox VMs after `local-lvm` saturation and increase space for ISO storage.  
> **Evidence:** 16 screenshots, sourced from the December 3 recovery conversation.  
> **Status:** `local-lvm` and `/` root successfully expanded; ISO move to the second disk **not completed**; full VM functionality remains to be tested.

## Lab layout

Windows host -> VMware Workstation Pro -> nested Proxmox VE node `pve` -> lab VMs. The Proxmox server has a virtual 2 TB `/dev/sda` and a separate 1 TB `/dev/sdb` shown in Linux. On the Windows host, E: reported **2,000,397,791,232 bytes total** with **796,933,672,960 bytes free** before further virtual storage writes.

> **Important capacity limit:** Expanded LVM volumes represent *virtual/logical capacity*, not physical free space. The free physical space on the Windows E: drive may be much smaller than the total unallocated capacity visible inside Proxmox. No further increase should be performed without checking actual physical free space.

## VM inventory before further recovery

| VMID | VM name | State in captured `qm list` | Configured boot disk / RAM |
|---|---|---|---|
| 201 | prod-fw (pfSense) | Running | 32 GB / 2048 MB |
| 202 | prod-kali | Running | 120 GB / 8192 MB |
| 203 | prod-docker | Stopped | 160 GB / 16000 MB |
| 204 | prod-ms2 | Stopped | 32 GB / 2048 MB |
| 205 | prod-wazuh | Stopped | 160 GB / 8192 MB |
| 206 | prod-nessus | Stopped | 40 GB / 4096 MB |
| 207 | prod-caldera | Stopped | 50 GB / 8129 MB |
| 208 | prod-so | Stopped | 200 GB / 16384 MB |
| 209 | prod-dc | Running | 64 GB / 4096 MB |
| 210 | prod-win10 | Running | 64 GB / 4096 MB |

These are configuration/status snapshots, not application health checks. Running all VMs simultaneously would exceed available memory.

## What broke and how it was fixed

### 1. Commands entered in the wrong shell

The Windows CMD prompt initially rejected `Get-Volume`, `lsblk`, `vgs`, and `lvs`. `Get-Volume` is a PowerShell command; Linux storage commands belong on Proxmox.

![CMD showing incorrect commands](../screenshots/proxmox-storage-recovery-01-powershell-cmd-confusion.webp)

**Fix:** Run `Get-Volume -DriveLetter E` in PowerShell, and run Proxmox commands after SSH login or directly in the VM console.

![E: host free space](../screenshots/proxmox-storage-recovery-02-windows-host-e-free-space.webp)

### 2. `local-lvm` was 100% full

The Proxmox 2 TB `/dev/sda` had the physical volume group `pve` split across `/dev/sda3`, `/dev/sda4`, and `/dev/sda5`. The `pve/data` thin pool was about **202.94 GiB at 100%** and VMs had experienced `io-error` conditions.

![Initial full thin pool](../screenshots/proxmox-storage-recovery-03-proxmox-disk-and-lvm-before.webp)

A new LVM partition was created in the previously unallocated disk space using `sgdisk -N 6 -t 6:8e00 /dev/sda`. Because `partprobe` and `parted` were missing, the kernel initially reported `/dev/sda6` not present. `partx -a -n 6 /dev/sda` refreshed the kernel partition table. Once `/dev/sda6` appeared, the following commands succeeded:

```bash
pvcreate /dev/sda6
vgextend pve /dev/sda6
lvresize -L +650G --poolmetadatasize +1G pve/data
```

![Kernel partition table reload issue](../screenshots/proxmox-storage-recovery-04-partition-reload-errors.webp)

![Thin pool recovered](../screenshots/proxmox-storage-recovery-05-lvm-expanded-confirmed.webp)

**Verified result:** `pve/data` enlarged to **852.94 GiB**, with **23.79% used** and **3.99% thin-pool metadata usage**. `pvesm status` confirmed `local-lvm` was active. The VM disk logical volumes remained listed.

### 3. Proxmox root filesystem still nearly full

Despite the fix to `local-lvm`, `df -h /` showed `/dev/mapper/pve-root` at **128 GB total, 111 GB used, 12 GB free (91%)**. Two major directories were:

- `/var/lib/vz/template/iso` — roughly **42 GB** of ISO installers
- `/var/lib/vz/images` — roughly **42 GB** of VM-related files (including VM 206 Nessus and VM 209 domain controller files)

![VMs and original root fullness](../screenshots/proxmox-storage-recovery-06-vm-inventory-and-root-space.webp)

![Original root file usage](../screenshots/proxmox-storage-recovery-08-large-files-identification.webp)

### 4. Attempt to move ISO files to a second virtual disk

A separate `/dev/sdb` appeared as 1 TB with no recognized filesystem. The disk was formatted as ext4 labeled `proxmox-isos` and mounted at `/mnt/iso-new`.

![Identifying sdb](../screenshots/proxmox-storage-recovery-09-sdb-detection.webp)

![Formatting and initial copy](../screenshots/proxmox-storage-recovery-10-sdb-ext4-format-and-copy-attempt.webp)

The copy of about 42 GB of ISOs hung or took an unexpectedly long time. Further copy/verify commands were queued before the active copy completed; it was interrupted with Ctrl+C. A subsequent check confirmed `/dev/sdb` was still mounted at `/mnt/iso-new`, but the ISO copy was **incomplete**, and `/var/lib/vz/template/iso-backup` did **not** exist. The desired permanent mount at `/var/lib/vz/template/iso` was **not verified**.

![Commands queued during copy](../screenshots/proxmox-storage-recovery-11-command-queue-during-copy.webp)

![Interruption and failed verification](../screenshots/proxmox-storage-recovery-12-copy-cancelled-no-final-mount.webp)

![Partial copy on sdb](../screenshots/proxmox-storage-recovery-13-partial-iso-transfer.webp)

**Status:** Preserve original ISO directory and existing VM files. Do **not** delete the originals or assume the separate disk will remount automatically. Resume and verify copy later if desired.

### 5. Expand root directly instead

After SSH to `192.168.10.10` timed out, access was restored using the Proxmox console. `vgs` showed `pve` with approximately **1003.99 GiB free** in the volume group. The root filesystem was increased with:

```bash
lvextend -r -L +200G /dev/pve/root
```

![SSH timeout](../screenshots/proxmox-storage-recovery-14-ssh-timeout.webp)

![Verified root expansion](../screenshots/proxmox-storage-recovery-15-root-expansion-complete.webp)

**Verified result:** root filesystem grew to approximately **325 GB**, with **111 GB used, 201 GB free, 36% utilization**. This solved the immediate root filesystem capacity issue without deleting ISOs or VM disks.

### 6. VM RAM pressure

The Proxmox host `free -h` showed roughly **23 GiB total and 11 GiB available** at one point, while one individual VM's panel displayed **4.00 GiB / 4.00 GiB** memory usage. We discussed increasing RAM, but **no successful memory allocation change is documented**.

![Individual guest memory at 100 percent](../screenshots/proxmox-storage-recovery-16-individual-vm-memory-saturated.webp)

## Verified recovery summary

| Item | Before | After | Status |
|---|---|---|---|
| Proxmox `pve/data` / `local-lvm` | 202.94 GiB, 100% full | 852.94 GiB, 23.79% used | Confirmed via `lvs` / `pvesm` |
| Proxmox root (`/`) | 128 GB, 91% used | 325 GB, 36% used; 201 GB free | Confirmed via `df -h /` |
| Extra disk `/dev/sdb` | No filesystem detected | ext4 `proxmox-isos`; mounted at `/mnt/iso-new` during check | Confirmed, but permanent configuration not confirmed |
| ISO move | Original files on root | Copy attempted, interrupted / partially copied | Not complete |
| All cybersecurity services operational | Some VMs stopped | No final health check | Not verified |
| Host physical capacity | E: ~797 GB decimal free earlier | Not rechecked after later writes | Monitor |

## Follow-up verification

```bash
pvesm status
qm list
lvs -o lv_name,lv_size,data_percent,metadata_percent pve
df -h /
findmnt /mnt/iso-new
free -h
```

After the host's free space and RAM are reviewed, restart remaining VMs gradually and verify Docker/Portainer, Wazuh, Nessus, Caldera and Security Onion services one at a time.

## Lessons learned

- Distinguish Windows CMD, Windows PowerShell and Linux shells.
- Check both hypervisor-level virtual space and actual Windows disk free space.
- An LVM thin pool can be full even while other partitions have free space.
- A separate `local` directory store is distinct from the `local-lvm` thin pool.
- Verify copies and mounts before deleting or moving original ISO files.
- Use screenshots and observed outputs to separate proven fixes from pending configuration.
