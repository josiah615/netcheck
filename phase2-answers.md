# Phase 2: Linux and networking warm-up

Server: Google Cloud e2-micro, Ubuntu 26.04 LTS, region us-central1.

## 1. Private and public IP

**Commands:** `ip -4 addr show ens4` and `curl -4 ifconfig.me`

```
inet 10.128.0.3/32 metric 100 scope global dynamic ens4
34.9.130.37
```

**Answer:** Private IP: 10.128.0.3, Public IP: 34.9.130.37. The difference is a private IP address is within my Google network and only the server knows about it, but with a public IP anyone can see it.

## 2. Default gateway

**Command:** `ip route`

```
default via 10.128.0.1 dev ens4 proto dhcp src 10.128.0.3 metric 100
10.128.0.1 dev ens4 proto dhcp scope link src 10.128.0.3 metric 100
169.254.169.254 via 10.128.0.1 dev ens4 proto dhcp src 10.128.0.3 metric 100
```

**Answer:** The default gateway is 10.128.0.1. The gateway helps when a server wants to reach something that isn't in its own network.

## 3. DNS resolver

**Commands:** `resolvectl status` and `grep -v '^#' /etc/resolv.conf`

```
resolv.conf mode: stub
Current DNS Server: 169.254.169.254
nameserver 127.0.0.53
```

**Answer:** Applications rely on the local stub resolver located at 127.0.0.53, which then passes requests to Google's resolver at 169.254.169.254. The stub setting resides inside /etc/resolv.conf, while systemd-resolved handles the upstream DNS provided through DHCP, as seen in /etc/systemd/resolved.conf.

## 4. dig google.com

**Command:** `dig google.com`

```
;; ANSWER SECTION:
google.com.   300   IN   A   74.125.69.100
google.com.   300   IN   A   74.125.69.113
google.com.   300   IN   A   74.125.69.138
google.com.   300   IN   A   74.125.69.101
google.com.   300   IN   A   74.125.69.102
google.com.   300   IN   A   74.125.69.139

;; Query time: 14 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
```

**Answer:** The TTL is 300 seconds, and the lookup time is 14 ms.

## 5. Listening ports

**Command:** `sudo ss -tlnp`

```
LISTEN  127.0.0.54:53       users:(("systemd-resolve",pid=193))
LISTEN  0.0.0.0:22          users:(("sshd",pid=1008),("systemd",pid=1))
LISTEN  127.0.0.53%lo:53    users:(("systemd-resolve",pid=193))
LISTEN  [::]:22             users:(("sshd",pid=1008),("systemd",pid=1))
```

**Answer:** Port 22 (SSH) is owned by sshd (pid 1008). Port 53 (DNS) is owned by systemd-resolved (pid 193).

## 6. Path to 1.1.1.1

**Command:** `mtr -rwc 10 1.1.1.1`

```
HOST: netcheck-vm       Loss%  Snt  Last  Avg   Best  Wrst  StDev
1.|-- 108.170.238.82    0.0%   10   11.0  11.0  10.7  12.3   0.5
2.|-- 141.101.73.2      0.0%   10   11.8  17.5  10.7  39.2  10.6
3.|-- 141.101.73.110    0.0%   10   10.6  10.5  10.3  10.6   0.1
4.|-- 141.101.73.117    0.0%   10   12.2  14.7  11.4  31.6   6.3
5.|-- one.one.one.one   0.0%   10   11.5  11.4  11.2  11.8   0.2
```

**Answer:** There are 5 hops, and latency jumps at hop 1. After that it stays flat at about 11 ms, with 0% loss.

## 7. curl timing for https://www.github.com

**Command:** `curl -s -o /dev/null -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" https://www.github.com`

```
DNS:     0.025257s
Connect: 0.062905s
TLS:     0.203789s
TTFB:    0.239864s
Total:   0.240004s
```

**Answer:** Command: curl -s -o /dev/null -w "DNS:     %{time_namelookup}s\nConnect: %{time_connect}s\nTLS:     %{time_appconnect}s\nTTFB:    %{time_starttransfer}s\nTotal:   %{time_total}s\n" https://www.github.com



## 8. CPU load, memory and disk

**Commands:** `uptime`, `nproc`, `free -h`, `df -h /`

```
load average: 0.00, 0.00, 0.00
2
               total   used    free    shared  buff/cache  available
Mem:           952Mi   343Mi   394Mi   988Ki   323Mi       609Mi
Swap:          0B      0B      0B
Filesystem     Size  Used  Avail  Use%  Mounted on
/dev/root      19G   3.1G  16G    17%   /
```

**Answer:** CPU load: 0.00, 0.00, 0.00, the average over the last 1, 5 and 15 minutes, with 2 CPUs (nproc). Free memory is 609 MiB available from an overall total of 952 MiB. Free disk space: 16 GB available out of 19 GB (17% used).

## 9. System logs

**Commands:** `ls /var/log` and `sudo journalctl -u ssh -n 50 --no-pager`

```
auth.log  syslog  kern.log  dpkg.log  journal  apt  cloud-init.log  ...

Dec 07 04:03:04 netcheck-vm sshd[69201]: Received signal 15; terminating.
-- Boot a3b9bde856204fd1951fd40ae5585f45 --
Dec 07 04:03:52 netcheck-vm sshd[1008]: Server listening on 0.0.0.0 port 22.
Dec 07 04:05:52 netcheck-vm sshd-session[1065]: Accepted publickey for josiah from x.x.x.x port 53059 ssh2: ED25519
```

(Home IP replaced with x.x.x.x.)

**Answer:** 1. /var/log is the traditional folder of log files. Important ones: syslog (general system messages), auth.log (logins and sudo use), kern.log (the kernel) and dpkg.log (package installs).
2. The systemd journal (stored in /var/log/journal) is a central log for every service, read with the journalctl command. The last 50 SSH lines: `sudo journalctl -u ssh -n 50 --no-pager`

## 10. Refused vs. timed out

**Answer:** With refused, the server will immediately say no, but if it's timed out there won't be a response.
