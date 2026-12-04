> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# Validation checklist — Windows Server / AD DS / DHCP / GPO

Most screenshots are setup evidence. **G: is now shown in File Explorer on the Windows 10 client**, but policy application and permissions still need separate checks.

- [ ] Confirm VM 209 `prod-dc` is running, and record Windows Server edition/version.
- [ ] Confirm static IPv4 `10.10.20.10/24` is actually applied (`ipconfig /all`).
- [ ] Confirm gateway `10.10.20.254` responds and Windows clients can resolve the domain name using the correct AD DNS server.
- [ ] Confirm AD DS/DNS/DHCP role installations succeeded and the server is promoted to domain controller in `isaiah.local`.
- [ ] Check that the DHCP service is authorized in AD (if the AD-integrated environment requires this).
- [ ] Check final DHCP subnet mask is `/24` and address pool is `10.10.20.100` through `10.10.20.120`.
- [ ] Confirm option 003 Router contains `10.10.20.254` after clicking **Add**.
- [ ] Confirm option 006 DNS points to the correct AD-integrated DNS server, not just an arbitrary router or public resolver.
- [ ] Verify ICMP inbound firewall rule properties and test ping from an authorized test VM.
- [ ] Verify `SharedFolder_Access` group exists with intended members; avoid unnecessary `Domain Admins` membership.
- [ ] Verify `C:\SHARED` is actually shared as `SHARED` over SMB and has appropriate share and NTFS permissions.
- [ ] Update GPO drive mapping Location from `C:\SHARED` to its actual UNC share path (for example `\\prod-dc\SHARED`).
- [ ] Verify GPO `MapNetworkDrive` is linked to the OU containing the intended user(s) and applies to user context.
- [ ] Verify item-level targeting references the correct `SharedFolder_Access` group and that domain replication/membership is current.
- [x] G: appears in Windows 10 File Explorer as `SHARED (\\prod-dc) (G:)` (December 3, 2026 screenshot).
- [ ] Check `gpresult /r` or `gpresult /h` to verify whether `MapNetworkDrive` is the source, rather than manual mapping.
- [ ] Use a standard group member account to create, read, and delete an authorized test file on G:.
- [ ] Capture final screenshots of successful DNS, DHCP leases, group membership, shared-folder access, and GPO mapping for GitHub.

## Troubleshooting notes

1. **DHCP vs. static address:** one screenshot shows `10.10.20.50` obtained via DHCP; a later dialog shows proposed static `10.10.20.10`. Recheck the live address and DHCP exclusions to avoid collisions.
2. **DHCP subnet-mask field:** screenshot shows a mask `255.255.255.0` but an apparently inconsistent Length field; check the persisted scope before assuming `/24` was applied.
3. **Gateway selection:** the router entry is typed but not visibly added to the list. Confirm option 003 in the finished scope.
4. **GPO path:** `C:\SHARED` is not a UNC path and should not be used as the Drive Maps network Location for client PCs.
5. **Privileges:** screenshots show a `Domain Admins` group-selection dialog. Confirm whether any privileged membership was granted and limit it to authorized admin accounts.
6. **Client visibility updated:** The mapped G: drive is now visible in Windows 10, but GPO-based deployment and permissions are not proven by that screenshot.
