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

#### RC Scripts

Older versions of the system initialization process were fairly straightforward - execute a set of
shell scripts in a named directory sequentially based on filenames. The *rc* (run command) system
trusts what the system administrator has put up with little regard for conflicting services, broken links, etc.

![rc scripts](/linux_overview/images/rc_scripts.png)

The current system runlevel determines which directory is checked for startup scripts - in the example diagram,
the system is set to `runlevel=3` due to the use of `/etc/rc3.d/` when executing scripts. These scripts are typically
symbolic links into the `/etc/init.d/` directory with the following pattern:

```
[SK]\d+(<init_script_name>)
```

* Start with `S` (Start) or `K` (Kill) for activation or deactivate
* Use a number to indicate execution order
* End with the subsystem that needs to be executed

For example, here are some local `/etc/rc3.d/` entries in a recent Linux host:

```sh
$ ls -l /etc/rc3.d/
lrwxrwxrwx   1 root root   13 Nov 28 15:48 K01ssh -> ../init.d/ssh
lrwxrwxrwx   1 root root   16 Apr 22  2026 S01apport -> ../init.d/apport
lrwxrwxrwx   1 root root   16 Nov 28 15:35 S01auditd -> ../init.d/auditd
lrwxrwxrwx   1 root root   19 Apr 22  2026 S01bluetooth -> ../init.d/bluetooth
lrwxrwxrwx   1 root root   14 Mar  2  2026 S01cron -> ../init.d/cron
lrwxrwxrwx   1 root root   14 Mar  2  2026 S01dbus -> ../init.d/dbus
lrwxrwxrwx   1 root root   17 Apr 22  2026 S01openvpn -> ../init.d/openvpn
lrwxrwxrwx   1 root root   15 Apr 22  2026 S01rsync -> ../init.d/rsync
```

One common variation seen in Linux persistence methods is the use of `/etc/rc.local`. This file is basically just a
shell script for executing arbitrary commands, which is obviously attractive to an attacker.
Malware will often append (`>>`) to this file instead of overwriting it or generating full `init.d` subsystems due to ease.

#### init.d Subsystems

As stated previously, *rc* scripts are typically just links into the `/etc/init.d/` directory,
but they have a consistent interface so other programs can easily interact with them.
Some common commands are `start`, `stop`, `reload`, `restart`, and `status`, which have been carried
over into newer init systems like systemd, which we'll cover shortly.

![init scripts](/linux_overview/images/init_scripts.png)

As an example, we can look at the `cron` subsystem's init script to see how these commands are implemented.
This section shows all of these commands, plus `force-reload`, are supported.

```sh
$ cat /etc/init.d/cron
...
case "$1" in
start)  log_daemon_msg "Starting periodic command scheduler" "cron"
        start_daemon -p $PIDFILE $DAEMON -P $EXTRA_OPTS
        log_end_msg $?
        ;;
stop)   log_daemon_msg "Stopping periodic command scheduler" "cron"
        killproc -p $PIDFILE $DAEMON
        RETVAL=$?
        [ $RETVAL -eq 0 ] && [ -e "$PIDFILE" ] && rm -f $PIDFILE
        log_end_msg $RETVAL
        ;;
restart) log_daemon_msg "Restarting periodic command scheduler" "cron" 
        $0 stop
        $0 start
        ;;
reload|force-reload) log_daemon_msg "Reloading configuration files for periodic command scheduler" "cron"
        # cron reloads automatically
        log_end_msg 0
        ;;
status)
        status_of_proc -p $PIDFILE $DAEMON $NAME && exit 0 || exit $?
        ;;
*)      log_action_msg "Usage: /etc/init.d/cron {start|stop|status|restart|reload|force-reload}"
        exit 2
        ;;
esac
...
```

## systemd: A Modern init

### The Problems

Executing shell scripts in serial **SUCKS**. What if a script hangs? What if a script fails?

Ordering scripts by naming convention is also extremely tedious. Even in the best case, with just a few scripts, it is not fun.
With dozens or hundreds of scripts, it is near impossible to manage.

What happens if you need to insert a new script in the middle of execution?

### The Solution

> Executing shell scripts in serial

Ok, let's execute them in parallel then.

> What if a script hangs?

Parallel scripts hanging wouldn't affect other scripts.

> What if a script fails?

Dependent scripts are (necessarily) affected, but nothing else is.

Modern init systems determine the best way to order scripts automatically.
Need a webserver? Wait for the network to be up. 
Have a backup system? Wait for the filesystem to show up to do backups.

![systemd-bootup](/linux_overview/images/systemd_bootup.png)

Source: [systemd Bootup Process](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)

Most Linux distros nowadays bundle `systemd` as their default init system.
It solves all of these problems with the unit file concept,
sophisticated dependency management, and a parallelized startup process.

### Units

A unit is a systemd object representing different aspects of the system in a `.ini` configuration format.
Nearly everything in `systemd` is controllable via units, including:

* **Services**: Executables to run, such as shell scripts, binaries, and system commands
* **Timers**: Service scheduler similar to cron jobs and scheduled tasks
* **Sockets**: IPC/network sockets and FIFO files
* **Mounts**: Filesystem mount points, similar to those found in `/etc/fstab`

For example, the service unit allows you to execute commands under specific conditions:

* Environment variables defined in the process
* Working directory
* User/group to run the service as
* Maximum system resources to use
* STDIN/STDOUT/STDERR definitions

Once registered with systemd, these units are all controllable via `systemctl` or DBus messages.
Compatibility shims even exist for SysVinit-style service management too:

```sh
$ systemctl stop cron.service
$ service cron stop
```

### Common Children

When examining EDR telemetry for systemd, we'll encounter a lot of other child processes.
Fortunately, a lot of the processes contain the `systemd-` prefix, though obviously
[attackers can masquerade](https://intezer.com/blog/a-rare-look-inside-a-cryptojacking-campaign-and-its-profit) using the same prefix.

In my experience, here are some common children of the systemd `init` process:

* `systemd-logind`: User login manager (handles user sessions, TTYs, and requests for system shutdown)
* `systemd-sysctl`: Modify kernel parameters at runtime
* `systemd-journald`: System-wide logging journal similar to Windows Event Logs
* `systemd-udevd`: Dynamic userspace device management
* `systemd-networkd`: Detection and configuration of networks (alternative to NetworkManager or netctl)
* `dbus-daemon`: System service for passing DBus messages between processes
* `auditd`: Audit logging service for monitoring file changes and syscalls for security purposes
* `rsyslogd`: Remote syslog daemon. Integrates with the journal service to send logs over a network

## Sources

* [TLDP How-To: Starting Your Software Automatically on Boot](https://tldp.org/HOWTO/HighQuality-Apps-HOWTO/boot.html) 
* [systemd, 10 years later: a historical and technical retrospective](https://blog.darknedgy.net/technology/2020/05/02/0/)
