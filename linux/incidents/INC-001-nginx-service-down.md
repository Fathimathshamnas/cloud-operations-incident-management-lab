# INC-001 — Nginx Service Down

## Incident Details
- **Ticket ID:** INC-001
- **Incident Type:** Service outage (simulated)
- **Affected Service:** Nginx Web Server
- **Severity:** P2 (Lab simulation)
- **Status:** Resolved

## Incident Description
The Nginx web service was intentionally stopped to simulate a web server outage. The local website became unavailable during the exercise.

## Symptoms
- Website was unavailable.
- Nginx service was inactive.
- Port 80 was no longer listening.

## Investigation
Commands used:

```bash
sudo systemctl status nginx
curl -I http://localhost
sudo ss -tulpn | grep ':80'
```

## Root Cause
The Nginx service was intentionally stopped as part of a troubleshooting simulation.

## Resolution
Restarted the Nginx service.

```bash
sudo systemctl start nginx
```

## Recovery Validation
- Nginx status verified as active (running).
- Port 80 verified as listening.
- HTTP response verified using curl.
- HTTP 200 OK confirmed.

## Lessons Learned
- How to check service status using systemctl.
- How to identify whether a service is listening on a port.
- How to test website availability using curl.
- How to recover a stopped service.
- How to validate recovery after troubleshooting.

## Preventive Action
Implement service monitoring and alerts to detect service failures promptly.

**Note:** This was a simulated incident performed in a personal cloud lab.
