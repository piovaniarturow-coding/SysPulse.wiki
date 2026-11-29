# Metrics and sensors

SysPulse monitors the following resource categories.

| Category | What it helps inspect |
| --- | --- |
| CPU | Processor utilization |
| Memory | RAM usage |
| Swap | Swap-space usage |
| Disk | Storage usage |
| Network | Network throughput |
| Processes | Read-only process list with search and sorting |
| Temperature | Optional hardware readings |
| NVIDIA GPU | Optional GPU readings |

## Interpreting readings

CPU, memory and disk usage describe different constraints; high utilization in one resource does not necessarily mean the system is unhealthy. Network throughput describes activity rather than available link capacity. Review readings in context and over time.

Resource warnings are configurable. Choose thresholds appropriate for the monitored environment and consult the project's configuration implementation for supported options and defaults.

## Optional sensors

Temperature and NVIDIA GPU readings depend on the platform and hardware. Missing readings do not necessarily indicate zero utilization or zero temperature. Confirm sensor availability independently before relying on them.

Docker mode does not guarantee full host metrics. See [Docker and Deployment](Docker-and-Deployment).

The publication guide does not specify exact sampling intervals, metric field names, units or threshold defaults. Consult the current implementation before building consumers that depend on those details.
