# Global Infrastructure Monitoring Lab

## 1. Overview

This project evaluates a resilient monitoring architecture
for approximately 1,000 servers and network devices
across multiple geographic regions and cloud environments.

The primary objective is to maintain monitoring data
collection during WAN outages while reducing operational
complexity for a centralized infrastructure team.

## 2. Test Environment

Three Ubuntu virtual machines were deployed using UTM
on a MacBook Air.

| Host | IP | Simulated Role |
|------|----|----------------|
| infra-lb | 192.168.64.4 | Central monitoring |
| game-app-01 | 192.168.64.5 | Regional server (US) |
| game-app-02 | 192.168.64.6 | Regional server (Singapore) |

### Technologies

- Ubuntu Linux
- Prometheus
- Node Exporter
- Grafana
- Alertmanager
- Ansible
- Nginx
- Python and Bash
- tcpdump and iptables

## 3. Proposed Architecture

    Regional Linux Server
            |
        Node Exporter
            |
         HTTP Pull
            |
    Regional Prometheus
       Local TSDB / WAL
            |
        Remote Write
            |
       Central Storage
            |
    Grafana / Alertmanager

Regional collectors operate independently of the central
monitoring network.

## 4. Experiments

### EXP-001: TCP Behavior Analysis

Investigated TCP connections, process termination,
packet loss, and retransmission behavior using Linux
network statistics and packet captures.

### EXP-002: WAN Outage and Data Recovery

Conditions:

- Simulated WAN outage: 120 seconds
- Scrape interval: 5 seconds
- Metric: node_cpu_seconds_total
- CPU: 0
- Mode: idle

| Collection method | Samples |
|-------------------|---------|
| Centralized direct collection | 1/24 |
| Distributed collection after recovery | 24/24 |
| Regional source data | 24/24 |

Data integrity verification:

- Matching timestamps: 24/24
- Matching sample values: 24/24
- Missing samples: 0
- Extra samples: 0

The regional and recovered central datasets matched
exactly for the selected time series and test window.

### EXP-003: Collector and WAN Failure Detection

Investigated the differences between regional collector
unavailability, WAN failure, and monitoring data freshness.

### EXP-004: Alert Detection and Delivery

The regional Prometheus process was stopped for 60 seconds
while Node Exporter remained operational.

| Event | Elapsed time |
|-------|--------------|
| RegionalCollectorDown notification | 31.5 seconds |
| RegionalDataStale notification | 36.5 seconds |
| Both recovery notifications received | 76.5 seconds |

Elapsed times were measured from the collector stop
timestamp to webhook notification reception.

## 5. Design Decisions

### Infrastructure Resilience

Use regional collection to isolate metric acquisition
from WAN connectivity failures.

### Regional Deployment

Place collectors according to network boundaries,
failure domains, and service criticality.

### Cost Optimization

- Adjust scrape intervals by metric importance.
- Filter unnecessary metrics before storage or transmission.
- Apply appropriate retention policies.
- Consider selective high availability.

### Operational Efficiency

- Severity-based alert routing
- Alert grouping and inhibition
- Configuration standardization using Ansible
- Runbooks and escalation procedures
- Independent emergency communication paths

## 6. Proposed Production Enhancements

The following components are proposed for production use
but were not fully validated in this laboratory:

- Grafana Mimir and object storage
- Prometheus HA and replica deduplication
- AWS and Azure service discovery
- Independent international network paths
- Remote Hands support
- Large-scale capacity and load testing

## 7. Limitations

This laboratory uses three VMs on a shared virtual network.
It does not reproduce the full latency, bandwidth,
failure characteristics, or workload of a real global
infrastructure.

Remote Write recovery is limited by data availability,
WAL retention, and destination recovery conditions.

## 8. Key Takeaways

Monitoring data unavailability does not necessarily
indicate a service outage.

Data collection, storage, transmission, and alert delivery
must be treated as separate failure domains.

Architectural decisions should be supported by experiments,
measurable evidence, and clearly documented limitations.
