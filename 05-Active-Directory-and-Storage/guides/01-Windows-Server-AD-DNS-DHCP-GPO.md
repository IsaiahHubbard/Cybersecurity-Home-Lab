> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# Windows Server Domain Controller, DHCP, and Group Policy Lab

**Cybersecurity Home Lab — screenshot documentation**

Environment: **Proxmox VE**, virtual machine **209 (prod-dc)**, Windows Server, and a lab domain shown as `isaiah.local`.

This folder archives **17 screenshots supplied by the lab owner**, organized into a GitHub-ready record. Captions describe what is visible, not claims that every wizard was completed or tested. Screenshot filenames and originals are indexed in [`SCREENSHOT_INDEX.md`](../SCREENSHOTS.md).

## Objective

Build a Windows Server domain-controller environment for a private cybersecurity lab, configure network addressing and Windows Firewall, prepare Active Directory accounts and security groups, configure DHCP, create an SMB share, and map that share with Group Policy for targeted users.

## Evidence and configuration walkthrough

### 1. Network addressing and Windows Firewall

**Initial address (DHCP):** the first `ipconfig /all` capture records `10.10.20.50/24` with a gateway and DNS server at `10.10.20.254`. The server later shows a **manual IPv4 settings dialog** set to `10.10.20.10/24`, with the same gateway and primary DNS, and Google DNS (`8.8.8.8`) as the alternate.

![Initial Windows Server IP configuration](../screenshots/windows-server-active-directory-01-ipconfig-dhcp-initial-state.webp)

An inbound Windows Defender Firewall rule named `allow ICMP` is visibly enabled. Testing ping from another VM is a separate verification step.

![Windows Firewall inbound ICMP rule](../screenshots/windows-server-active-directory-02-windows-firewall-icmp-rule.webp)

![Manual IPv4 settings](../screenshots/windows-server-active-directory-03-static-ip-configuration.webp)

**Important:** the screenshots capture both an *earlier DHCP address* and a *later static-address dialog*. Verify the actual applied address with `ipconfig /all` and ensure the static address is reserved or excluded from the DHCP pool. For an Active Directory domain controller, verify that its DNS client settings point to the intended AD-integrated DNS service.

### 2. Windows Server roles

The Add Roles and Features Wizard shows the following roles checked: **Active Directory Domain Services (AD DS)**, **DHCP Server**, and **DNS Server** for `prod-dc`.

![Server roles selection](../screenshots/windows-server-active-directory-04-server-roles-selection.webp)

The screenshot proves selection in the wizard, not completion of installation, domain-controller promotion, or DHCP authorization.

### 3. Active Directory accounts and groups

In the `isaiah.local` domain, the screenshots show a new **global security group** named `SharedFolder_Access` and a user creation dialog with logon `isaiahhubbard@isaiah.local`.

![Global security group](../screenshots/windows-server-active-directory-05-shared-folder-access-group.webp)

![Active Directory user](../screenshots/windows-server-active-directory-06-domain-user-creation.webp)

A group-selection dialog also contains `Domain Admins`. This is a privileged built-in group; the screenshot does not prove the account was granted membership. Assign Domain Admin membership only if this account is intentionally used for domain administration, and use separate standard accounts for routine work.

![Domain Admins selection](../screenshots/windows-server-active-directory-07-domain-admins-membership-selection.webp)

### 4. DHCP scope

The DHCP New Scope Wizard shows an address range of **10.10.20.100–10.10.20.120**, with subnet mask **255.255.255.0**. The router field contains **10.10.20.254**.

![DHCP scope range](../screenshots/windows-server-active-directory-08-dhcp-scope-address-range.webp)

![DHCP scope gateway](../screenshots/windows-server-active-directory-09-dhcp-router-gateway.webp)

The mask is displayed as `/24` while the wizard's **Length** field appears inconsistent. Also, the router is typed into the field but the selected-router list is empty in the screenshot. Confirm the final scope settings, click **Add** for the router, and activate/authorize the scope where applicable.

### 5. File share and Group Policy drive mapping

A folder named **`C:\SHARED`** is shown on the Windows Server. The Group Policy Management console shows creation of a GPO named **`MapNetworkDrive`**.

![Shared folder](../screenshots/windows-server-active-directory-10-shared-folder-directory.webp)

![GPO creation](../screenshots/windows-server-active-directory-11-map-network-drive-gpo.webp)

In the Group Policy Preferences Drive Maps item, **Update** is selected, the drive letter is **G:**, and the **Location** field is set to `C:\SHARED`.

![Drive Maps configuration](../screenshots/windows-server-active-directory-12-drive-map-preferences.webp)

**Configuration checkpoint:** GPO drive mappings on client computers need a shared UNC path such as `\\prod-dc\SHARED` or `\\prod-dc.isaiah.local\SHARED`, *if that share name has actually been created*. `C:\SHARED` is a local path and will not map as a network drive for clients. Verify both share permissions and NTFS permissions.

The Common tab shows **Run in logged-on user's security context** and **Item-level targeting** selected. Another screenshot shows selecting `SharedFolder_Access` as the targeted group, and the final screenshot shows `SharedFolder_Access` entered in a user membership dialog.

![Drive Maps Common settings](../screenshots/windows-server-active-directory-13-drive-map-common-targeting.webp)

![GPO target group](../screenshots/windows-server-active-directory-14-drive-map-target-group.webp)

![User membership group selection](../screenshots/windows-server-active-directory-15-user-group-membership-selection.webp)

These screenshots document configuration attempts. The later Windows 10 screenshot below **does confirm that G: was visible and mapped** on the client, but it does not by itself prove the mapping came from the GPO (instead of a manual mapping). Verify the policy source, OU link, and group membership.

## 6. Client result — G: drive now visible (December 3, 2026)

Early in the client test, File Explorer displayed drives C:, D:, and E: only; the mapped G: drive was missing.

![Windows 10 before G: appeared](../screenshots/windows-server-active-directory-16-windows10-before-gdrive.webp)

The later client screenshot shows **Network locations (1)** and **SHARED (\\prod-dc) (G:)**, with 50.3 GB free of 63.3 GB. This is successful evidence that the client can display a mapped drive connected to `prod-dc`.

![Windows 10 with shared G: network drive visible](../screenshots/windows-server-active-directory-17-windows10-mapped-gdrive-success.webp)

**Evidence limit:** The visual result alone does not prove that Group Policy created the drive map. It could also have been mapped manually. Confirm with `gpresult /r` and the mapping preference. File creation/reading by a non-admin standard domain user was not separately demonstrated.

## Current status

**The mapped G: network drive is visibly present on the Windows 10 client.** Screenshots also capture the setup dialogs for AD DS, DNS, DHCP, Active Directory accounts/groups and Group Policy, but the final status of several settings still needs confirmation. See [`VALIDATION-CHECKLIST.md`](03-Windows-Validation.md).

## Security and sharing note

Screenshots contain **internal IP addresses**, the **domain name**, **usernames**, and lab configuration details. Review/redact those details before uploading to a public GitHub repository. Do not publish passwords, tokens, AD secrets, or private keys.

## Lab skills demonstrated

- Proxmox virtual machine administration and Windows Server networking
- AD DS, DNS, DHCP role configuration
- Active Directory users and global security groups
- Windows Defender Firewall inbound rules
- Group Policy Preferences, item-level targeting, and network drive mapping
- Evidence collection, configuration review, and troubleshooting documentation
