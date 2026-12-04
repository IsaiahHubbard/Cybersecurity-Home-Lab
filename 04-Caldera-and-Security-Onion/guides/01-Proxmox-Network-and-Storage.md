> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# 01 — Proxmox network and storage recovery

## Goal

Keep the nested Proxmox lab working while adding Caldera and Security Onion. The Windows host runs VMware Workstation Pro; nested Proxmox `pve` contains pfSense and the other lab VMs. VM 207 was used for Caldera and VM 208 for Security Onion.

## Network problem and fix

From the saved November 22 terminal log, SSH jump access was initially unsuccessful with `No route to host`. Proxmox had the internal `vmbr1` bridge configured as **`10.10.1.0/24`**. That is the subnet's network address, not an appropriate host interface address in this `/24` subnet. A route lookup to `10.10.1.254` showed its source as `10.10.1.0`.

A backup of `/etc/network/interfaces` was made, `vmbr1` was changed to **`10.10.1.10/24`**, and network interfaces were reloaded. The recorded validation commands were:

```bash
ip -br addr show vmbr1
ping -c 3 10.10.1.254
```

The screenshot/log showed `vmbr1` UP at `10.10.1.10/24`, and **3 packets transmitted, 3 received, 0% loss** to the pfSense gateway `10.10.1.254`. This verifies that one Proxmox-to-gateway path worked; it does not prove that all VLAN rules are safe.

![Bridge connectivity verified](../screenshots/caldera-and-security-onion-03-fixed-bridge-ping.png)

## VMs with paused/error states

Several VMs appeared to be running, but `qm status ... --verbose` returned `qmpstatus: io-error`. The saved troubleshooting log records `qm resume` and checks for VMs 201–203 and VM 207. At least the first recovered machine returned `qmpstatus: running`. These observations are evidence of VM troubleshooting, not proof that all services inside each VM were healthy.

![VM recovery](../screenshots/caldera-and-security-onion-04-recover-virtual-machines.png)

## Storage exhaustion while working on Security Onion

The saved troubleshooting evidence shows the Proxmox LVM-thin pool reaching 100% utilization and later disk/partition work. In additional screenshots, Proxmox `/` became 100% full (79 GB total, 75 GB used). The Security Onion ISO upload encountered a space problem, and storage partition/LVM resizing was investigated. A later screenshot shows `pve` with partition work involving the additional 100 GB and 50 GB areas on the backing virtual disk.

This was a **Proxmox-host storage issue**, separate from the earlier Nessus guest-disk expansion documented in this stage. The precise final storage allocations and free space were not verified in the evidence currently saved, so I do not claim the storage is now permanently fixed.

![Proxmox disk investigation](../screenshots/caldera-and-security-onion-10-proxmox-partition-change.png)

![Proxmox root filesystem full](../screenshots/caldera-and-security-onion-11-proxmox-root-full.png)

## Lessons

- A network address like `10.10.1.0` should not be assigned to a normal `/24` host interface.
- Test each changed network configuration with interface status and targeted reachability checks.
- A VM shown as running can still be internally paused or experiencing an I/O problem.
- Thin-pool capacity and root filesystem capacity are **different** storage limits; inspect both before uploading multi-gigabyte ISOs.
- For a nested lab, document host, guest, disk, logical volume and application status separately.
