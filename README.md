# Ultimate Cybersecurity Home Lab

**Virtualization · Network Security · System Administration · Security Operations**  
**Build and troubleshooting record | November–December 2026**

I built and troubleshot a multi-system cybersecurity lab using **VMware Workstation Pro, Proxmox VE, pfSense, Linux, Windows Server, Docker and security analysis tools**. This repository documents how I configured the environment, recovered failed services and checked results. It includes screenshots, commands, technical notes and a record of items that still need validation.

## Project highlights

- Created a nested virtual environment with pfSense routing and separate LAN/VLAN networks.
- Deployed Linux endpoints, Windows domain services, intentionally vulnerable training applications and security tools.
- Configured Wazuh endpoint monitoring and prepared Nessus for vulnerability scanning.
- Worked through installation and recovery of Caldera, Security Onion, TheHive and Cortex.
- Recovered full Proxmox storage: expanded the thin pool to **~853 GiB** and root filesystem to **~325 GB**.
- Created an Azure virtual network with a default subnet and dedicated `GatewaySubnet`; designed a possible cloud VPN extension without deploying paid VPN resources.

## Lab architecture

```mermaid
flowchart TB
    Host[Windows workstation] --> VMware[VMware Workstation Pro]
    VMware --> PVE[Proxmox VE]
    PVE --> FW[pfSense firewall]
    PVE --> Kali[Kali and security systems]
    PVE --> AD[Windows Server and client]
    PVE --> Docker[Ubuntu Docker host]
    PVE --> Targets[Metasploitable2]
    FW --- LAN[Lab LAN 10.10.1.0/24]
    FW --- V10[VLAN 10 10.10.10.0/24]
    FW --- V20[VLAN 20 10.10.20.0/24]
    FW --- V30[VLAN 30 10.10.30.0/24]
    Docker --> Portainer[Portainer]
    Docker --> Hive[TheHive]
    Docker --> Cortex[Cortex]
    Docker --> Apps[Vulnerable web apps]
    Azure[Azure VNet 10.30.0.0/16] -. Design only: VPN not deployed .- FW
```

*This is a logical lab diagram. Network segmentation, full event collection and some cross-product integrations still require additional validation.*

## Build documentation

| Area | What I worked on | Evidence |
|---|---|---|
| [Platform and networking](01-Platform-and-Networking/README.md) | Proxmox, pfSense VLANs, Kali, Ubuntu and Portainer | [19 screenshots](01-Platform-and-Networking/SCREENSHOTS.md) |
| [Vulnerable targets](02-Vulnerable-Targets/README.md) | Metasploitable2, DVWA, bWAPP, WebGoat | [26 screenshots](02-Vulnerable-Targets/SCREENSHOTS.md) |
| [Security monitoring](03-SIEM-and-Vulnerability-Scanning/README.md) | Wazuh agents, firewall telemetry and Nessus recovery | [37 screenshots](03-SIEM-and-Vulnerability-Scanning/SCREENSHOTS.md) |
| [Emulation and detection](04-Caldera-and-Security-Onion/README.md) | Caldera startup and Security Onion setup/recovery | [39 screenshots](04-Caldera-and-Security-Onion/SCREENSHOTS.md) |
| [Windows and storage](05-Active-Directory-and-Storage/README.md) | AD DS, DNS, DHCP, GPO, shared drive and Proxmox recovery | [33 screenshots](05-Active-Directory-and-Storage/SCREENSHOTS.md) |
| [Incident response](06-TheHive-and-Cortex/README.md) | TheHive, Cassandra, Cortex, Elasticsearch and Nginx | [57 screenshots](06-TheHive-and-Cortex/SCREENSHOTS.md) |
| [Azure network design](07-Azure-Network-Design/README.md) | Azure VNet and subnets; proposed site-to-site VPN | [26 screenshots](07-Azure-Network-Design/REFERENCE-GALLERY.md) |

**How to read this project:** Start with a section's short README. Use its **Detailed technical walkthroughs** for the longer command-by-command record. Screenshot galleries keep setup and recovery evidence in context. The Azure section separates real VNet/subnet screenshots from third-party configuration examples.

## Confirmed results

| System | Evidence checked | Boundary |
|---|---|---|
| Proxmox storage | `pve/data` reached ~852.94 GiB, 23.79% used; `/` reached ~325 GB at 36% use | Spare-disk ISO migration was interrupted |
| Portainer | Dashboard and HTTP 200 through SSH forwarding | Direct Windows-to-VLAN routing was not working |
| Wazuh | Kali and Ubuntu endpoint agents visible | pfSense agent end state needs confirmation |
| Nessus | Interface reached new scan page | No finished scan report shown |
| Windows Server | AD/GPO configuration, a Windows 10 mapped `G:` share | Drive-map policy attribution needs `gpresult` |
| TheHive | HTTP 200 on homepage and public status endpoint; organization admin page | No completed Wazuh-to-TheHive feed validated |
| Cortex | Nginx HTTP 303; initial admin and login screens appeared | Final successful sign-in not evidenced |
| Azure | VNet `lab-vnet-01`, `default` and `GatewaySubnet` created | Paid gateway, tunnel and cloud VM not deployed |

## More technical records

- [Network and VM inventory](docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](docs/COMMAND-REFERENCE.md)
- [Troubleshooting history](docs/TROUBLESHOOTING.md)
- [Verification and remaining checks](docs/VALIDATION.md)
- [Project timeline](docs/PROJECT-TIMELINE.md)
- [Resume-ready project description](docs/RESUME-SUMMARY.md)
- [How to consolidate older folders](docs/REPOSITORY-CLEANUP.md)

## Scope and safe use

This is a personal, authorized test lab. Deliberately vulnerable systems should stay isolated from untrusted networks. Configuration screenshots are evidence of particular steps, not proof that every service or pipeline works end to end. Never commit passwords, preshared keys, `.env` files, access tokens, authentication cookies, or unreviewed raw screenshots. The Azure reference gallery includes externally supplied illustrations and is **not evidence of resources I deployed**.
