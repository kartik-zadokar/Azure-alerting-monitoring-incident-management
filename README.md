# Azure Monitoring, Alerting and Incident Management

## Project Overview

Built an Azure monitoring setup for a Linux virtual machine. Configured Syslog collection, CPU monitoring, alert notifications and an incident message workflow using Azure services.

## Architecture

![Azure Monitoring Architecture](docs/architecture/architecture.png)

## Azure Resources

| Resource | Name |
|---|---|
| Resource Group | `rg-azure-monitoring-lab` |
| Virtual Machine | `vm-monitoring-01` |
| Log Analytics Workspace | `law-azure-monitoring-lab` |
| Data Collection Rule | `dcr-linux-logs-lab` |
| Azure Monitor Agent | `AzureMonitorLinuxAgent` |
| Alert Rule | `alert-vm-high-cpu` |
| Action Group | `ag-vm-monitoring-alerts` |
| Logic App | `logicapp-vm-incident-handler` |
| Service Bus Namespace | `sb-monitoring-lab-kz-01` |
| Service Bus Queue | `vm-incidents` |

## Implementation

1. **Linux log collection:** Configured Azure Monitor Agent and a Data Collection Rule to send Linux Syslog events to Log Analytics.
2. **Log investigation:** Used KQL to query Syslog records, review severity levels and locate test events.
3. **CPU monitoring:** Configured an 80% CPU threshold alert and generated CPU load using `stress-ng` to validate it.
4. **Notifications:** Connected an Action Group to email and a Logic App.
5. **Incident messaging:** Used a Logic App workflow and managed identity to send formatted alert messages to Azure Service Bus.

## Validation

- Confirmed test Syslog events in Log Analytics.
- Queried event records using KQL.
- Observed CPU utilization increase during load testing.
- Verified that the CPU alert fired and subsequently resolved.
- Received the alert email notification.
- Verified successful Logic App execution using an Action Group test payload.
- Inspected the formatted message in the Service Bus queue.

## Repository Structure

```text
Azure-alerting-monitoring-incident-management/
│
├── README.md
│
├── docs/
│   ├── architecture/
│   │   └── architecture.md
│   │
│   └── implementation/
│       ├── 01-resource-setup.md
│       ├── 02-kql-investigation.md
│       ├── 03-cpu-monitoring-and-alerts.md
│       ├── 04-logic-app-integration.md
│       └── 05-service-bus-integration.md
│
└── screenshots/
    ├── resource-setup/
    │   └── Azure resource configuration screenshots
    │
    ├── monitoring/
    │   └── Linux VM, CPU testing and KQL results
    │
    ├── alerts/
    │   └── Alert configuration, firing and notification evidence
    │
    ├── logic-app/
    │   └── Workflow configuration and run history
    │
    └── service-bus/
        └── Namespace, queue, role assignment and message evidence
```

## Documentation

Detailed configuration and testing notes are available under [`docs/implementation`](docs/implementation/).

## Technologies

Azure Monitor, Log Analytics, KQL, Azure Monitor Agent, Data Collection Rules, Linux, Ubuntu, Azure Logic Apps, Azure Service Bus, Managed Identity, `stress-ng`.
