---
layout: series
title: The Linux Filesystem
permalink: /linux-overview/linux-filesystem/
series: Linux for Security Analysts
weight: 2.0
---

## Overview

* Is "Everything" really a file?
* Types of Files

## "Everything" is a File

The phrase "everything is a file" is technically true and false, depending on your definition of what a "file" is.
On the Linux kernel, a file is more of a shared interface than a distinct data blob, such as a text or binary file.

This aligns quite well with the UNIX guideline of "write programs to work together".
A shared API, such as a filesystem API, allows the same tool to access various types of data. An easy example of this would be the `cat` command.

If everything is a file, `cat` can display text files (traditional):

```sh
$ cat README.md
# ch0mler.github.io

Welcome to my blog...<snip>
```

`cat` can display process information from the kernel:

```sh
$ cat /proc/self/cmdline
cat/proc/self/cmdline
```

It can display data from other processes using a named pipe:

```sh
$ sh -c 'mknod data p; sleep 10; echo "test" > data' &
[1] 260237
$ cat data
test
```

All of this can happen because `cat` (among other tools) is built to read files, and files are an extremely flexible object in the Linux kernel.

### File Metadata and inodes

An inode is a UNIX data structure that stores the file metadata (owner, creation time, access permissions, etc.)
and location on disk. When programs access files, they use the inode to identify the filesystem location, and the kernel checks
authorization through the metadata stored on it.

[https://en.wikipedia.org/wiki/Inode](https://en.wikipedia.org/wiki/Inode)

![inodes](/linux_overview/images/inodes.png)

## Types of Files

* **Regular Files**: Unstructured data collections
* **Directories**: Map a name to another set of inodes
* **Links**: Map a new name to an exisitng inode
* **Devices**: Interfaces to hardware (generally)
* **Pipes**: Memory-based communication (IPC)
* **Sockets**: Network-based communication (IPC)

### Regular Files

This is the closest to what most would consider a "file".
It is some blob of content mapped to a location on a hard drive connected to your computer.
Each file gets its own inode, which is a unique identifier plus some metadata about the content, such as:

* File creation time
* Last modification time
* Owning user/group
* Access permissions for user/group/everyone else

| inode | owner | group | creation |
|--|--|--|--|
| 2552007 | user | user | 2020-02-23T12:00:00 |

```txt
00000000  4c 6f 72 65 6d 20 69 70  73 75 6d 20 64 6f 6c 6f  |Lorem ipsum dolo|
00000010  72 20 73 69 74 20 61 6d  65 74 20 63 6f 6e 73 65  |r sit amet conse|
00000020  63 74 65 74 75 72 20 61  64 69 70 69 73 63 69 6e  |ctetur adipiscin|
00000030  67 20 65 6c 69 74 2e 20  43 6f 6e 73 65 63 74 65  |g elit. Consecte|
00000040  74 75 72 20 61 64 69 70  69 73 63 69 6e 67 20 65  |tur adipiscing e|
00000050  6c 69 74 20 71 75 69 73  71 75 65 20 66 61 75 63  |lit quisque fauc|
00000060  69 62 75 73 20 65 78 20  73 61 70 69 65 6e 20 76  |ibus ex sapien v|
```

### Directories

Directories are simply maps of other file entries to a location.
In this example, the directory `/home/user/` (inode=2551360) maps 3 other inodes for
`pw.txt`, `lorem.txt`, and `ssn.txt` along with metadata to control access.
Directories also store information about parents to enable the filesystem hierarchy most familiar to us.

| path | inode | creation |
|--|--|--|
| 2551360 | /home/user/ | 2020-02-23T12:00:00 |
| 2551385 | /home/user/pw.txt | 2020-02-23T12:00:01 |
| 2552007 | /home/user/lorem.txt | 2020-02-23T12:00:02 |
| 2554444 | /home/user/ssn.txt | 2020-02-23T12:00:03 |

![Directories](/linux_overview/images/directories.png)

### Symbolic Links and Hard Links

There are two types of links in a typical UNIX filesystem: symbolic links (symlinks) and hard links.
Both of these can be used to point to another file on the system like Windows shortcut files (`.lnk`),
but their implementation details are slightly different.

Symbolic links are a wholly separate inode structure, which points to the same underlying data on the filesystem.
Since they are distinct inodes, they have their own file paths, access controls, and timestamp metadata.
If the file they point to changes location, such as by the `mv` command, then the symlink is broken,
because it still points to the old location.

On the other hand, hard links are separate file paths pointing to the same underlying inode.
If the original filesystem location changes, the hardlink is stable, because it points to the inode itself rather
than the file location. These can only be created within the same filesystem partition though, because inodes
are unique to a partition. Trying to move one side of a hardlink to a new partition will break the link due to the inode changing.

| path | inode | owner | group | creation |
|--|--|--|--|--|
| /home/user/lorem.txt | 2552007 | user | user | 2020-02-23T12:00:00 |
| /home/user/symlink | 2553590 | user | user | 2020-02-23T12:00:01 |
| /home/user/hardlink | 2552007 | user | user | 2020-02-23T12:00:02 |

![Links](/linux_overview/images/links.png)

### Devices

Devices are treated just like other files. While many correspond to physical devices like
hard drives and network interfaces, there are special device types and filesystems that have no physical equivalent.

Two of the most common types of special devices are `/dev/null` and `/dev/random`.
Another common type of pattern observed in security incidents is `/dev/tcp/<IP>/<PORT>`, which is a special file-like
representation of a TCP network socket on the specified port.
There's a great [Stack Overflow explanation of this concept here](https://stackoverflow.com/a/76899753) as well.

| path | inode | owner | group | creation |
|--|--|--|--|--|
| /dev/sda1 | 597 | root | root | 1970-01-01T00:00:00 |
| /dev/sda2 | 598 | root | root | 1970-01-01T00:00:00 |

![Devices](/linux_overview/images/devices.png)

### Pipes and Named Pipes

Unnamed pipes ("regular pipes", "anonymous pipes", or just "pipes") do not have a reference on the filesystem.
They are purely memory-based objects even though file descriptors are passed between processes to allow communication with them.

On the other hand, named pipes do have a reference on the filesystem, complete with inode and ownership metadata.
You'll also see named pipes referred to as "FIFO": "First In, First Out".

| path | inode | owner | group | creation |
|--|--|--|--|--|
| -- | -- | -- | -- | -- |
| /home/user/p | 3565550 | user | user | 2020-02-23T12:05:00 |

![Pipes](/linux_overview/images/pipes.png)

### Sockets

Similar to pipes, regular network sockets do not have filesystem references, but they do follow the file interface API, so
system utilities can interact with them. UNIX socket files do have a reference on the filesystem, so tools like `curl` can interact with them,
but it takes specific application logic to handle them appropriately.
One of the most well-known examples of this is `/var/run/docker.sock` - a UNIX socket for interacting with the Docker runtime.

## Further Reading

My friend and former coworker Dave Bogle wrote an excellent deep dive into the Linux virtual filesystem, and what it means for defenders here:

[https://www.zscaler.com/blogs/cybersecurity-best-practices/linux-vfs](https://www.zscaler.com/blogs/cybersecurity-best-practices/linux-vfs)
