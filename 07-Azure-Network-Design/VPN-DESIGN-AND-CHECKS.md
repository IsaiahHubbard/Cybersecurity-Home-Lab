# Proposed hybrid VPN — configuration and validation plan

**Status: architecture study.** The paid Azure VPN gateway, site-to-site connection and cloud Windows Server deployment shown in the external reference captures were not provisioned in my subscription. The following records what I learned and what I would check before any production-like trial.

## 1. Address plan

| Component | Prefix | Evidence |
|---|---|---|
| pfSense lab networks | `10.10.1.0/24`, `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24` | On-premises Proxmox/pfSense configuration |
| Azure `lab-vnet-01` | `10.30.0.0/16` | My Azure Portal screenshots |
| Azure `default` subnet | `10.30.1.0/24` | My Azure Portal screenshots |
| Azure `GatewaySubnet` | `10.30.0.0/24` | My Azure Portal screenshots |

The networks do not overlap. An address pool alone does not establish connectivity between them.

## 2. Example gateway configuration

The reference captures illustrate an Azure VPN gateway associated with `lab-vnet-01`, a VPN SKU, standard public IP addresses and active-active gateway mode. These settings would have to be validated against current Azure availability, billing and gateway requirements before deployment. The example includes two public IP resources because active-active mode is selected.

## 3. Home edge and IPsec negotiation

The example shows UDP **500** (IKE) and **4500** (NAT traversal) forwarded from an edge router to a pfSense WAN address. The screenshot value `10.96.12.217` is an **external example**, not my recorded pfSense WAN IP. Before any live setup I would confirm the real WAN address, NAT and upstream ISP restrictions, then restrict firewall rules to the required peer where possible.

The reference setup uses an IKEv2 site-to-site connection with a preshared key. The key is intentionally never recorded. The example policies show AES-256, SHA-256 and a 2048-bit Diffie–Hellman group 14 in phase 1, and ESP/AES-256/SHA-256 in phase 2. Exact interoperability and cryptographic settings must be agreed on both peers; do not blindly reuse stale examples.

## 4. Intended routing

The sample pfSense Phase 2 entries use `10.10.0.0/16` (local) and `10.30.0.0/16` (remote). Azure's local network gateway examples list the lab VLAN prefixes. A real deployment would require confirming both tunnel selectors and routing for the active VLANs; broad selectors should not replace firewall segmentation. Changes to pfSense IPsec/firewall rules require applying pending settings.

## 5. What a successful test would require

1. Azure's VPN connection state reports **Connected**.
2. pfSense confirms IKE/Phase 1 is **Established** and Phase 2 security associations are **Installed**.
3. Traffic counters increase while authorized test hosts exchange traffic.
4. A test machine can connect over the private route (for example RDP to a cloud VM, if deployed and allowed).
5. A post-test review confirms that unused billable cloud resources were removed.

**Only the first part of the overall cloud work—the VNet and subnets—was verified in my actual Azure Portal.** The connected-state images in the reference gallery show what these later checks could look like; they are not my deployment results.
