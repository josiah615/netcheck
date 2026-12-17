# Phase 2: Linux and networking warm-up

Server: Google Cloud e2-micro, Ubuntu 26.04 LTS, region us-central1.

## 1. Private and public IP

**Commands:** `ip -4 addr show ens4` and `curl -4 ifconfig.me`

```
inet 10.128.0.3/32 metric 100 scope global dynamic ens4
34.9.130.37
```

**Answer:** TODO

## 2. Default gateway

**Command:** `ip route`

```
default via 10.128.0.1 dev ens4 proto dhcp src 10.128.0.3 metric 100
10.128.0.1 dev ens4 proto dhcp scope link src 10.128.0.3 metric 100
169.254.169.254 via 10.128.0.1 dev ens4 proto dhcp src 10.128.0.3 metric 100
```

**Answer:** TODO

## 3. DNS resolver

**Commands:** `resolvectl status` and `grep -v '^#' /etc/resolv.conf`

```
resolv.conf mode: stub
Current DNS Server: 169.254.169.254
nameserver 127.0.0.53
```

**Answer:** TODO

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

**Answer:** TODO

## 5. Listening ports

**Command:** `sudo ss -tlnp`

```
LISTEN  127.0.0.54:53       users:(("systemd-resolve",pid=193))
LISTEN  0.0.0.0:22          users:(("sshd",pid=1008),("systemd",pid=1))
LISTEN  127.0.0.53%lo:53    users:(("systemd-resolve",pid=193))
LISTEN  [::]:22             users:(("sshd",pid=1008),("systemd",pid=1))
```

**Answer:** TODO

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

**Answer:** TODO

## 7. curl timing for https://www.github.com

**Command:** `curl -s -o /dev/null -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" https://www.github.com`

```
DNS:     0.025257s
Connect: 0.062905s
TLS:     0.203789s
TTFB:    0.239864s
Total:   0.240004s
```

**Answer:** TODO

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

**Answer:** TODO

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

**Answer:** TODO

## 10. Refused vs. timed out

**Answer:** TODO
