# INC-007 – Memory Utilization Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-007 |
| Category | Linux Memory Monitoring |
| Environment | AWS EC2 – Ubuntu |
| Severity | Low – Health Investigation |
| Status | Completed |
| Server | Ubuntu EC2 |

## 2. Scenario

A monitoring alert indicates that server memory utilization may be high, and the support engineer must investigate memory consumption, running processes, swap activity and possible Out Of Memory (OOM) events.

This was a controlled health investigation. No actual memory outage was identified.

## 3. Troubleshooting Steps

### Step 1 – Check overall memory

```bash
free -h
```

Finding:
- Total memory: approximately 908.6 MiB
- Available memory: approximately 564.8 MiB
- Swap: Not configured

### Step 2 – Identify memory-consuming processes

```bash
ps aux --sort=-%mem | head -10
```

Finding:
No unusually high memory-consuming process was identified in the displayed results. Normal background services such as snapd and systemd services were present.

### Step 3 – Check system load

```bash
uptime
```

Finding:
Load average was 0.00, 0.00, 0.00 at the time of investigation.

### Step 4 – Monitor live resource usage

```bash
top
```

Finding:
- CPU idle: 100%
- Memory available: approximately 564.8 MiB
- No obvious resource pressure observed.

### Step 5 – Investigate memory and swap activity

```bash
vmstat 1 5
```

Finding:
- Swap-in activity (`si`): 0
- Swap-out activity (`so`): 0
- CPU idle: 99–100%
- No significant I/O activity observed in the samples.

### Step 6 – Inspect kernel memory information

```bash
cat /proc/meminfo | head -15
```

Finding:
- MemTotal: 930420 kB
- MemFree: 291000 kB
- MemAvailable: 578488 kB
- Cached: 330296 kB

Linux had reclaimable cache memory available.

### Step 7 – Check for OOM events

```bash
sudo journalctl -k | grep -i -E 'out of memory|oom|killed process' | tail -20
```

Finding:
No matching OOM messages were found in the available kernel journal.

## 4. Root Cause Analysis

No memory exhaustion issue was identified during the investigation.

The server had sufficient available memory, no observed swap activity and no matching OOM events in the available kernel journal.

## 5. Resolution

No corrective changes were required.

The server was confirmed to have a healthy memory baseline at the time of investigation.

## 6. Verification

- Memory availability checked.
- Top memory-consuming processes inspected.
- CPU and system load reviewed.
- Swap activity monitored.
- Kernel memory information inspected.
- OOM logs searched.

## 7. Skills Practised

- Linux memory management
- RAM and swap monitoring
- Process investigation
- Performance troubleshooting
- Linux kernel log analysis
- OOM investigation
- AWS EC2 server health checks

## 8. Commands Reference

```bash
free -h
top
ps aux --sort=-%mem | head -10
uptime
vmstat 1 5
cat /proc/meminfo | head -15
sudo journalctl -k | grep -i -E 'out of memory|oom|killed process' | tail -20
```

**Note:** This was a lab health investigation, not a production memory outage or a memory recovery operation.
