# Hybrid VPN — configuration reference gallery

> **Reference configurations only.** These 23 screenshots were supplied to illustrate a complete hybrid VPN setup. They are **not screenshots of the paid VPN resources deployed in my Azure account**. The three screenshots from my own Azure account appear in the [main Azure section](README.md).

The images are grouped by task. They are included to explain the planned configuration and what successful validation would look like. Credentials, hostnames and IPs in these examples are not instructions to copy verbatim.

## VPN gateway and public IP settings

### 01. Azure VPN Gateway configuration: VpnGw1 SKU, Generation1, lab-vnet-01 and GatewaySubnet

![Azure VPN Gateway configuration: VpnGw1 SKU, Generation1, lab-vnet-01 and GatewaySubnet](reference-screenshots/01-azure-vpn-gateway-configuration-vpngw1-sku-generation1-lab-vnet-.webp)

### 02. Azure VPN Gateway public IP configuration: active-active, two Standard static public IP resources

![Azure VPN Gateway public IP configuration: active-active, two Standard static public IP resources](reference-screenshots/02-azure-vpn-gateway-public-ip-configuration-active-active-two-stan.webp)

## Home network edge and dynamic DNS

### 03. Router example port forwarding: UDP 500 toward pfSense WAN IP

![Router example port forwarding: UDP 500 toward pfSense WAN IP](reference-screenshots/03-tutorial-router-port-forwarding-udp-500-toward-pfsense-wan-ip.webp)

### 04. Router example port forwarding: UDP 4500 toward pfSense WAN IP

![Router example port forwarding: UDP 4500 toward pfSense WAN IP](reference-screenshots/04-tutorial-router-port-forwarding-udp-4500-toward-pfsense-wan-ip.webp)

### 05. pfSense Dynamic DNS clients status screen

![pfSense Dynamic DNS clients status screen](reference-screenshots/05-pfsense-dynamic-dns-clients-status-screen.webp)

### 06. Duck DNS website reference

![Duck DNS website reference](reference-screenshots/06-duck-dns-website-reference.webp)

## Azure local gateway and VPN connection

### 07. Azure local network gateway address space entries for home-lab VLANs

![Azure local network gateway address space entries for home-lab VLANs](reference-screenshots/07-azure-local-network-gateway-address-space-entries-for-home-lab-v.webp)

### 08. Azure site-to-site IPsec connection basics, vpn-to-homelab

![Azure site-to-site IPsec connection basics, vpn-to-homelab](reference-screenshots/08-azure-site-to-site-ipsec-connection-basics-vpn-to-homelab.webp)

### 09. Azure VPN connection settings: gateways, IKEv2 and masked PSK

![Azure VPN connection settings: gateways, IKEv2 and masked PSK](reference-screenshots/09-azure-vpn-connection-settings-gateways-ikev2-and-masked-psk.webp)

### 10. Azure custom IPsec IKE phase 1 and phase 2 proposal parameters

![Azure custom IPsec IKE phase 1 and phase 2 proposal parameters](reference-screenshots/10-azure-custom-ipsec-ike-phase-1-and-phase-2-proposal-parameters.webp)

## pfSense IPsec configuration

### 11. pfSense IPsec phase 1 encryption proposal configuration

![pfSense IPsec phase 1 encryption proposal configuration](reference-screenshots/11-pfsense-ipsec-phase-1-encryption-proposal-configuration.webp)

### 12. pfSense Phase 1 remote gateway, mutual PSK and identifier settings

![pfSense Phase 1 remote gateway, mutual PSK and identifier settings](reference-screenshots/12-pfsense-phase-1-remote-gateway-mutual-psk-and-identifier-setting.webp)

### 13. pfSense IPsec tunnels phase 1 and Add P2 before second phase

![pfSense IPsec tunnels phase 1 and Add P2 before second phase](reference-screenshots/13-pfsense-ipsec-tunnels-phase-1-and-add-p2-before-second-phase.webp)

### 14. pfSense IPsec Phase 2 network, tunnel mode and local subnet form

![pfSense IPsec Phase 2 network, tunnel mode and local subnet form](reference-screenshots/14-pfsense-ipsec-phase-2-network-tunnel-mode-and-local-subnet-form.webp)

### 15. pfSense Phase 2 encryption and hash algorithm selections

![pfSense Phase 2 encryption and hash algorithm selections](reference-screenshots/15-pfsense-phase-2-encryption-and-hash-algorithm-selections.webp)

### 16. pfSense finished IPsec Phase 1 and Phase 2 tunnel table with local and remote subnets

![pfSense finished IPsec Phase 1 and Phase 2 tunnel table with local and remote subnets](reference-screenshots/16-pfsense-finished-ipsec-phase-1-and-phase-2-tunnel-table-with-loc.webp)

### 17. pfSense IPsec firewall rules page and Apply Changes banner

![pfSense IPsec firewall rules page and Apply Changes banner](reference-screenshots/17-pfsense-ipsec-firewall-rules-page-and-apply-changes-banner.webp)

## Connection status examples

### 18. pfSense IPsec status details with Phase 2 installed and traffic counters

![pfSense IPsec status details with Phase 2 installed and traffic counters](reference-screenshots/18-pfsense-ipsec-status-details-with-phase-2-installed-and-traffic-.webp)

### 19. pfSense IKEv2 Phase 1 status established

![pfSense IKEv2 Phase 1 status established](reference-screenshots/19-pfsense-ikev2-phase-1-status-established.webp)

### 20. Azure site-to-site VPN connection shows Connected in reference setup

![Azure site-to-site VPN connection shows Connected in reference setup](reference-screenshots/20-azure-site-to-site-vpn-connection-shows-connected-in-tutorial.webp)

## Windows Server and Azure resource examples

### 21. Azure Windows Server virtual machine deployment complete (reference)

![Azure Windows Server virtual machine deployment complete (reference)](reference-screenshots/21-azure-windows-server-virtual-machine-deployment-complete-tutoria.webp)

### 22. Windows Remote Desktop Connection pointed at Azure VM private IP 10.30.1.4 (reference)

![Windows Remote Desktop Connection pointed at Azure VM private IP 10.30.1.4 (reference)](reference-screenshots/22-windows-remote-desktop-connection-pointed-at-azure-vm-private-ip.webp)

### 23. Azure VPN gateway, two public IP resources and site-to-site connection resource list (reference)

![Azure VPN gateway, two public IP resources and site-to-site connection resource list (reference)](reference-screenshots/23-azure-vpn-gateway-two-public-ip-resources-and-site-to-site-conne.webp)

## Evidence boundary

The reference images show examples of an Azure VPN gateway, IPsec negotiation and a connected tunnel. They do **not** establish that this lab deployed or tested a live VPN connection. The actual Azure work verified here is the virtual network and subnet configuration.

For attribution and usage notes, see [image credits](IMAGE-CREDITS.md).
