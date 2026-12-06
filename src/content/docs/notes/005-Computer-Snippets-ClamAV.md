---
filetags: ":clamav:snippets:epubnote:"
id: 548a26ed-b2b5-497f-9957-cf70fbe1703b
title: ClamAV Snippets
---

## Snippets

```shell

# Update Clam, Freshclam sigantures
sudo freshclam

# Scan directory for vulnerabilities
# Does not require ClamAV service running

## Only scan files in current directory
clamscan .
# Scan all files in current and lower directories
clamscan --recursive .

# Scan all files on the system
clamscan --recursive /
# Similar to above with exclusions
clamscan --recursive / --exclude-dir=/sys --exclude-dir=/proc --exclude-dir=/dev --exclude-dir=/run

# Requires ClamAV service running
# Multithread scan on user1's directory while running as user "user1"
clamdscan --multiscan --fdpass /home/user1

```

## ClamAV systemctl on start, stop services

``` bash
# Start/status/stop clamd
systemctl start clamav-daemon
systemctl status clamav-daemon
systemctl stop clamav-daemon

# Start/status/stop freshclam (signatures update)
systemctl start clamav-freshclam
systemctl status clamav-freshclam
systemctl stop clamav-freshclam
```
