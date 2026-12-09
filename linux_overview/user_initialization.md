---
layout: series
title: Linux User Space Initialization
permalink: /linux-overview/initialization/
series: Linux for Security Analysts
weight: 6.0
---

## Overview

* The init process
* Modern and Alternative init systems

## The init process

### System Initialization

Here is a very high-level diagram of a boot process.
The system hardware from UEFI/BIOS jumpstarts this process when the computer is turned on,
which loads the kernel. The kernel is then responsible for setting up peripherals, setting up
memory management, and ultimately starting the operating system and user applications.

![System Initialization](/linux_overview/images/system_init.png)

### Responsibilities

The `init` process is responsible for launching user space (as opposed to kernel space),
and for managing new and orphaned processes. It is always PID 1, though
that does not mean it is the very first action performed by the Linux kernel.

Once the system services are fully executed, `init` waits for one of the following events:

* A process ends (exits on its own or is killed)
* Power events (shutdown, hibernate)
* Runlevel changes

Older versions of `init` launched processes serially, but newer versions do so in parallel to speed things up.

### Runlevels

Runlevels (systemd also calls these targets)
are groups of services responsible for setting up the system for a specific role.
While most Linux distros typically use 6 runlevels, only 3 are actually required for a functioning system:
Halt, Single-user Mode, and Reboot.

Table pulled from [TLDP 9.3 Run Levels](https://tldp.org/LDP/sag/html/run-levels-intro.html):

| Runlevel ID | Description |
| -- | -- |
| 0 | Halt the system |
| 1 | Single-user mode (typically administration) |
| 2 | Local Multiuser with Networking but without network service (like NFS) |
| 3 | Full Multiuser with Networking |
| 4 | Not Used Conventionally |
| 5 | Full Multiuser with Networking and X Windows(GUI) |
| 6 | Reboot |

### Power Events

The init process is set up to run certain tasks if a power-related notification occurs.

**pf** (Power Failure) shuts the system down as gracefully as possible.

**pr** (Power Restored) interrupts the "pf" process if power is restored before shutdown begins.

### Orphaned Processes

Orphaned processes are child processes whose parents terminated before they did. Kind morbid.
When this happens, the `init` process is responsible for taking over the child's lifecycle, because
`init` won't die until the system shuts down and all processes die.

There's a nice, succinct explanation for how this works on [LinuxQuestions.org](https://www.linuxquestions.org/questions/linux-general-1/how-does-init-adopt-orphaned-processes-4175632363/#post5870131)

>  In a way, it's like init being a perpetual guest on Maury and always being told, "You are the father."

### Zombie Processes

This is sort of the opposite of the orphaned process cleanup. When child processes terminate, they
send a signal to their parents to indicate they are exiting. If the parent doesn't properly interpret that signal,
the child's PID is locked up and unable to be used.
If this happens often enough with too many zombies, the system can't create any new processes.

After the parent dies, `init` will become its parent, check the exit code, and "kill" the zombie process by
finally reading the exit code.

### Startup Scripts

## Modern and Alternative init systems

### The Problems

Executing shell scripts in serial **SUCKS**. What if a script hangs? What if a script fails?

Ordering scripts by naming convention is also extremely tedious. Even in the best case, with just a few scripts, it is not fun.
With dozens or hundreds of scripts, it is near impossible to manage.

What happens if you need to insert a new script in the middle of execution?

### The Solution

> Executing shell scripts in serial **SUCKS**

Ok, let's execute them in parallel then.

> What if a script hangs?

Parallel scripts hanging wouldn't affect other scripts.

> What if a script fails?

Dependent scripts are (necessarily) affected, but nothing else is.

Modern init systems determine the best way to order scripts automatically.

Need a webserver? Wait for the network to be up. 

Have a backup system? Wait for the filesystem to show up to do backups.

#### systemd

#### Upstart

## Sources

* [TLDP How-To: Starting Your Software Automatically on Boot](https://tldp.org/HOWTO/HighQuality-Apps-HOWTO/boot.html) 
* [systemd, 10 years later: a historical and technical retrospective](https://blog.darknedgy.net/technology/2020/05/02/0/)
