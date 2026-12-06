# Azure Resource Deployment

## 1. Resource Group

Created the resource group to keep all project resources together.

| Setting | Value |
|---|---|
| Resource group | `rg-azure-monitoring-lab` |
| Region | Central India |

## 2. Log Analytics Workspace

Created a Log Analytics Workspace for collecting and querying Linux Syslog events.

| Setting | Value |
|---|---|
| Workspace | `law-azure-monitoring-lab` |
| Resource group | `rg-azure-monitoring-lab` |
| Region | Central India |
| Pricing | Pay-as-you-go |
| Retention | Default |

## 3. Linux Virtual Machine

Created an Ubuntu virtual machine for monitoring and log collection.

| Setting | Value |
|---|---|
| VM name | `vm-monitoring-01` |
| Resource group | `rg-azure-monitoring-lab` |
| Region | Central India |
| Operating system | Ubuntu Linux |
| Authentication | SSH key |
| Administrator | `azureadmin` |

Connected to the VM through SSH and checked its initial status.

Commands executed:

```bash
hostname
whoami
uptime
free -h
df -h
```

The commands returned the hostname, logged-in user, system uptime, memory usage and filesystem usage.

## 4. Azure Monitor Agent

Configured Azure Monitor Agent for Linux log collection through a Data Collection Rule.

Verified the VM extension:

`AzureMonitorLinuxAgent`

The extension showed **Provisioning succeeded** in the VM's Extensions + applications section.

## 5. Data Collection Rule

Created the Data Collection Rule `dcr-linux-logs-lab`.

| Setting | Value |
|---|---|
| DCR name | `dcr-linux-logs-lab` |
| Platform | Linux |
| Data source | Syslog |
| Destination | Log Analytics Workspace |
| Workspace | `law-azure-monitoring-lab` |
| Associated resource | `vm-monitoring-01` |

The rule was associated with the Linux VM to collect the configured Syslog facilities and severity levels.

## 6. Syslog Collection Test

Generated a test warning event from the Linux VM:

```bash
logger -p auth.warning "AZURE-MONITORING-LAB: Test warning event generated for DCR validation"
```

Checked the local journal:

```bash
sudo journalctl -n 20 --no-pager
```

Then queried the `Syslog` table in Log Analytics:

```kusto
Syslog
| where TimeGenerated > ago(24h)
| order by TimeGenerated desc
| take 50
```

Verified that the test event appeared in the Log Analytics results with the VM hostname, facility and severity information.

## 7. Resource Deployment Result

The following resources were created and checked:

- Resource group
- Log Analytics Workspace
- Ubuntu Linux VM
- Azure Monitor Agent extension
- Linux Syslog Data Collection Rule

Syslog ingestion was verified before proceeding with CPU monitoring and alert configuration.
