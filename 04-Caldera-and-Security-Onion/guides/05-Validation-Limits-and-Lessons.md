> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# 05 — Validation, findings, and resume-ready summary

## Confirmed results vs. open work

| Test / milestone | Status from evidence |
|---|---|
| Proxmox `vmbr1` interface corrected to `10.10.1.10/24` | **Confirmed** by saved command output |
| Three successful ICMP replies from `10.10.1.254` | **Confirmed** by saved ping output |
| Caldera Python dependency issues worked through | **Confirmed** troubleshooting and package installation in log |
| Caldera login page appeared; successful login is unverified | **Confirmed** screenshot |
| Caldera authenticated login and full agent/adversary exercise | **Not demonstrated** |
| Proxmox storage capacity permanently stabilized | **Not fully demonstrated** |
| Security Onion local `isaiah` user recreated and successful sudo login | **Confirmed** screenshot chronology |
| SELinux relabel marker set, with later successful login | **Confirmed** screenshots |
| Setup program found and launched | **Confirmed** screenshots |
| Security Onion 2.4.211 static setup summary shown | **Confirmed** screenshot |
| Security Onion finished setup, SOC dashboard, alert ingestion | **Not demonstrated** |
| Full VLAN isolation and sensor traffic mirroring | **Not demonstrated** |

## What I learned

1. **Network addresses matter.** A bridge misconfigured with the subnet address can prevent reliable communications; targeted interface and ping checks help isolate the problem.
2. **Package versions and Python environments matter.** Pinning dependencies for an older Caldera release required dealing with modern Python packaging and native wheel builds.
3. **A listening port does not guarantee a healthy web app.** Caldera was bound to a port while still returning timeouts and HTTP 500.
4. **Storage errors can propagate.** Both Proxmox thin-pool usage and Proxmox root filesystem limits need attention before working with large ISOs and VMs.
5. **Linux rescue is a layered process.** GRUB parameters, dracut, chroot, user databases, SELinux labels and application setup are different stages.
6. **Screenshots support careful claims.** A wizard review page is not the same as a verified running SOC dashboard.

## Resume-ready bullet ideas

- Built and troubleshot a nested Proxmox cybersecurity lab with pfSense networking and dedicated Caldera and Security Onion virtual machines.
- Diagnosed and corrected Proxmox bridge addressing, restoring connectivity to a pfSense gateway with verified ICMP tests.
- Recovered access to a Security Onion appliance using GRUB rescue, Linux account repair and SELinux relabeling; launched its standalone configuration wizard.
- Investigated Caldera dependency incompatibilities and HTTP service errors using isolated Python environments, process inspection, socket checks and local HTTP testing.

These bullets intentionally do **not** say that an adversary simulation, fully operational IDS, or completed security incident investigation has occurred.
