> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# Windows 10 client verification — December 3, 2026

The first File Explorer screenshot did not show a network location. Later, Windows 10 File Explorer showed `SHARED (\\prod-dc) (G:)` under **Network locations (1)**.

![Before mapping](../screenshots/windows-server-active-directory-16-windows10-before-gdrive.webp)

![Mapped G: visible](../screenshots/windows-server-active-directory-17-windows10-mapped-gdrive-success.webp)

This is proof of a visible mapped share, but not enough to attribute the result specifically to the `MapNetworkDrive` GPO. Verify the application with `gpresult /r` or an HTML report, and verify an ordinary authorized user can read and write the share.
