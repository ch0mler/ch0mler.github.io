---
layout: series
title: Local Linux Authentication
permalink: /linux-overview/authentication/
series: Linux for Security Analysts
weight: 5.0
---

## Overview

* Authentication Information Storage
* PAM
* Logon Types
* Special Logon Helpers
* Practical Examples

## Authentication Information Storage

This section primarily focuses on local authentication on Linux hosts.
From an EDR's perspective, network authentication is generally not relevant, because,
though enterprise solutions are available, they are not nearly as common as something like
Active Directory is on Windows.*

Another key difference we'll want to note is that Linux user IDs (UIDs) are much shorter integers such as `0` or `1001`,
not long strings like the Windows Security Identifiers (SIDs) are.

I do just want to note though, that LDAP and Kerberos servers do exist for Linux environments.
At the time this talk was created, we were more focused on legacy production servers, and not
large containerized application clusters, which have their own authentication needs.

*I recently came across this fantastic talk by X-C3LL (also linked below), which goes in detail about AD-joined Linux environments.
I highly recommend it: [Ticket Please-EuskalHack2026.pdf](https://github.com/X-C3LL/congresos-slides/blob/master/Ticket%20Please-EuskalHack2026.pdf)

### /etc/passwd

This is a simple text-based user database file. On its own, it's not really sensitive, though a lot of 
detection considers it a sensitive file for the purposes of identifying attacker behavior.

This is a world-readable file; every user needs to be able to read this to authenticate to the system,
and there is no sensitive data stored here. Just usernames, group IDs, home directories, and default shells.

```sh
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
...
```

### /etc/shadow

This file is the sensitive extension of `/etc/passwd`, and it does contain credentials.
The shadow file is a heavily protected file, and there are many tools built for specifically editing it
in a safe manner, such as `vipw`. It's expected that only the root user will edit this file, and ideally not do so directly.

Even though there isn't any reason for a normal user to view or edit this file, vulnerability scanners love to target this file
to validate exploitability. This causes a lot of long process trees that end in some form of
`cat /etc/shadow` originating from scanning activity. It can be quite annoying when doing analysis.

## PAM

PAM stands for **P**luggable **A**uthentication **M**odules. These allow programs to authenticate a user
without actually knowing the underlying credential storage mechanism.
It has some core "Management Groups" defined as:

1. **Accounting**: user exists, check password expiration, etc.
2. **Authentication**: ensure a user is who they say they are
3. **Passwords**: updating authentication mechanisms
4. **Session**: actions to take pre- and post-authentication

### Configuration

PAM's configuration files are kept in `/etc/pam.conf` and `/etc/pam.d` like many system-wide applications,
and binaries are stored in `/lib/security`, `/usr/lib/security`, `/usr/lib/x86_64-linux-gnu/security`, and similar directories.

It's unusual for anyone to modify `pam.conf` directory - if a program has to modify PAM they will
typically add a `.conf` file to the `pam.d/` directory instead as a sort of drop-in configuration.
Some common configuration files to see here include common user-authentication programs:

* passwd
* login
* sudo
* su
* polkit
* chsh
* sshd

In addition to common configuration files, some common modules are:

| Module | Purpose |
| -- | -- |
| pam_unix.so | Check creds against /etc/shadow |
| pam_localuser.so | Check user against /etc/passwd |
| pam_ntlm.so | NTLM authentication |
| pam_time.so | Restrict auth based on time of day |
| pam_deny.so | Always deny access |

This is nowhere near an exhaustive list though.
Other modules exist for applications like `pam_systemd.so`, `pam_selinux.so`, and `pam_motd.so`.

### Third Party Modules

System administrators can add third party modules to their systems with a few key file edits.
Custom modules can exist anywhere in the filesystem, though they will typically be in application
directories (`/opt/`, `/usr/local/lib`, etc.).
Configuration changes in `/etc/pam.d` will point to these application directories as well.

In malicious instances, overwriting existing PAM modules seems to be more likely than introducing
standalone modules. See the TrendMicro writeup for Skidmap and X-C3LL's writeup on backdooring `pam_unix.so`.

### unix_chkpwd

There is a helper program called `unix_chkpwd` that is a helper program for `pam_unix.so`.
Its job is to verify the password of the current user, and it is called on behalf of the authenticating program,
such as `su`, `sudo`, `login`, and `sshd`.

Some Linux EDRs will record this helper program execution, so we need to be mindful of it when creating
detections for "unusual" programs spawning in elevated contexts - this isn't an unusual program, but it is one that is
commonly skipped or not commonly known ahead of time for exclusion lists.

### Polkit

`Polkit` enables controlling privileged actions from unprivileged processes.
It's often used on hotss with GUIs (GNOME, KDE, etc.) to authenticate users that attempt to run
privileged actions outside a terminal. Much of the interaction with `polkit` is via IPC messages,
so EDRs don't typically have visibility into these interactions.

Policies can get more fine-grained than group- and program-based policies that sudoers uses,
and this builds on top of existing authentication work done by PAM.

### systemd-logind

Similar to polkit, this is used quite heavily on systems expecting interactive users.
The login screen GUI on a lot of Linux systems is often an entirely separate application from the GUI
that users might otherwise see once logged in, and it's there just to wrap the `systemd-logind` application.

Unlike `polkit`, this application manages the user login session lifecycle.
Operating System authentication is done via the `pam_systemd` PAM module, and each user login session
gets a separate service manager, access to devices, and runtime directory management.

## Sources

* [TLDP Chapter 6.6 Linux Password & Shadow File Formats](https://tldp.org/LDP/lame/LAME/linux-admin-made-easy/shadow-file-formats.html)
* [vipw manual](https://www.man7.org/linux/man-pages/man8/vipw.8.html)
* [TLDP User Authentication How-To: PAM](https://tldp.org/HOWTO/User-Authentication-HOWTO/x115.html)
* [pam(8) manual entry](https://www.man7.org/linux/man-pages/man8/PAM.8.html)
* [Polkit (Archwiki)](https://wiki.archlinux.org/title/Polkit)
* [Skidmap Malware Uses Rootkit to Hide Mining Payload (TrendMicro)](https://www.trendmicro.com/en_us/research/19/i/skidmap-linux-malware-uses-rootkit-capabilities-to-hide-cryptocurrency-mining-payload.html)
* [Exfiltrating credentials via PAM backdoors & DNS requests](https://x-c3ll.github.io/posts/PAM-backdoor-DNS/)
