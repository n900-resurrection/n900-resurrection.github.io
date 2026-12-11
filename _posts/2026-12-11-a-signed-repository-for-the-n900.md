---
layout: post
title: "A signed repository for the N900: install without --force-yes"
author: elPytel
tags: [n900, maemo, apt, gpg, security]
---
Until now the [N900 Resurrection repository]({{ '/packages/' | relative_url }}) was not signed. apt could not tell whether the list of packages it downloaded
was the one I published, and every install ended with a warning that you had to wave away with `--force-yes`. That is a bad habit to teach, especially now
that the repository holds network tools that run as root. The repository is **signed** now.

## Get the key (once)

You need the repository added to apt as described in the [software setup guide]({{ '/guide/software-setup/' | relative_url }}). Then, on the phone as root:

```bash
apt-get update                                        # warns: NO_PUBKEY 2F1631623EDAD16B
apt-get --force-yes install n900-repository-keyring   # puts the public key into apt
apt-get update                                        # the warning is gone
```

If you already use the repository, these three lines are all you have to do. The phone keeps working without the key, it only warns.

## Check what you installed

The first install of the key cannot be verified by apt, there is nothing to verify it with yet. So compare the fingerprint yourself:

```bash
apt-key finger
```

```
pub   3072R/3EDAD16B 2026-12-11 [expires: 2036-12-08]
      Key fingerprint = 958D BB91 E29A 63EB 0974  0544 2F16 3162 3EDA D16B
uid                  N900 Resurrection repository
```

If the fingerprint differs, remove the package (`apt-get remove n900-repository-keyring`, which also removes the key) and tell me. This page is served from the
same host as the repository, so a second source is worth a look: the public key is also in the
[sources on GitHub](https://github.com/n900-resurrection/nokia-n900-apps/tree/master/apps/n900-repository-keyring).

## What the signature does, and what it does not

Only one file is signed: `Release`. It lists the checksums of the package index, and the index lists the checksums of every package. I tried the apt of Maemo 5
(0.7.20) on a copy of the repository:

| the repository | what apt does |
|---|---|
| signed, the key is installed | accepts the list quietly |
| `Release` changed after signing | refuses it: `BADSIG` |
| not signed | only prints `Ign ... Release.gpg`, as before |
| signed, the key is **not** installed | warns `NO_PUBKEY`, loads the list anyway |

Know the limits. This apt checks only the **MD5 and SHA1** sums that `Release` lists, which is weak by today's standards, and its TLS needs the
`apt-transport-curl` package from the repository. The signature is a real improvement against a broken or tampered mirror, not the protection a current
distribution gives you.

## For those who run their own repository

The key is an RSA 3072 key without an e-mail address, valid for ten years, made once by the Makefile. The private part is outside the git repository and its
passphrase is in the keyring of the desktop; `make repo` signs `Release` (SHA256, detached `Release.gpg`) on the build computer. The script is
[`scripts/repo-key.py`](https://github.com/n900-resurrection/nokia-n900-apps/blob/master/scripts/repo-key.py).
