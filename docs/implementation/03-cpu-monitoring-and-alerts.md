# CPU Monitoring and Alert Configuration

## Metric monitoring

Used the Azure Monitor platform metric for `vm-monitoring-01` to monitor CPU utilization.

- Metric: Percentage CPU
- Aggregation: Average
- Initial observed CPU usage: approximately 1%

## Alert rule

Created the alert rule `alert-vm-high-cpu`.

| Setting | Value |
|---|---|
| Resource | `vm-monitoring-01` |
| Signal | Percentage CPU |
| Condition | Greater than 80% |
| Aggregation | Average |
| Evaluation window | 5 minutes |
| Severity | Sev2 – Warning |
| Action Group | `ag-vm-monitoring-alerts` |

## CPU load test

Installed `stress-ng` on the Linux VM and generated CPU load using:

```bash
stress-ng --cpu 2 --cpu-load 90 --timeout 5m --metrics-brief
```

During the test, the Azure Monitor CPU metric increased to approximately 99%.

## Alert verification

The `alert-vm-high-cpu` rule fired during the CPU load test. The alert history showed an average CPU value of 92.583%, above the configured threshold.

The alert subsequently returned to the resolved state after the CPU load test ended.

An email notification was also received for the fired alert.

## Result

Verified the CPU metric, threshold evaluation, alert firing, email notification and subsequent alert resolution.
