> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# this stage — Portainer, TheHive and Cortex deployment and troubleshooting

**Evidence date:** December 4, 2026  
**Status:** Portainer reachable; TheHive HTTP 200 and organization page shown; Cortex HTTPS interface and admin/login forms shown; final Cortex login **not verified**.

## Work done

1. **Restored Portainer access.** VM 203 `prod-docker` was powered up; `sudo docker ps -a` showed an existing `portainer` container, not a missing service. Ubuntu had `10.10.30.50/24` on VLAN 30. Running Docker commands on `root@pve` gave `sudo: command not found` because that was the hypervisor shell, not Ubuntu.
2. **Connected from physical Windows.** Direct `10.10.30.50:9443` failed from Windows (`192.168.1.73`, default route outside lab). Working Windows local forward: `ssh -N -L 19443:10.10.30.50:9443 root@192.168.10.10`. `curl.exe -kI https://127.0.0.1:19443` returned HTTP 200.
3. **Deployed TheHive stack** with Cassandra, Elasticsearch and TheHive in Portainer. Containers initially showed `Created` and then started. TheHive at port 9000 initially reset requests. Its logs showed `/data/files` not writable by UID:GID 1000:1000. Permissions were corrected in its volume; later GET `/` and `/api/v1/status/public` returned HTTP 200. TheHive login and organization/admin users screens were captured.
4. **Verified service addresses.** Portainer was shown on `https://10.10.30.50:9443` and TheHive on `10.10.30.50:9000`; both matched this VM. `10.10.1.210` was merely an unverified suggested address and **was not** the actual application address. The second VM network adapter `ens19` was added, but no configured IP for `ens19` was proved. Do not represent TheHive as moved to VLAN 1.
5. **Downloaded official Cortex Docker profile.** `git clone https://github.com/StrangeBeeCorp/docker.git cortex-official`; changed to `~/cortex-official/prod1-cortex`; initialized using `bash ./scripts/init.sh` to generate local configuration and self-signed certificate. This profile defines separate Elasticsearch, Cortex and Nginx services.
6. **Fixed Docker permission and startup sequencing.** `docker compose up -d` without `sudo` failed against `/var/run/docker.sock`. With `sudo`, the first run reported Elasticsearch not yet healthy. Once Elasticsearch turned healthy, retrying started Cortex and Nginx. Logs showed Cortex listening on internal port 9001 and Nginx active.
7. **Verified reverse proxy.** Cortex is served through host-published **HTTPS port 443** (`https://10.10.30.50/`), not host port 9001. Windows forwarding `ssh -N -L 19444:10.10.30.50:443 root@192.168.10.10` returned HTTP **303** to `/index.html`.
8. **Initial web setup.** Cortex first displayed `Cortex needs to update its database`, then the administrator creation form, then a login form with `ihadmin` entered. Firefox DevTools showed repeated `POST /api/user` and `POST /api/login` requests with **Blocked** in the transfer column. **No final authenticated Cortex dashboard screenshot** is in the evidence; do not claim sign-in succeeded.

## Address and port table

| Component | Service endpoint | Notes |
|---|---|---|
| Ubuntu Docker host | `10.10.30.50/24` on `ens18` | VM 203, Proxmox NIC tagged VLAN 30 |
| Portainer | `https://10.10.30.50:9443` | Windows tunnel: `https://127.0.0.1:19443` |
| TheHive | `http://10.10.30.50:9000` | Windows tunnel: `http://127.0.0.1:19000` |
| Cortex Nginx | `https://10.10.30.50:443` | Windows tunnel: `https://127.0.0.1:19444` |
| Cortex app | Internal Docker TCP 9001 | **Not** directly published on the host in observed official Compose profile |

## Screenshot-based evidence

![TheHive success HTTP status](../screenshots/evidence-20261204-122209.webp)
![Docker VM uses VLAN 30, Cortex yet to be deployed](../screenshots/evidence-20261204-125905.webp)
![Cortex official compose files](../screenshots/evidence-20261204-130332.webp)
![Cortex initialization success](../screenshots/evidence-20261204-130906.webp)
![Cortex Docker socket permission issue](../screenshots/evidence-20261204-131131.webp)
![Cortex Elasticsearch healthy](../screenshots/evidence-20261204-133136.webp)
![Cortex internal 9001 log and Nginx startup](../screenshots/evidence-20261204-133617.webp)
![Cortex database update prompt](../screenshots/evidence-20261204-134122.webp)
![Cortex initial administrator form](../screenshots/evidence-20261204-134514.webp)
![Cortex administrator login page](../screenshots/evidence-20261204-134931.webp)
![Firefox login POSTs blocked](../screenshots/evidence-20261204-135126.webp)

## Commands verified

```bash
# On Ubuntu VM 203 (never at root@pve)
sudo docker ps -a
sudo docker stats --no-stream
curl -i --max-time 15 http://127.0.0.1:9000/
curl -i --max-time 15 http://127.0.0.1:9000/api/v1/status/public
cd ~/cortex-official/prod1-cortex
sudo docker compose ps -a
sudo docker compose logs --tail 40 cortex nginx
curl -k -I --max-time 15 https://127.0.0.1:443/
```

For earlier command history see [COMMAND-REFERENCE.md](../../docs/COMMAND-REFERENCE.md). For the captured application and troubleshooting images, see the [screenshots gallery](../SCREENSHOTS.md).

## Open checks

- Verify that Cortex completed its database update and administrator creation correctly.
- Diagnose Firefox's blocked login XHR requests (DevTools request blocking, extensions, HTTPS/cert and/or server logs) **without exposing passwords, request bodies or session cookies**.
- Capture a real logged-in Cortex screenshot and test organization/analyzers before claiming TheHive-Cortex integration.
- Recheck guest memory while Cortex and both Elasticsearch instances run simultaneously.
- Confirm application persistence after a clean restart.

## Security reminder

The earlier evidence archive excluded a screenshot containing a session cookie. Do **not** publish `.env`, private keys or HTTP authentication/session headers. This section is curated but still requires review of internal IPs and usernames before making the GitHub repository public.
