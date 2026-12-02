# INC-005 – Port Connectivity Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-005 |
| Category | Linux Network / Port Troubleshooting |
| Environment | AWS EC2 – Ubuntu |
| Service | Nginx / SSH |
| Ports | 80 / 22 |
| Status | Investigation started – verification pending |

## 2. Scenario

A user reports that a web application or remote server connection is unavailable.

The objective is to investigate whether the required services are running and listening on their expected ports.

## 3. Troubleshooting Procedure

### Step 1 – Check Nginx service

```bash
sudo systemctl status nginx
```

Purpose:
Verify whether the Nginx web server service is active.

### Step 2 – Check listening ports

```bash
sudo ss -tulpn
```

Purpose:
Identify listening TCP/UDP ports and associated processes.

Check specifically for HTTP:

```bash
sudo ss -tulpn | grep ':80'
```

Check SSH:

```bash
sudo ss -tlnp | grep ':22'
```

### Step 3 – Test local HTTP connectivity

```bash
curl -I http://localhost
```

Purpose:
Check whether the local Nginx server responds to an HTTP request.

### Step 4 – Check SSH service

```bash
sudo systemctl status ssh
```

Purpose:
Verify whether the SSH daemon is running.

### Step 5 – Check host firewall

```bash
sudo ufw status verbose
```

Purpose:
Inspect Ubuntu firewall rules.

### Step 6 – Inspect AWS Security Group

AWS Console:

1. Open EC2.
2. Select the instance.
3. Open the Security tab.
4. Select its Security Group.
5. Inspect inbound rules.

Expected rules when the services are intended to be accessible:

| Service | Protocol | Port |
|---|---|---|
| SSH | TCP | 22 |
| HTTP | TCP | 80 |

For SSH, restrict the source to your trusted IP address using `/32` where possible.

## 4. Important Troubleshooting Notes

A service listening on a port does not automatically mean that it is reachable from the internet.

Check:
- Application/service status.
- Linux listening sockets.
- Ubuntu firewall.
- AWS Security Group inbound rules.
- Network ACLs and subnet routing.
- Whether the instance has the required public or private connectivity.

## 5. Current Investigation Status

The commands and troubleshooting procedure have been prepared for this lab.

The complete output verification and incident resolution have not yet been documented. Do not report the incident as resolved until the checks have been performed.

## 6. Skills Practised / Targeted

- Linux service management
- TCP port troubleshooting
- Socket inspection using `ss`
- HTTP connectivity testing using `curl`
- SSH service troubleshooting
- Ubuntu UFW firewall
- AWS Security Groups
- Basic network troubleshooting
