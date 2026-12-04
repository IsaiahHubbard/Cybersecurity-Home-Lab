> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# 04 — Security Onion 2.4.211 standalone configuration

After recovering local login and launching the ISO setup program, I reached the blue text-mode Security Onion Setup Wizard. These settings came from the screenshots of the actual VM (not copied blindly from the reference design stage).

## Recorded configuration

| Setting | Value shown in screenshot |
|---|---|
| Security Onion version | **2.4.211** |
| Node type | **STANDALONE** |
| Hostname | `securityonion` |
| Network assignment | `STATIC` |
| Management interface | `ens18` |
| Management address | **`10.10.1.56/24`** |
| Default gateway | **`10.10.1.254`** |
| DNS | **`10.10.1.254`, `8.8.8.8`, `8.8.4.4`** |
| DNS domain | `securityonion.local` |
| Proxy | N/A |
| Allowed IP or subnet | **`10.10.1.0/24`** |
| Web user | Defined in wizard; email redacted in public evidence |
| SOC telemetry | `disabled` |

The chosen gateway is consistent with the pfSense lab gateway used in the earlier stages. The allowlist permits access from the entire `10.10.1.0/24` segment, rather than restricting access to a single management workstation. This is reasonable to document as a **lab choice**, not as a security recommendation for production.

## Wizard screens

**Static address:**

![Management address](../screenshots/caldera-and-security-onion-01-management-ip.png)

**Default gateway:**

![Gateway](../screenshots/caldera-and-security-onion-02-gateway.png)

**Allowed management subnet:**

![Allowed network](../screenshots/caldera-and-security-onion-03-allowed-network.png)

**Last visible step — review and confirmation prompt:**

![Summary page](../screenshots/caldera-and-security-onion-04-review-settings.png)

The last observed screen asks: *Would you like to proceed?* **A screenshot of the configuration screen is not evidence of a successful finished deployment.** The user's next work should verify that setup completed, then check access to the SOC interface and sensor data.

## Still required before calling this a SOC lab

- Complete and confirm standalone setup, observe final success state, and record service status.
- Reach the SOC web page using an authorized lab workstation and log in successfully.
- Verify that the management address is not duplicated by any other VM.
- Identify a separate capture interface or a properly configured mirror/TAP feeding the traffic of interest (if network monitoring is the goal).
- Confirm Suricata/Zeek events and at least one controlled, authorized test event appear in the monitoring interface.
- Reassess admin exposure and use narrower allowlists if the lab expands.

**Do not describe Security Onion as fully functional or claim validated alerts until these tests are performed.**
