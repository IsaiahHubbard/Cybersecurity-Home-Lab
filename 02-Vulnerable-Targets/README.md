# 02 / Vulnerable training targets

> **Focus:** Deployed intentionally vulnerable virtual machines and web applications for controlled security practice.

## Goal

Build isolated targets for network testing, web security training, and later monitoring exercises.

## What I did

1. Imported Metasploitable2 into Proxmox VM 204 and resolved disk import/storage issues.
2. Configured Metasploitable2 on VLAN 10 at `10.10.10.50` and tested its gateway `10.10.10.254`.
3. Deployed bWAPP, DVWA, WebGoat, and test Nginx containers using Docker and Portainer.
4. Inspected container networks and IP assignments on VLAN 30.
5. Investigated WebGoat’s unhealthy state and identified a missing `curl` executable in its health check.

## How I built it

### 1. Virtual machine import

Prepared the Metasploitable2 virtual disk, corrected the storage/content-type problem, then verified the guest booted and received a usable IPv4 address.

### 2. Container services

Used Docker and Portainer to create and inspect intentionally vulnerable training applications.

### 3. Application checks

Opened available test login pages and reviewed Portainer container states.

### 4. Health-check debugging

Checked WebGoat startup logs and the configured health test, supplied the HTTP client used by the health check, and observed a healthy state during testing.

## Results checked

- Metasploitable2 was seen at `10.10.10.50/24`.
- bWAPP and WebGoat web pages were captured; a DVWA page was captured on the Metasploitable2 address.
- WebGoat’s health check changed to healthy during the recorded session.

## Limits and follow-up checks

- The DVWA login image from `10.10.10.50` does not verify the separate Docker DVWA service at `10.10.30.130`.
- A vulnerable host was able to reach the internet during testing; outbound restrictions still need work.

## Selected screenshots

**Proxmox Vm Hardware**

![Proxmox Vm Hardware](screenshots/vulnerable-lab-environment-03-proxmox-vm-hardware.png)

**Portainer Containers Healthy**

![Portainer Containers Healthy](screenshots/vulnerable-lab-environment-02-portainer-containers-healthy.png)

**Bwapp Login**

![Bwapp Login](screenshots/vulnerable-lab-environment-06-bwapp-login.png)

[Browse all 26 screenshots](SCREENSHOTS.md).

## Detailed technical walkthroughs

- [Metasploitable2](guides/01-Metasploitable2.md)
- [Web Applications](guides/02-Web-Applications.md)
- [WebGoat Healthcheck](guides/03-WebGoat-Healthcheck.md)
- [Networking and Subnetting](guides/04-Networking-and-Subnetting.md)
- [Security Review](guides/05-Security-Review.md)

## Related documentation

- [Network and VM inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](../docs/COMMAND-REFERENCE.md)
- [Troubleshooting record](../docs/TROUBLESHOOTING.md)
- [Validation and remaining checks](../docs/VALIDATION.md)
