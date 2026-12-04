# 07 / Azure virtual network and hybrid VPN design

> **Focus:** Built an Azure VNet and two subnets, then developed an Azure-to-pfSense hybrid networking plan using IPsec configuration references. The paid gateway and cloud VM portion was **not deployed**.

## Goal

Prepare a cloud network that could connect to my existing pfSense and Proxmox lab without overlapping IP addresses. Study the routing, gateway, firewall and VPN requirements before creating billable resources.

## What I configured

1. Created **`lab-vnet-01`** in Microsoft Azure.
2. Assigned the VNet address space **`10.30.0.0/16`**.
3. Created the **`default`** subnet at **`10.30.1.0/24`**.
4. Created **`GatewaySubnet`** at **`10.30.0.0/24`** and verified that both subnets appeared on the Azure Subnets page.
5. Reviewed the design needed to connect the `10.10.x.x` lab networks with `10.30.0.0/16` using a site-to-site VPN.

## Azure network layout

```text
Existing Proxmox / pfSense lab        Proposed Azure extension
--------------------------------      --------------------------------
10.10.1.0/24   security tools          lab-vnet-01: 10.30.0.0/16
10.10.10.0/24  target network          default:      10.30.1.0/24
10.10.20.0/24  Windows network         GatewaySubnet: 10.30.0.0/24
10.10.30.0/24  Ubuntu / Docker
                |
                |  Proposed site-to-site IPsec connection
                + - - - - - - - - - - > Azure VPN Gateway (not deployed)
```

## My Azure configuration screenshots

These are screenshots of my Azure Portal work. They confirm the VNet and subnet settings; they do not show a deployed VPN gateway.

### 1. Virtual network and address space

I set the virtual network address space to `10.30.0.0/16` and reviewed the subnet setup.

![Azure VNet address space](screenshots/azure-azure-vnet-address-space.png)

### 2. Initial subnet

I created and verified the `default` subnet at `10.30.1.0/24`.

![Default subnet](screenshots/azure-default-subnet-confirmed.png)

### 3. Gateway subnet added

I added `GatewaySubnet` at `10.30.0.0/24` and confirmed both subnets appeared in the network's subnet list.

![Default and gateway subnets](screenshots/azure-gateway-subnet-confirmed.png)

## Hybrid VPN configuration study

After building the VNet, I reviewed the major steps needed for cloud-to-home-lab connectivity. The reference material illustrates:

| Stage | Configuration covered | My lab status |
|---|---|---|
| Azure network and subnets | VNet, default subnet, `GatewaySubnet` | **Configured and verified** |
| VPN gateway | VPN SKU, public IPs, active-active option | **Reference configuration only** |
| Dynamic DNS and router | DDNS health; UDP 500/4500 forwarding | **Reference configuration only** |
| Azure gateway connection | Local prefixes, IKEv2, preshared key, VPN policy | **Reference configuration only** |
| pfSense IPsec | IKE Phase 1, IPsec Phase 2, firewall rule | **Reference configuration only** |
| Validation | Installed security associations, connected tunnel, RDP to cloud VM | **Reference configuration only** |

[View all 23 additional configuration reference screenshots](REFERENCE-GALLERY.md). These examples are clearly separated from my three Azure Portal captures and are not claimed as my deployed resources.

[Read the proposed VPN settings and test checklist](VPN-DESIGN-AND-CHECKS.md).

## Troubleshooting and lessons

- At first, only the `default` subnet appeared. I used the **Subnets** panel to create `GatewaySubnet`, then checked that both entries were present.
- `GatewaySubnet` reserves address space for a future gateway; creating it **does not** create a billable VPN Gateway or working tunnel.
- My local `10.10.0.0/16` environment and Azure `10.30.0.0/16` address space are distinct, which avoids a basic routing conflict.
- A VPN requires matching encryption settings, route/traffic selectors, permitted firewall traffic and real deployment validation.

## Verified result and limitations

**Verified:** `lab-vnet-01`, the VNet address space, the `default` subnet and `GatewaySubnet` visible in Azure.

**Not claimed:** a deployed Azure VPN gateway, site-to-site VPN tunnel, working DDNS, forwarded WAN ports, Azure Windows Server VM or RDP session. These later stages were reviewed using external configuration images because a paid deployment was outside this lab's budget.

## Related project notes

- [Network inventory](../docs/NETWORK-AND-VM-INVENTORY.md)
- [Project validation](../docs/VALIDATION.md)
- [Reference capture index](REFERENCE-GALLERY.md)
- [Image credits and publishing note](IMAGE-CREDITS.md)
