# Linux Networking Notes

## Objective

Learn basic Linux networking commands used for troubleshooting and administration.

---

## 1. Check IP Address

### Command

```bash
ip addr
```

### Purpose

Displays network interfaces and their IP addresses.

### Example

```text
2: eth0
inet 10.0.17.19/24
```

### Learning

* `eth0` is the network interface.
* `inet` shows the IPv4 address.
* `/24` represents the subnet mask.

---

## 2. Check Routing Table

### Command

```bash
ip route
```

### Purpose

Displays routing information.

### Example

```text
default via 10.0.17.1 dev eth0
10.0.17.0/24 dev eth0
```

### Learning

* Default gateway is used to reach external networks.
* Linux uses routing tables to forward packets.

---

## 3. Test Network Connectivity

### Command

```bash
ping google.com
```

### Purpose

Tests connectivity between the server and a remote host.

### Example Output

```text
64 bytes from google.com
icmp_seq=1 ttl=106 time=1.15 ms
```

### Explanation

* `64 bytes` → packet size received.
* `icmp_seq` → packet sequence number.
* `ttl` → Time To Live value.
* `time` → response time.

### Learning

* Verified internet connectivity.
* Learned how ICMP works.
* Measured network latency.

---

## 4. DNS Lookup

### Command

```bash
nslookup google.com
```

### Purpose

Resolves domain names into IP addresses.

### Example

```text
Name: google.com
Address: 142.251.163.100
```

### Learning

* DNS converts domain names into IP addresses.
* Applications use DNS before establishing connections.

---

## 5. Check Open Ports

### Command

```bash
ss -tulpn
```

### Purpose

Displays listening ports and associated services.

### Example

```text
tcp LISTEN 0 128 *:22
```

### Learning

* Port 22 is used by SSH.
* Helps identify running services.
* Useful for troubleshooting connectivity issues.

---

## 6. Check Hostname

### Command

```bash
hostname
```

### Purpose

Displays the system hostname.

### Example

```text
ip-10-0-17-19
```

---

## Common Networking Commands

| Command   | Purpose              |
| --------- | -------------------- |
| ip addr   | View IP address      |
| ip route  | View routing table   |
| ping      | Test connectivity    |
| nslookup  | DNS lookup           |
| ss -tulpn | View listening ports |
| hostname  | Display hostname     |

---

## Lab Summary

In this lab, I learned:

* How to check IP addresses.
* How to verify internet connectivity.
* How DNS resolution works.
* How to inspect routing information.
* How to identify open ports and services.
* Basic Linux networking troubleshooting techniques.

