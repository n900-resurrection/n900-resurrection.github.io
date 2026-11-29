---
layout: post
title: "A modern OpenSSH on the N900: ciphers and configuration"
author: elPytel
tags: [n900, maemo, ssh, openssh, security]
---
*Done on the test phone (two restarts); the package in the repository replaces the old OpenSSH, read the warning below before you install it.*

The ssh server of the N900 is OpenSSH **5.1** from 2009, set up as the [first post]({{ site.baseurl }}{% post_url 2026-11-13-first-ssh-connection-to-the-n900 %}) describes it: port 22, `PermitRootLogin yes`, passwords allowed, an RSA key of 768 bits for the old protocol 1 mechanism and a DSA host key. It speaks no `ed25519` (that came with 6.5), no `rsa-sha2` and no modern key exchange. A phone that is on Wi-Fi and on mobile data is a poor place for that. So I built **OpenSSH 10.6p2** for it, with its own static OpenSSL 3.5, and this is how I am moving to it.

## The package, and a warning before you install it

The package is called `openssh` and it is in the [repository]({{ site.baseurl }}{% post_url 2026-11-14-using-the-n900-repository %}). There are two kinds of it, told apart by the revision, and **the one that apt installs is the replacing one**:

- **`1:10.6p2-1maemo7` (what `apt-get install openssh` gives you) REPLACES the old OpenSSH.** dpkg **removes `openssh-client`, `openssh-server` and `openssh-common`** when it installs it, `/usr/bin/ssh` and `/usr/sbin/sshd` become links into `/opt/openssh`, and an upstart job starts the new server on **port 22** at every boot. The old server is gone the moment the package is installed, so it cannot be tried first.
- `1:10.6p2-1maemo5` is the **parallel** kind (it is still in the repository, `apt-get install openssh=1:10.6p2-1maemo5`): everything in `/opt/openssh`, the old server untouched, the new client as `ssh-modern`, `scp-modern`, `sftp-modern`, `ssh-keygen-modern`, the new server not started (by hand on port **2222**), and the script `openssh-switch` for the move to port 22 with a safety timer, described below.

**Before you install the replacing kind:**

1. **Put your public key on the phone**, for `user` and/or `root` (`/home/user/.ssh/authorized_keys`, `/root/.ssh/authorized_keys`; the commands are below). The new server **refuses passwords**. Without a key nobody can log in over the network, and you are left with the keyboard of the phone.
2. **Keep a session open** while you install, and start the SSH switch of gothi if you have one: the running sessions survive the change, and a session that is still open is the way back if something is wrong.
3. **If you want to try first, install the parallel kind** (`1maemo5`) and follow the steps of the section "The move to port 22": the trial has a safety timer that puts the old server back.
4. The host keys are new, so every computer that knew the phone warns once that the key changed (`ssh-keygen -R <address>`).
5. Not in the package: `ssh-keyscan` and `ssh-copy-id`.

It is tested on one phone (the one this post is about), including two restarts; see the end of the post for what went wrong the first time.

Both kinds install everything in `/opt/openssh`, and the parts are:

- the client as `ssh-modern`, `scp-modern`, `sftp-modern`, `ssh-keygen-modern` (the replacing kind also as `ssh`, `scp`, `sftp`, `ssh-keygen`, `ssh-add`, `ssh-agent`; the old `ssh` of the phone cannot talk to modern servers);
- the server `/opt/openssh/sbin/sshd`: **port 2222 and not started** in the parallel kind, port 22 and started by upstart in the replacing one;
- host keys made once on the phone by the package (`ed25519` and `rsa` 3072 bits).

## Which encryption to use

The defaults of OpenSSH 10 are good and I changed none of them. What a connection to the phone negotiated:

| what | result | why |
|---|---|---|
| key exchange | `mlkem768x25519-sha256` | a hybrid of the post-quantum ML-KEM and X25519: it holds even if one of the two is broken, and recorded traffic stays safe against a future quantum computer |
| host key | `ssh-ed25519` | short, fast, no weak parameters (the server also offers `rsa-sha2-512` and `rsa-sha2-256`; plain `ssh-rsa` with SHA-1 is **not** offered) |
| cipher | `chacha20-poly1305@openssh.com` | authenticated, and does not need AES hardware, which the N900 does not have |

My advice for the keys you log in with: **ed25519** (`ssh-keygen -t ed25519`). Of the ten keys that were already on the phone eight are ed25519 and two are RSA; RSA still works (with SHA-2 signatures), but there is no reason to make a new one. Do not turn on the old things (`ssh-rsa`, CBC ciphers, `diffie-hellman-group1-sha1`) to please an old client: update the client.

## Throughput

I measured what goes through: 10 MB of zeros (no compression to help) from the computer to the phone ("up") and back ("down"), straight into `/dev/null` on the receiving side so that the storage of the phone does not matter, three runs each over the Wi-Fi, plus the time of a login. The numbers are MB/s, the middle one of three runs:

| | login | up | down |
|---|---|---|---|
| raw TCP, no ssh (the limit of the Wi-Fi and the phone) | - | 1.3 | - |
| **old** sshd 5.1 (`aes128-ctr`, `umac-64`) | 0.9 s | 1.08 | 1.18 |
| **new**, `chacha20-poly1305` (the default) | 1.4 s | 0.60 | 0.78 |
| **new**, `aes128-gcm` | 1.4 s | 0.76 | 1.07 |
| **new**, `aes256-gcm` | 1.6 s | 0.58 | 0.89 |
| **new**, `aes128-ctr` | 1.5 s | 1.04 | 0.61 |

What to take from it:

- The ceiling is the network: plain TCP to the phone gives about **1.3 MB/s** (about 10 Mbit/s), and the old ssh already reached 80 to 90 % of it.
- The new server is **somewhat slower and much noisier**: single runs range from 0.45 to 1.2 MB/s, so the differences between the ciphers are inside the noise and I would not tune on them. `aes128-gcm` came out best in the middle, `chacha20-poly1305` worst in the middle, but the best single run of each was about the same.
- The login takes **half a second longer** (1.4 s against 0.9 s): the key exchange with ML-KEM and the signature of ed25519 are work for a 600 MHz ARM. It is paid once per connection, not per byte.
- So for a phone the price of the modern setup is roughly 10 to 40 % of the speed of a file transfer and half a second per login. For `scp` of a package that is noticeable, for a shell it is not. If bulk speed matters, put `aes128-gcm@openssh.com` first with `Ciphers aes128-gcm@openssh.com,aes256-gcm@openssh.com,chacha20-poly1305@openssh.com` in `sshd_config`; I kept the defaults.

The test is small (10 MB, three runs, a Wi-Fi shared with the rest of the flat), so read it as "the same order of magnitude, a bit slower", not as a benchmark.

## The configuration

The package puts this in `/opt/openssh/etc/sshd_config`:

```
Port 2222
HostKey /opt/openssh/etc/ssh_host_ed25519_key
HostKey /opt/openssh/etc/ssh_host_rsa_key
PidFile /var/run/sshd-modern.pid
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers user root
AuthorizedKeysFile .ssh/authorized_keys
Subsystem sftp /opt/openssh/libexec/sftp-server
```

What changed against the old setup, and why:

- **No passwords at all.** Only keys log in. Someone who reaches the port from the internet can guess passwords for ever; a key cannot be guessed.
- **root only with a key** (`prohibit-password`). I deploy packages as root, so I did not forbid it; `PermitRootLogin no` and `AllowUsers user` is the stricter choice if you do not need it.
- **`AllowUsers`**: only the named accounts can log in, whatever else exists on the phone.
- **A different port for now.** 2222 lets the new server run beside the old one, so a mistake does not lock me out.

Put your public key on the phone before you switch anything, for the user too, not only for root (the permissions matter, the server refuses a file that others may write):

```
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat >> ~/.ssh/authorized_keys     # paste the public key, then Ctrl-D
chmod 600 ~/.ssh/authorized_keys
```

On the computer, an entry in `~/.ssh/config` makes it short:

```
Host n900
    HostName 192.168.1.50
    Port 2222
    User user
    HostKeyAlgorithms ssh-ed25519
```

The new server has new host keys, so the computer will warn that the key of the phone changed when you first connect to it (and again when 2222 turns into 22): that is expected, remove the old line with `ssh-keygen -R`.

## A bug that only the phone showed

The first login did not work: the key exchange died on the server with `ssh_dispatch_run_fatal: Connection ... Invalid argument [preauth]`, whichever algorithm I picked. The cause: the kernel of the N900 (2.6.28) has only the old strict seccomp mode, so OpenSSH falls back to its **rlimit sandbox**, which sets the limit of open files of the unprivileged process to **0**. On Linux `poll()` fails with `EINVAL` when it gets more descriptors than that limit, and the new sshd polls the descriptor of the connection in that process. The fix is one number in the build: a limit of **1** still lets that one descriptor be polled and the process still cannot open a file (descriptor 0 is taken). The package test now makes a real login on the loopback with a throw-away key, so this cannot come back unnoticed.

## What is tested

On the phone, from the computer, against the new server on 2222: login as `user` and as `root` with a key; a password is refused for both; an account that is not in `AllowUsers` is refused; `scp`, `sftp` and `rsync` over it; a 20 MB file arrives whole (the speeds are in the section Throughput). The old server on port 22 was not touched and stayed up for the whole time.

## The move to port 22

The goal is to replace the old OpenSSH completely, not to keep two. The switch is not something to leave to a package installation (it would remove the old server before the new one runs), so it goes in steps, each of which can be undone:

1. **`openssh-switch check`** changes nothing: it tests the configuration for port 22 (`sshd -t`, the host keys), counts the keys in `authorized_keys`, checks that passwords are off and that the old server is the upstart job `sshd`.
2. **`openssh-switch backup`** packs the files of the old OpenSSH into `/root/ssh-5.1-backup.tgz` (mode 600: `/etc/ssh` holds the private host keys, so not on the memory card, which everybody can read).
3. **`openssh-switch trial`** starts a **safety timer first**, then stops the old server and starts the new one on port 22. The sessions that are open stay open. I open a second terminal and log in; if I do nothing, or the new server does not start or does not hold the port, the timer puts the old server back (180 seconds by default).
4. **`openssh-switch confirm`** keeps the new server and stops the timer. This lasts only until the next reboot, on purpose: the old server still starts at boot, so a mistake cannot survive a restart.
5. **The replacing package** (revision 6 of `openssh`) takes the place of `openssh-client`, `openssh-server` and `openssh-common`: dpkg removes them, `/usr/bin/ssh` and friends become links into `/opt/openssh`, and an upstart job starts the new server at boot on port 22 and starts it again if it dies. Its `postinst` starts the job only if `sshd -t` passes. `/etc/init.d/ssh` stays, so the SSH switch of [gothi]({{ site.baseurl }}{% post_url 2026-11-26-gothi-a-flipper-zero-style-interface-for-the-n900 %}) keeps working.

A detail I found while looking at the old setup: the old server is not started by the init script at boot but by an **upstart job** (`/etc/event.d/sshd`, `respawn`). Killing it only makes upstart start it again at once, so the script has to stop the *job*, and the new package brings a job of its own.

## It is done (on the test phone)

I ran the steps on the test phone. `openssh-switch trial 300` stopped the old server and started the new one on port 22 while my session stayed open; from a second connection I logged in as `user` and as `root` with a key, saw the password refused, and copied a file with `scp`, `sftp` and `rsync`. `openssh-switch confirm` (run through the new server, which is the best proof that it works) kept it. Then I installed the replacing package: dpkg removed `openssh-client`, `-server` and `-common` ("will remove openssh-server in favour of openssh"), `/usr/bin/ssh` and `/usr/sbin/sshd` became links into `/opt/openssh`, and the upstart job took over.

The test that mattered most was a **restart of the phone**, and it failed the first time: after the boot the Wi-Fi was up but port 22 refused connections, until I started the server by hand from the SSH switch of gothi. The cause (found by reading the boot scripts, the job leaves no log): `/opt` is a **bind mount of `/home/opt`**, and `/home` is mounted late by the job `rcS-late` (it starts on `started hal`). The old OpenSSH lived in the root file system, so its job never noticed; the new job runs `/opt/openssh/sbin/sshd`, which was not there yet when the job started, so its `pre-start` check failed and the job gave up. The fix is a wait loop in `pre-start` (up to three minutes for the server to appear). **The second restart confirmed it**: the server started by itself 23 seconds after the boot (a boot-time process id, the pid file written at that moment), long before I could have started it, and ssh from the computer worked as soon as the phone had joined the Wi-Fi (74 seconds after the boot); I did not touch the SSH switch this time. Logins with a key work and passwords are refused, as before.

What to remember: the host keys are new, so every computer that knew the phone gets the "host key changed" warning once (`ssh-keygen -R <address>`); `ssh-copy-id` and `ssh-keyscan` are not in the package; and the backup of the old server (`/root/ssh-5.1-backup.tgz`) holds the old private host keys, so keep it where only root can read it.
