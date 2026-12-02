# INC-006 – Network Routing and Connectivity Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-006 |
| Category | Linux Networking |
| Environment | AWS EC2 – Ubuntu |
| Severity | Low – Investigation / Health Check |
| Status | Completed |
| Server | Ubuntu EC2 |
| Private IP | 172.31.46.200 |

## 2. Scenario

A Linux server's network connectivity needs to be investigated. The objective is to verify the network interface, routing table, DNS resolution and external connectivity.

This was a controlled network health investigation. No actual routing failure was detected.

## 3. Troubleshooting Steps

### Step 1 – Inspect the routing table

```bash
ip route
```

Findings:
- Default gateway: `172.31.32.1`
- Network interface: `ens5`
- Private IP: `172.31.46.200`
- Connected subnet: `172.31.32.0/20`

The server had a default route configured.

### Step 2 – Test external connectivity and DNS

```bash
ping -c 4 google.com
```

Result:
- 4 packets transmitted
- 4 packets received
- 0% packet loss

DNS resolution and ICMP connectivity were successful.

### Step 3 – Check network interface status

```bash
ip -br a
```

Finding:
- `ens5` was UP.
- Private IP: `172.31.46.200/20`.

### Step 4 – Check assigned IP address

```bash
hostname -I
```

Result:

```text
172.31.46.200
```

### Step 5 – Verify the selected route

```bash
ip route get 8.8.8.8
```

Result:

```text
8.8.8.8 via 172.31.32.1 dev ens5 src 172.31.46.200 uid 1000
```

Finding:
Linux selected the expected gateway and network interface for external traffic.

## 4. Root Cause Analysis

No network routing issue was identified during the investigation.

The default route, network interface, DNS resolution and external connectivity were functioning correctly.

## 5. Resolution

No configuration changes were required.

The server was confirmed to have working basic network connectivity.

## 6. Verification

- Default route available.
- Network interface active.
- DNS resolution successful.
- External ping successful.
- Route lookup successful.

## 7. Skills Practised

- Linux networking
- IP addressing and subnetting
- Routing table analysis
- Default gateway troubleshooting
- DNS and connectivity testing
- AWS EC2 network basics

## 8. Commands Reference

```bash
ip route
ip route get 8.8.8.8
ip -br a
hostname -I
ping -c 4 google.com
```

**Note:** This was a lab health investigation, not a production outage or an actual routing repair.
