> **Detailed implementation notes.** This page preserves setup and troubleshooting details from the lab record. For the concise project summary, see the [section overview](../README.md).

# 03 — Security Onion ISO installation and console login recovery

## Goal

Deploy Security Onion in **Proxmox VM 208** for a network security monitoring/SOC lab. The VM booted **Oracle Linux Server 9.7** with Security Onion setup files present, but the intended local user (`isaiah`) initially could not log in. The installed Security Onion setup wizard later identified version **2.4.211**.

## Boot and user-account investigation

The console displayed `Login incorrect` despite attempts with the intended username. GRUB was edited from the Oracle Linux boot menu. In the first rescue session, the kernel command line was temporarily modified to add:

```text
rd.break
```

The user entered the dracut emergency shell at `switch_root:/#`, remounted the installed root filesystem writable, and entered a chroot:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
id isaiah
```

`id` returned `no such user`. From inside the **chroot**, the missing account was created with administrator group membership:

```bash
useradd -m -G wheel -s /bin/bash isaiah
passwd isaiah
id isaiah
```

The password was set interactively (never recorded in this documentation). The `id` check then showed the account existed.

![Chroot account creation](../screenshots/caldera-and-security-onion-13-create-user.png)

**Recovery caution:** Creating a new privileged user was a recovery step within an owned VM. It is not equivalent to validating the original installer-created user or securing the appliance for production use.

## SELinux was blocking login

After reboot, the account still could not log in. The console showed SELinux AVC denials involving `login`, `/etc/passwd` and `/etc/shadow`, consistent with incorrect security labels following recovery changes. The VM was booted into the emergency shell again, and `/sysroot` remounted writable:

```bash
mount -o remount,rw /sysroot
```

The minimal emergency environment did not have a `touch` program. The equivalent shell redirection was used to create the SELinux relabel marker:

```bash
: > /sysroot/.autorelabel
exit
```

This requested an SELinux relabel on the next normal boot; subsequent screenshots show a successful `isaiah` login with `sudo`, providing evidence that the login problem was resolved.

![SELinux denied login](../screenshots/caldera-and-security-onion-14-selinux-denials.png)

![Autorelabel marker created](../screenshots/caldera-and-security-onion-19-autorelabel-file.png)

## Finding and starting the setup executable

The user then attempted a setup command from the `isaiah` home folder:

```bash
sudo SecurityOnion/setup/so-setup iso
```

It failed with `command not found` because the relative path `SecurityOnion/...` was not present under that account's current directory. The process was found by searching the filesystem:

```bash
sudo find / -type f -name so-setup 2>/dev/null
```

The recorded result was:

```text
/root/SecurityOnion/setup/so-setup
```

Using the absolute path resolved the problem:

```bash
sudo /root/SecurityOnion/setup/so-setup iso
```

Security Onion launched the setup wizard. The official documentation states that ISO setup normally launches after first login and may be started manually if needed. In this specific VM, the absolute path was required because the script was located under `/root`. See the [official installation documentation](https://docs.securityonion.net/en/2.4/installation.html).

![Setup path discovered](../screenshots/caldera-and-security-onion-22-find-so-setup.png)

## Result

**Verified:** recovered local console login and launched Security Onion's configuration wizard. **Not verified:** full install completion, SOC web login, sensor ingestion, or an alert. The next document records the configuration summary visible in the wizard.
