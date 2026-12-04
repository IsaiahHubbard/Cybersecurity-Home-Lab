# 06 / Incident-response platforms

> **Focus:** Deployed TheHive with Cassandra and Elasticsearch and installed Cortex using a separate Docker Compose stack.

## Goal

Create incident-case management and analyzer services for future security investigation workflows.

## What I did

1. Restored Portainer access from Windows using SSH port forwarding when direct VLAN routing was unavailable.
2. Deployed TheHive, Cassandra and Elasticsearch on the Ubuntu Docker VM.
3. Fixed TheHive’s `/data/files` write permissions for the application user.
4. Verified TheHive’s home page and status API responded with HTTP 200 and opened its organization/admin interface.
5. Downloaded the Cortex Docker profile, initialized local configuration, fixed Docker socket permissions, and started Cortex with its own Elasticsearch and Nginx.
6. Reached Cortex’s database update, administrator account creation and login pages.

## How I built it

### 1. Portainer access

Checked VM 203 from Proxmox, connected to Ubuntu, verified that Portainer was already running, and used an SSH local tunnel to reach HTTPS 9443 from Windows.

### 2. TheHive setup

Created the TheHive stack, brought up Cassandra and Elasticsearch, repaired the writable `/data/files` volume, and tested the HTTP service.

### 3. Cortex setup

Cloned the Docker setup, ran its initialization script, generated local settings, and started its Compose services with administrative Docker access.

### 4. Cortex proxy access

Cortex listens internally on TCP 9001. Nginx exposes HTTPS on host port 443; a Windows tunnel successfully returned an HTTP 303 redirect.

### 5. Account checks

TheHive organization and administrator interface loaded. Cortex administrator and login forms appeared, but repeated login requests were marked blocked in Firefox developer tools.

## Results checked

- TheHive returned HTTP 200 for `/` and `/api/v1/status/public`.
- Portainer returned HTTP 200 through the local tunnel.
- Cortex Nginx returned HTTP 303 to `/index.html`; admin and login pages appeared.

## Limits and follow-up checks

- A successful authenticated Cortex dashboard was not captured.
- Wazuh-to-TheHive, TheHive-to-Cortex, and analyzer integrations were not verified.
- TheHive remains served from the Docker VM `10.10.30.50` on VLAN 30; it was not moved to a second LAN IP.

## Selected screenshots

**TheHive homepage and public API returned HTTP 200**

![TheHive homepage and public API returned HTTP 200](screenshots/evidence-20261204-122209.webp)

**TheHive organization and administrator account**

![TheHive organization and administrator account](screenshots/evidence-20261204-122443.webp)

**Cortex internal TCP 9001 and Nginx startup logs**

![Cortex internal TCP 9001 and Nginx startup logs](screenshots/evidence-20261204-133617.webp)

**Cortex administrator login page**

![Cortex administrator login page](screenshots/evidence-20261204-134931.webp)

[Browse all 57 screenshots](SCREENSHOTS.md).

## Detailed technical walkthroughs

- [TheHive and Cortex Technical Notes](guides/01-TheHive-and-Cortex-Technical-Notes.md)
- [Cortex Login Troubleshooting](guides/02-Cortex-Login-Troubleshooting.md)

## Related documentation

- [Network and VM inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Command reference](../docs/COMMAND-REFERENCE.md)
- [Troubleshooting record](../docs/TROUBLESHOOTING.md)
- [Validation and remaining checks](../docs/VALIDATION.md)
