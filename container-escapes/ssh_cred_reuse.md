---
layout: series
title: SSH Credential Reuse
permalink: /container-escapes/ssh-cred-reuse
series: Container Escapes
weight: 3.0
---

## Escaping the Container

Testing this involves creating an SSH key on the host, authorizing it for SSH access to the user, and sharing it with the container.
The key doesn't need to be created on the host, but I just did it for convenience.
An attacker pilfering it from a compromised developer workstation could also represent the same activity,
so long as the key is authorized for the host urnning the container we're escaping from.

```sh
# first prep the host by allowing an SSH key to log in
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
# spawn a container with the SSH key from the host mounted as a volume
# note the container's username is also 'ubuntu', just like the host's
$ docker run --rm -it -v ~/.ssh:/home/ubuntu/.ssh ubuntu
# ssh back into the host via the shared SSH key
root@b264b5ae0319:/# su ubuntu
ubuntu@b264b5ae0319:/$ cd ~
ubuntu@b264b5ae0319:~$ ssh ubuntu@172.17.0.1
```

Once the SSH session on the host has been opened, we can check out the new user login session from the host:

```sh
$ systemd-cgls -u user-1000.slice --no-pager
Unit user-1000.slice (/user.slice/user-1000.slice):
├─user@1000.service
    ...<removed for brevity>...
└─session-7.scope
   ├─13617 sshd: ubuntu [priv]
   ├─13630 sshd: ubuntu@pts/3
   ├─13631 -bash
   └─13773 systemd-cgls -u user-1000.slice --no-pager
```

Additionally, if we examine the namespaces of our new SSH session the same way we do for the kernel namespace escape,
we can see all the SSH daemon decendents have different namespaces from our container processes - the escape in action!

```sh
$ sudo ps -p 11725,13616,13617,13630,13631 -o pid,args,ppid,ipcns,mntns,netns,pidns,userns,utsns
    PID COMMAND                        PPID      IPCNS      MNTNS      NETNS      PIDNS     USERNS      UTSNS
  11725 /bin/bash                     11700 4026533394 4026533392 4026533397 4026533395 4026531837 4026533393   # the interactive shell in our container
  13616 ssh -i ./.ssh/ctr_test ubun   13047 4026533394 4026533392 4026533397 4026533395 4026531837 4026533393   # the escaping SSH client
  13617 sshd: ubuntu [priv]           13270 4026531839 4026531832 4026531833 4026531836 4026531837 4026531838   # SSH daemon process setting up the shell
  13630 sshd: ubuntu@pts/3            13617 4026531839 4026531832 4026531833 4026531836 4026531837 4026531838   # actual SSH remote shell process
  13631 -bash                         13630 4026531839 4026531832 4026531833 4026531836 4026531837 4026531838   # terminal spawned by escaped SSH process
```

We can also consult the SSH authentication logs at `/var/log/auth.log` to generate some new detection ideas.

## Detection

Similar to [socket abuse](/container-escapes/docker-sockets), this authentication and breakout activity occurs
in the context of a system service - SSH instead of Docker in this instance.
We can use additional process telemetry, such as cgroups, to help us identify if the action's source is a container,
but the container processes themselves don't actually exhibit all that unusual behavior.

Like Docker, this is also due to the SSH daemon receiving a legitimate (from its perspective) request to open a new SSH session.
The new session will then look like any other user login session, except for its origin connection.

As far as detection goes, reviewing SSH authentication logs in addition to Auditd telemetry should be a high-confidence source of identifying escapes.
Successful connections from the Docker bridge IP (`172.17.0.2`) can be a good indicator, but not every container runtime uses the same bridge network.

Podman, for example, uses the `10.88.0.0/16` subnet by default ([source](https://docs.podman.io/en/latest/markdown/podman-network.1.html#podman-network)).
New Podman networks then range from `10.89.0.0/24` to `10.255.255.0/24` as well, so this can require a fair bit of familiarity with your container deployment.

### Investigation

Below is a snapshot of the SSH authentication logs showing a connection from a local container to the SSH daemon:

```sh
2026-06-19 HOSTNAME sshd[33693]: Accepted publickey for ubuntu from 172.17.0.2 port 53452 ssh2: RSA SHA256://<blah>
2026-06-19 HOSTNAME sshd[33693]: debug1: monitor_child_preauth: user ubuntu authenticated by privileged process
2026-06-19 HOSTNAME sshd[33693]: debug1: auth_activate_options: setting new authentication options [preauth]
2026-06-19 HOSTNAME sshd[33693]: debug1: monitor_read_log: child log fd closed
2026-06-19 HOSTNAME sshd[33693]: debug1: PAM: establishing credentials
2026-06-19 HOSTNAME sshd[33693]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
```

One important attribute of this login session is displayed on the first line: `Accepted publickey for ubuntu from 172.17.0.2`.
This gives us the source IP for the connection attempt, which translates to our Docker container's IP.
Looking at all similar lines in my local auth logs shows how easily this stands out.

```sh
$ grep -a 'Accepted publickey' /var/log/auth.log
2026-06-19 laptop sshd[31609]: Accepted publickey for ubuntu from ::1 port 54874 ssh2: RSA SHA256:<blah>
2026-06-19 laptop sshd[33585]: Accepted publickey for ubuntu from ::1 port 50526 ssh2: RSA SHA256:<blah>
2026-06-19 laptop sshd[33693]: Accepted publickey for ubuntu from 172.17.0.2 port 53452 ssh2: RSA SHA256:<blah>
2026-06-19 laptop sshd[35225]: Accepted publickey for ubuntu from ::1 port 35316 ssh2: RSA SHA256:<blah>
```

### Detection Rules

From an endpoint perspective, this is difficult to detect. From an application perspective, we'll have an easier time.
By focusing on both successful and unsuccessful attempts, we'll be able to begin investigations before an attacker
has successfully escaped our container environment to the host.

```yaml
{% include_relative detections/ssh_cred_reuse.yml %}
```
