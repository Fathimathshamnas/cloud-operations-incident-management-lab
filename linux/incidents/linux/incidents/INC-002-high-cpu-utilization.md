# INC-002 — High CPU Utilization

## Incident Details
- **Ticket ID:** INC-002
- **Incident Type:** High CPU utilization (simulated)
- **Affected System:** Ubuntu EC2
- **Severity:** P2 (Lab simulation)
- **Status:** Resolved

## Incident Description
Simulated a high CPU utilization condition using stress-ng on an Ubuntu EC2 instance.

## Investigation Commands

```bash
stress-ng --cpu 1 --timeout 60s
htop
watch -n 1 "ps -eo pid,comm,%cpu --sort=-%cpu | head -10"
ps aux --sort=-%cpu | head -10
uptime
free -h
```

## Findings
- One CPU stress worker generated artificial CPU load.
- Observed increased utilization using htop and watch.
- Identified processes using ps.
- Checked system load averages using uptime.
- Checked available memory using free -h.

## Recovery and Validation
The stress-ng test completed automatically after its configured duration.

Post-test observations:
- Load average: 0.08, 0.06, 0.06
- Available memory: 566 MiB
- Swap: 0

The system returned to a low-load condition.

## Lessons Learned
- Monitoring CPU utilization.
- Identifying CPU-consuming processes.
- Understanding load averages.
- Investigating memory availability.
- Validating system health after a simulated CPU spike.

**Note:** This was a controlled CPU stress simulation in a personal AWS lab, not a production incident.
