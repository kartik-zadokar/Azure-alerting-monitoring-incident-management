# Azure Monitoring, Alerting and Incident Management — Architecture

## 1. Project Overview

This project demonstrates an Azure monitoring and incident-handling workflow using Azure Monitor, Log Analytics, KQL, Azure Logic Apps and Azure Service Bus.

A Linux virtual machine is monitored for CPU utilization, while Linux Syslog events are collected and investigated using Log Analytics.

When CPU utilization crosses the configured threshold, Azure Monitor generates an alert. The associated Action Group sends an email notification and invokes a Logic App. The Logic App processes the incoming alert payload and sends an incident message to an Azure Service Bus queue.

## 2. Azure Resources Used

| Azure Resource          | Name                           | Purpose                                         |
| ----------------------- | ------------------------------ | ----------------------------------------------- |
| Resource Group          | `rg-azure-monitoring-lab`      | Groups project resources                        |
| Virtual Machine         | `vm-monitoring-01`             | Linux machine used for monitoring               |
| Log Analytics Workspace | `law-azure-monitoring-lab`     | Stores and queries collected Syslog data        |
| Data Collection Rule    | `dcr-linux-logs-lab`           | Defines Linux Syslog collection and destination |
| Azure Monitor Agent     | `AzureMonitorLinuxAgent`       | Collects guest OS logs                          |
| Alert Rule              | `alert-vm-high-cpu`            | Detects high CPU utilization                    |
| Action Group            | `ag-vm-monitoring-alerts`      | Sends email and invokes automation              |
| Logic App               | `logicapp-vm-incident-handler` | Processes incoming HTTP alert payloads          |
| Service Bus Namespace   | `sb-monitoring-lab-kz-01`      | Hosts the incident queue                        |
| Service Bus Queue       | `vm-incidents`                 | Stores incident messages                        |

## 3. Architecture and Data Flow

### A. Linux Syslog Collection

1. The Linux VM generates operating system log events.
2. Azure Monitor Agent collects the configured Syslog events.
3. The Data Collection Rule defines the collection configuration and routes the events to the Log Analytics Workspace.
4. KQL queries are used to investigate and summarize the collected Syslog records.

### B. VM CPU Monitoring and Alerting

1. Azure Monitor collects the VM's platform CPU metric.
2. The alert rule `alert-vm-high-cpu` evaluates CPU utilization against the configured threshold.
3. A CPU stress test is performed to validate alert generation.
4. When the condition is met, Azure Monitor fires the alert.
5. The Action Group sends an email notification and invokes the configured Logic App action.

### C. Logic App and Service Bus Integration

1. The Logic App receives an HTTP request containing the alert payload.
2. The Compose action builds an incident message using alert information.
3. The Send message action sends that message to the Service Bus queue.
4. Service Bus Explorer is used to inspect and verify queued messages.

## 4. Architecture Diagram

```mermaid
flowchart TD
    VM[Linux VM: vm-monitoring-01]

    VM -->|Syslog events| AMA[Azure Monitor Agent]
    AMA --> DCR[Data Collection Rule]
    DCR --> LAW[Log Analytics Workspace]
    LAW --> KQL[KQL Investigation]

    VM -->|Platform CPU metric| MON[Azure Monitor Metrics]
    MON --> ALERT[High CPU Alert Rule]

    ALERT --> AG[Action Group]
    AG --> EMAIL[Email Notification]
    AG --> LA[Logic App: HTTP Request Trigger]

    LA --> COMPOSE[Compose Incident Message]
    COMPOSE --> SEND[Send Service Bus Message]
    SEND --> SB[Azure Service Bus]
    SB --> QUEUE[vm-incidents Queue]
```

## 5. Validation and Testing

The following activities were performed during the project:

- Created and connected to an Azure Linux virtual machine.
- Configured Azure Monitor Agent through a Data Collection Rule.
- Generated a test Syslog warning event on Linux.
- Verified Syslog ingestion in Log Analytics.
- Executed KQL queries to investigate and summarize events.
- Monitored VM CPU utilization through Azure Monitor Metrics.
- Generated CPU load using `stress-ng`.
- Verified alert firing and subsequent resolution.
- Tested Action Group email notification.
- Published and executed the Logic App workflow.
- Verified successful Logic App execution, including Compose and Send message actions.
- Inspected incident messages in the Service Bus queue.

## 6. Project Objective

The purpose of this lab is to demonstrate practical Azure Cloud Operations skills, including:

Linux VM monitoring.

- Azure Monitor and Log Analytics.
- Azure Monitor Agent and Data Collection Rules.
- KQL-based log investigation.
- Metric-based alert configuration.
- Action Group notifications.
- Logic App workflow automation.
- Azure Service Bus message handling.
- Basic incident investigation and validation.


