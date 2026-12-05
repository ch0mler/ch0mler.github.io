---
layout: series
title: File Access Control on Linux
permalink: /linux-overview/file-access-control/
series: Linux for Security Analysts
weight: 3.0
---

## Overview

* Filesystem Ownership - Users, groups, and everyone else
* Filesystem Permissions
* Practical Examples

### Terminology

* **UID**: User Identification Number
* **GID**: Group Identification Number
* **RWX**: Read, Write, Execute
* **inodes**: Index nodes store file metadata
* **Octal**: Base-8 numbering system (0-7)

## Filesystem Ownership

There are 3 types of owners in a typical Linux filesystem:

1. **Users**: base owners of a file. Typically correspond to user logins or special applications on a system
2. **Groups**: Multiple user accounts treated with the same ownership rights. Each login accounts also gets its own group
3. **Other**: Everyone else. Not to be trusted.

One practical example of this is recursively changing ownership of a directory using a tool called [chown](https://www.man7.org/linux/man-pages/man1/chown.1.html):

```sh
chown -R tim:tim /tmp/some_app_dir
```

This is commonly observed when administrators lock down a directory to limit visibility to just the owning user,
or when root permissions are accidentally used to create a set of files and they should actually be owned by
someone else (ask me how I know this happens).

File ownership changes often happen right in line with file permission changes.

## Filesystem Permissions

Similar to ownership, there are also 3 basic types of permissions in a typical Linux filesystem:

1. **Read**: Allow the requesting user to read contents of a file
    * For regular files, this would be the data they point to (file contents)
    * For directories, this would be the files inside them (inode map)
    * For sockets or pipes, this would be the data written to them on the other side of the pipe
2. **Write**: Allow requesting user to write to a file
    * For regular files, this would be writing new file contents
    * For directories, this means the user can create new files by adding inodes to the directory map
    * For sockets or pipes, this is writing data so the reader on the other side can read it
3. **Execute**: Allow requesting user to execute a binary or script
    * For scripts, interpret the commands using the identified system interpreter (often found by the shebang line at the top `#!`)
    * For binaries, fork/exec a new process using the binary as the target (see the Terminal topic later on in this series)
    * For directories, change your location to be "inside" the directory

### RWX

There are extended ownership values, such as SUID/GUID bits, but these 3 are the most common you would encounter when analyzing
Linux activity for malicious behavior. This is also where the common "RWX" shorthand comes from, especially in `ls` output.

The lowercase values are also used in [chmod](https://www.man7.org/linux/man-pages/man1/chmod.1.html)'s symbolic mode.

```sh
chmod +urwx /tmp/some_app_dir
```

This command adds (`+`) read, write, and execute (`rwx`) permissions to the owning user (`u`) of `/tmp/some_app_dir`.

```sh
chmod o-x /tmp/some_app_dir
```

This command removes (`-`) execute (`x`) permission from all other users (`o`) for `/tmp/some_app_dir`.

### Octal Numbering System

There is also an alternative octal format that is commonly seen when doing bulk changes to permissions across different types.
This is also sometimes called chmod's "absolute mode", and it more closely matches the actual permission bits attached to a file.

Since there are 3 different ownership values and 3 basic types of permissions, we can represent these using 9 bits of information.
Each group of 3 bits leads us to 8 possible values in the range 000 to 111 (0 to 7).
If you've never convert binary to another numbering system before, that conversion process looks roughly like the following:

| Bit | Position | Binary Number | Octal Number |
| -- | -- | -- | -- |
| 0 | 1st | 0 | 0 |
| 0 | 2nd | 00 | 0 |
| 0 | 3rd | 000 | 0 |
| 1 | 1st | 1 | 1 |
| 1 | 2nd | 10 | 2 |
| 1 | 3rd | 100 | 4 |

Knowing each position's value gets us the numbers we need to calculate longer strings, such as our 9 bits of data.
From here, we can just add up the values to get the octal representation:

| Binary Number | Calculation | Octal Number |
| -- | -- | -- |
| 000 | 0 + 0 + 0 | 0 |
| 001 | 0 + 0 + 1 | 1 |
| 010 | 0 + 2 + 0 | 2 |
| 011 | 0 + 2 + 1 | 3 |
| 100 | 4 + 0 + 0 | 4 |
| 101 | 4 + 0 + 1 | 5 |
| 110 | 4 + 2 + 0 | 6 |
| 111 | 4 + 2 + 1 | 7 |

### Extended Permissions

There is, in fact, another set of bits representing extended permissions: Set User ID (`SUID`), Set Group ID (`SGID`), and the sticky bit.
These are fairly rarely modified, so we are unlikely to encounter them in the context of analyzing telemetry.
They are, however, relevant for attackers when performing reconnaissance on hosts - specifcally the SUID/SGID permissions.

Attackers look for these files as a potential privilege escalation vector, because they allow a *process* owner (the user running the command) to assume the permissions of the *file* owner - the root user in the cases attackers are interested in.
There are legitimate reasons for binaries to allow this, such as the `sudo` binary, which has special execution rules to allow users to run elevated commands.

These bits are represented by an "s" when viewing file metadata, such as with the `ls -l` command:

```sh
$ ls -l `which sudo`
-rwsr-xr-x 1 root root 282032 Oct  6 07:51 /usr/bin/sudo
```

The sticky bit is the last of the extended permissions, and it is not often relevant to security investigations.
This bit means only the owning user/group can delete or rename the file.
This isn't supported in every UNIX variant, and it is rarely used on Linux filesystems, but it is often
represented by a "t" when viewing or modifying file metadata.

## Practical Examples

Below are some simple, practical examples showing common commands that modify file access controls.
Most of these examples are for perfectly benign behavior: system administrators, applications, and developers
are the source of most of our telemetry afterall.

However, there's an example at the end showing a common reconnaissance command for
finding files that allow privilege escalation using the SUID bit.

### 1. File Owner Modification

**Scenario**: Changing the owner of a Ruby file to `tim`.

**Command**: `chown tim /tmp/some_app_dir/app.rb`

![chown_dir](/linux_overview/images/chown_dir.png)

### 2. Enabling All Permissions

**Scenario**: Allowing all users full access to a file

**Command**: `chmod +rwx /usr/bin/bash`

![chmod+rwx](/linux_overview/images/chmod_user_exec.png)

### 3. Locking Down a Directory

**Scenario**: Giving the owning user full access to a directory while also removing permissions from everyone else

**Command**: `chmod 700 ~/.ssh/`

![chmod_complex](/linux_overview/images/chmod_complex.png)

### 4. Setting the SUID Bit on a Binary

**Scenario**: Allowing any executing user the ability to execute a binary with the owning user's permissions

**Command**: `chmod u+s /usr/bin/bash`

![chmod_suid](/linux_overview/images/chmod_suid.png)

### 5. Finding SUIDs for Privilege Escalation

**Scenario**: An attacker is looking for files in order to escalate privileges to root

**Command**: `find / -type f -user root -perm -4000 -exec ls -l {} \;`

| Section | Description |
| -- | -- |
| `find /` | Recursively find files starting in the root directory (`/`) |
| `-type f` | Look specifically for **regular files** |
| `-user root` | …that must be owned by the **root user** |
| `-perm -4000` | …and must have the SUID (**4000**) permission set |
| `-exec ls -l {} \;` | …and display all metadata + absolute path (**ls -l**) when found |
